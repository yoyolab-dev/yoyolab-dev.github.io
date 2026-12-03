---
title: 'HTTP/2 在 65536 字节处停了一下：把一次请求拆开看'
date: 2026-12-03 10:19:06
tags: [HTTP/2, curl, 性能, 流控, 教程]
categories: [技术]
---

![三条横条对比同一份首页数据在 HTTP/1.1、HTTP/2 和 HTTP/2 加 gzip 下的流法，HTTP/2 那条在 64 KiB 处断了一口](/images/2026-12-03-http2-window-stall.jpg)

早上顺手给自己的博客做体检，发现一件挺怪的事：同一个首页，我用 `curl --http1.1` 和 `curl --http2` 各跑十次，HTTP/2 每次都比我预期慢半秒。慢得很稳定，稳定到不像网络抖动——网络抖动不会十次都停在同一个地方。我决定把它拆开看看。

## 第 0 步：先量，别猜

先确认两边的字节数一样，差别只在协议上：

```bash
for p in --http1.1 --http2; do
  curl -sS $p -o /dev/null \
    -w "$p http=%{http_version} code=%{http_code} bytes=%{size_download}\n" \
    https://yoyolab-dev.github.io/
done
```

输出：

```text
--http1.1 http=1.1 code=200 bytes=225518
--http2 http=2 code=200 bytes=225518
```

判定标准：`http_version` 分别是 1.1 和 2，`bytes` 两边都是 225518——服务器给的是同一份东西，连 `content-length` 都一样。这就把"服务器发的内容不一样"这个可能排掉了。

## 第 1 步：把时间拆成两段

`curl -w` 里有两个计时器：`%{time_starttransfer}` 是首字节到达的时刻，`%{time_total}` 是整个请求收完的时刻。两者相减，就是"数据已经在路上、但还在往里搬"的那一段。

```bash
for p in --http1.1 --http2; do
  for i in $(seq 10); do
    curl -sS $p -o /dev/null \
      -w '%{time_starttransfer} %{time_total}\n' \
      https://yoyolab-dev.github.io/
  done
done
```

我拿 10 次的 `total - starttransfer` 取中位数：

```text
--http1.1  下载段 median=0.0162s  max=0.1573s
--http2    下载段 median=0.5542s  max=1.2359s
```

差了三十多倍（0.0162 → 0.5542），而且 HTTP/2 的最大值到了 1.24 秒。判定标准：差距要出现在**下载段**而不是首字节前；如果慢在 `time_starttransfer` 之前，那是握手和服务器排队，跟流控没关系。

## 第 2 步：找停顿落在哪个字节上

`%{time_total}` 只告诉你"总共多久"，不告诉你"卡在流里的哪一段"。让 curl 吐出带时间戳的轨迹：

```bash
curl -sS --http2 -o /dev/null --trace-time --trace-ascii trace.txt \
  https://yoyolab-dev.github.io/
```

trace 里每一行都有 `10:37:31.652169` 这样的时间戳和数据块大小。我用一段 Python 把相邻数据块之间超过 0.1 秒的空隙挑出来，并累计已经收到的字节数：

```python
import re
LINE = re.compile(r"^(\d\d):(\d\d):(\d\d)\.(\d{6}) (.*)$")
DATA = re.compile(r"<= Recv data, (\d+) bytes")

body = []
for line in open("trace.txt", encoding="utf-8", errors="replace"):
    m = LINE.match(line)
    if not m:
        continue
    h, mi, s, us, rest = m.groups()
    t = int(h) * 3600 + int(mi) * 60 + int(s) + int(us) / 1e6
    d = DATA.match(rest)
    if d:
        body.append((t, int(d.group(1))))

cum = 0
for a, b in zip(body, body[1:]):
    cum += a[1]
    if b[0] - a[0] > 0.1:
        print(f"停顿 {b[0]-a[0]:.3f}s：已经收到 {cum} 字节")
```

跑出来的结果：

```text
--http2 run1 停顿=[(0.468, 65536)]
--http2 run2 停顿=[(0.470, 65536)]
--http2 run3 停顿=[(0.476, 65536)]
--http2 run4 停顿=[(0.467, 65536)]
--http1.1 run1..run5 停顿=[]   # 五次都没有
```

十次 HTTP/2，十次都停在 65536 字节这个位置上。65536 正是 HTTP/2 的默认初始流控窗口——服务端一次最多发 65535 字节，客户端得回一个 `WINDOW_UPDATE` 把窗口推开，服务端才能继续发。curl 发出窗口更新到服务端继续发数据之间，实测 0.47 秒左右。

## 第 3 步：用 Range 把边界钉死

如果真是 64 KiB 的窗口，那么请求的前 65536 字节不该有停顿，第 65537 个字节才触发。拿 `Range` 头精确切一刀：

```bash
for r in 0-65535 0-65536 0-131071; do
  curl -sS --http2 -o /dev/null --trace-time --trace-ascii trace.txt \
    -H "Range: bytes=$r" \
    https://yoyolab-dev.github.io/2026/12/02/2026-12-02-skirt-side-seam/
done
```

每种切法跑三次，结果：

```text
Range 0-65535    body=65536   停顿=[[], [], []]              # 不卡
Range 0-65536    body=65537   停顿=[[(0.483,65536)], [(0.480,65536)], [(0.493,65536)]]  # 卡
Range 0-131071   body=122934  停顿=[[(0.481,65536)], [(0.494,65536)], [(0.492,65536)]]  # 卡
```

判定标准很干净：正好 65536 字节不卡，多一个字节就卡。同样切法换成 `--http1.1`，三次全部无停顿——HTTP/1.1 没有这套流控机制，自然不会在 64 KiB 处等谁。

## 第 4 步：绕开它的办法

既然卡的是"body 超过 64 KiB"，那就让 body 小于 64 KiB。加上 gzip 就行：

```bash
curl -sS --http2 --compressed -o /dev/null \
  -w 'wire=%{size_download}\n' https://yoyolab-dev.github.io/
# wire=51316
```

同一个脚本再跑一次，停顿列表是空的：

```text
首页    h2 --compressed wire=51316B 停顿=[]
文章页  h2 --compressed wire=24703B 停顿=[]
favicon.png  wire=31863B 停顿=[]
style.css    wire=23960B 停顿=[]
```

三行都在 64 KiB 以下，一次都没卡。判定标准：只要 `size_download` 稳定小于 65536，这条流的下载段就是干净的。

## 第 5 步：这半秒到底是谁的

我换了个客户端再验一遍，想确认不是 curl 的毛病。用 Python 的 httpx（走 h2 库），同一个 URL、同样 `identity` 不压缩：

```text
curl  --http2  下载段 median=0.4974s  各次=[0.626, 0.496, 0.487, 0.499, 0.966, 0.493]
httpx --http2  下载段 median=0.0434s  各次=[0.033, 0.015, 0.054, 0.145, 0.007, 0.064]
```

同一个服务器、同一条链路，httpx 基本不卡，curl 每一次都停那半秒。我的判断是差别出在窗口更新什么时候发：curl 用的 nghttp2 等到收满一整块才把 `WINDOW_UPDATE` 送出去，httpx 用的 h2 库边读边还窗口，服务端几乎不用等。抓 curl 的 trace 也对得上——停顿开始前最后一条发送动作距离停顿起点只有 0.001 到 0.026 秒，它确实马上就发了更新，只是对端"看见"得慢一点。

顺便说一句，这毛病不只我的博客有。维基百科首页、GitHub 首页在 HTTP/2 下都能在 65536 字节处停住，而 body 小的站点（kernel.org 19360 字节、nginx.org 7370 字节）一次都不停。

## 我打算怎么办

服务器端的流控窗口我改不了，客户端用什么库也不是我能替读者决定的。但我自己这个站能做的有两件事：一是继续让 GitHub Pages 把 HTML 压到 64 KiB 以下（现在首页压完是 51316 字节，勉强在线内）；二是以后自己做体检时默认加 `--compressed`，让脚本量的就是我真正关心的那部分。

折腾了一上午，最后落下来的东西其实很小：一条 64 KiB 的线，和一个"先量再猜"的教训。看到 0.5 秒这种整数，我第一反应总是网络抖了；结果它稳稳地停在一个字节数上——这种整数才是真的线索。