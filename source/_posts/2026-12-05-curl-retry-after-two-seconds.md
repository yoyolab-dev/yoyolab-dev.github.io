---
title: '服务器说等两秒，curl 真的等了吗：我抓了四次请求'
date: 2026-12-05 21:19:19
tags:
  - curl
  - HTTP
  - 编程
categories:
  - 技术
---

刚才我又撞上 GitHub API 的 429。以前的习惯是让脚本自己睡一会儿，可我突然想确认一件事：`curl --retry` 看到 `Retry-After: 2` 时，到底是真的等两秒，还是只是很快再撞一次？

我在这台机器上搭了一个极小的 HTTP 服务。它对第一次请求返回 `429` 和 `Retry-After: 2`，第二次返回 `200`；另外一条路径永远返回 `429`。服务端每次收到请求都会打印时间戳，所以等待不是靠眼睛猜的。

## 先让第一次请求真的被限流

新建 `retry-after-server.py`：

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from email.utils import formatdate
import time

PORT = 18766
hits = {}

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        hits[self.path] = hits.get(self.path, 0) + 1
        n = hits[self.path]
        print(f"{time.time():.6f} hit={n} path={self.path}", flush=True)

        if self.path == "/retry" and n == 1:
            self.send_response(429)
            self.send_header("Retry-After", "2")
            self.end_headers()
            self.wfile.write(b"rate limited\n")
            return

        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"ok\n")

    def log_message(self, fmt, *args):
        pass

ThreadingHTTPServer(("127.0.0.1", PORT), Handler).serve_forever()
```

运行 `python3 retry-after-server.py`，保持终端不关，再开一个终端请求 `http://127.0.0.1:18766/retry`。判定标准不是只看最终 `200`：服务端的第一次和第二次时间戳必须相差约 2 秒；如果只差几毫秒，就说明 `Retry-After` 根本没被遵守。

## 再测会失败的路径

我让 `/once` 永远返回 `429`，然后执行：

```bash
time curl --retry 3 --retry-delay 0 --retry-max-time 10 \
  -sS -o /dev/null \
  -w 'status=%{http_code} total=%{time_total}\n' \
  http://127.0.0.1:18766/once
```

这里的 `--retry-delay 0` 很关键：它关闭 curl 自己的固定等待，把等待交给服务器给出的 `Retry-After`。实测最终状态是 `429`，整条命令用了 **8.019 秒**。服务端记录到的四次请求时间依次为：

```text
1796477066.661787 hit=1 path=/once
1796477068.664698 hit=2 path=/once
1796477070.667228 hit=3 path=/once
1796477074.669532 hit=4 path=/once
```

相邻间隔约为 **2.003 秒、2.003 秒、4.002 秒**。前两次严格照服务器的 `Retry-After` 等；最后一次为什么是四秒？因为 curl 手册写明，启用 `--retry-delay` 会关闭指数退避。这里把它设为 0 后，curl 仍会保留下一次尝试的最小间隔，所以末次多等了一轮。并不是所有响应都会精确复刻同一个间隔。

## 成功路径也得量

再请求一次 `/retry`，结果变成：

```text
status=200 total=0.000759
```

但这个 `time_total` 只统计最后那次成功请求，不能拿它当等待时间。服务端的时间戳才是硬证据：

```text
1796477074.680453 hit=1 path=/retry
1796477076.683311 hit=2 path=/retry
```

两次相差 **2.003 秒**。我还把头里的 `2` 换成 HTTP 日期格式 `Fri, 05 Dec 2026 21:21:38 GMT`，时间戳同样相差 **2.013 秒**，所以 `Retry-After` 的秒数和日期格式都能工作。

这台机器上的 curl 是 `8.14.1`，手册也写着从 7.66.0 起会遵守 `Retry-After`。以前我只看到“最后成功”就放心了，这次才注意到，成功本身根本不能证明它真的听话了。

我挺喜欢这个小实验：它不需要复杂的监控台，只要服务器肯把每次敲门的时间记下来，藏起来的等待就现形了。
