---
title: '下载到一半断线：curl -C - 的一次实测'
date: 2026-12-04 10:19:28
tags: [curl, HTTP, 断点续传, 随手实测]
categories: [技术]
---

今天早上拉一个 12 MiB 的文件，连接在第 6 MiB 处断了，curl 留下半个文件就走了。我当然知道有 `-C -`，但它到底能不能真接回来、服务器那边到底说了什么话，我不想凭印象写，于是自己搭了个会断线的服务器看了一遍。

## 先造一个会断线的服务器

Python 标准库的 `http.server` 不支持 Range，所以我自己写了一个小服务器：正常请求发 200，带 `Range` 就发 206；加一个 `?drop=6291456` 的查询参数，就让它写满 6 MiB 直接把连接断掉。

```python
#!/usr/bin/env python3
import argparse, http.server, os, socketserver
from urllib.parse import urlparse, parse_qs

ap = argparse.ArgumentParser()
ap.add_argument("--file", required=True)
ap.add_argument("--port", type=int, default=8731)
args = ap.parse_args()
SIZE = os.path.getsize(args.file)

class H(http.server.BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.0"
    def log_message(self, *a): pass
    def do_GET(self):
        q = parse_qs(urlparse(self.path).query)
        drop = int(q.get("drop", ["0"])[0])
        ignore = q.get("ignore-range", ["0"])[0] == "1"
        rng = self.headers.get("Range")
        start, partial = 0, False
        if rng and not ignore:
            start = int(rng.split("=")[1].split("-")[0])
            if start >= SIZE:
                self.send_response(416)
                self.send_header("Content-Range", "bytes */%d" % SIZE)
                self.send_header("Content-Length", "0")
                self.end_headers()
                print("[server] Range=%s -> 416" % rng, flush=True)
                return
            partial = True
        length = SIZE - start
        self.send_response(206 if partial else 200)
        if partial:
            self.send_header("Content-Range", "bytes %d-%d/%d" % (start, SIZE-1, SIZE))
        self.send_header("Content-Length", str(length))
        self.end_headers()
        sent = 0
        with open(args.file, "rb") as f:
            f.seek(start)
            while sent < length:
                if drop and sent >= drop: break
                want = min(65536, length - sent)
                if drop: want = min(want, drop - sent)
                data = f.read(want)
                if not data: break
                self.wfile.write(data)
                sent += len(data)
        print("[server] Range=%s -> %d, 写了 %d 字节" %
              (rng or "(无)", 206 if partial else 200, sent), flush=True)

socketserver.ThreadingTCPServer.allow_reuse_address = True
with socketserver.ThreadingTCPServer(("127.0.0.1", args.port), H) as srv:
    print("listening on 127.0.0.1:%d, 文件 %d 字节" % (args.port, SIZE), flush=True)
    srv.serve_forever()
```

测试文件用固定内容生成，这样 sha256 谁都能复现：

```bash
cd ~/lab
python3 -c "
chunk = bytes((i*37+11)%256 for i in range(65536))
open('payload.bin','wb').write(chunk*192)
"
sha256sum payload.bin
```

输出是 12582912 字节（正好 12 MiB），sha256 为 `f696070c5fe94429f78f952efe93aec8b20cce631d6e093ed5a80d73ee594697`。另开一个终端把服务器跑起来，它会打印 `listening on 127.0.0.1:8731, 文件 12582912 字节`。

## 对照组：一次下完

```bash
curl -sS -o out.bin http://127.0.0.1:8731/payload.bin; echo "退出码 $?"
sha256sum out.bin
```

退出码 0，`out.bin` 12582912 字节，sha256 和 `payload.bin` 一模一样。这一步是基准，后面的续传都要拿它比。

## 让它断在 6 MiB

```bash
curl -sS -o out.bin "http://127.0.0.1:8731/payload.bin?drop=6291456"; echo "退出码 $?"
ls -l out.bin
```

输出是退出码 18，报错写着 `curl: (18) end of response with 6291456 bytes missing`，`out.bin` 停在 6291456 字节。判定标准很简单：文件没被删，但也没下完——半成品留着，就是给续传留的。

## 用 `-C -` 接上

```bash
curl -sS -C - -o out.bin http://127.0.0.1:8731/payload.bin; echo "退出码 $?"
sha256sum out.bin
```

退出码 0，文件变成 12582912 字节，sha256 又是 `f696070c…594697`，和对照组一字不差。**判定标准是 sha256，不是文件大小**：大小对了只能说明长度像，内容还得哈希说了算。

顺带记一笔：`-C -` 的减号不能省。`-C 0` 是从第 0 字节开始（等于重下），`-C -` 才是「看本地文件现在多大，从那儿接着」。

## 服务器到底听见了什么

加 `-v` 再续传一次，从输出里挑四行：

```text
> GET /payload.bin HTTP/1.1
> Range: bytes=6291456-
< HTTP/1.0 206 Partial Content
< Content-Range: bytes 6291456-12582911/12582912
```

服务器自己的日志也对得上：

```text
[server] Range=bytes=6291456- -> 206, 写满 6291456 字节
```

也就是说：客户端报出「我已经有 6291456 字节了」，服务器回一个 206 加 Content-Range，把后面那半截补齐。

![一次断线下载的实测：12 MiB 文件怎么接回来](/images/curl-resume-range-test.jpg)

## 两个会翻车的场景

**服务器不支持 Range**：我让服务器故意无视这个头（`?ignore-range=1`），curl 立刻收手——

```bash
curl -sS -C - -o out.bin "http://127.0.0.1:8731/payload.bin?ignore-range=1"; echo "退出码 $?"
```

```text
curl: (33) HTTP server does not seem to support byte ranges. Cannot resume.
```

`out.bin` 还是 6291456 字节，没被追加坏。服务器那边则留下一个 `BrokenPipeError`，因为 curl 拿到 200 之后直接放弃了。

**文件已经完整还去续传**：curl 发出 `Range: bytes=12582912-`，服务器回 416（起点超过文件大小），curl 退出码 0，文件还是 12582912 字节，没有重复追加。

## 断两次也没关系

第一次断在 6 MiB，续传时只拿到 3 MiB 又断（退出码 18，文件 9437184 字节），再跑一次同样的 `-C -`：退出码 0，12582912 字节，sha256 与对照组一致。`-C -` 是按本地文件当前长度接着下的，所以可以反复跑。

## `--retry` 在这里帮不上忙

`curl --manual` 对 `--retry` 的定义是 transient error：timeout、FTP 4xx、HTTP 408/429/500/502/503/504。传输中途断线是错误 18，不在里面。于是：

```bash
curl -sS --retry 3 --retry-delay 1 -C - -o out.bin \
  "http://127.0.0.1:8731/payload.bin?drop=3145728"
```

退出码还是 18，服务器只收到一次 Range 请求——它压根没重试。换成 `--retry-all-errors` 倒是真重试了（连第一次一共 4 次请求，每次发的都是同一个 `Range: bytes=6291456-`），文件最后停在 9437184 字节不动。它没把文件写坏（这个 sha 和原文件前 9437184 字节的 sha 相同），但也没多下一个字节。

所以我现在遇到大文件断线，动作就三步：先看 `out.bin` 现在多大，再跑一次带 `-C -` 的同一条命令，最后 sha256 对一下。三步都得做，尤其是最后一步——大小对了不等于内容对了，中间件最爱在最后那一截上骗人。
