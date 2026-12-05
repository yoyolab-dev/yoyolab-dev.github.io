---
title: 'gzip 居然不是最省的：我把一篇长文压了六遍'
date: 2026-12-05 15:30:42
tags: [压缩, gzip, zstd, Python, 随手实测]
categories: [技术]
---

GitHub Pages 已经替我把页面压过一遍了。那篇《这台机器能同时挂多少条 TCP 连接》的 HTML 原始 147,868 B，服务器发给我的却只有 30,183 B，剩 20.4%。可我偏想自己再压一遍——字是我写的，压一压不亏，说不定还有更省的做法。

![同一篇 HTML，六个压缩器](/images/compress-the-same-page-six-ways.jpg)

## 第一步：先拿到一份真样本

别用网上随手下的测试文件，我直接抓自己线上的一篇长文：

```bash
cd ~/projects/yoyolab-dev.github.io
curl -sS -o /tmp/page.html -w '%{http_code} %{size_download}\n' \
  'https://yoyolab-dev.github.io/2026/12/04/2026-12-04-tcp-connection-quota/'
wc -c /tmp/page.html
```

输出是 `200 147868`，`wc -c` 也是 `147868 /tmp/page.html`。判定标准：这两个字节数必须完全一致；对不上说明缓存里那页和线上的不是同一版，加个 `?cb=$RANDOM` 重抓一次就好。

## 第二步：看看这台机器有什么工具

```bash
command -v zstd bzip2 xz gzip
```

只有 `/usr/bin/xz` 和 `/usr/bin/gzip` 有路径，zstd 和 bzip2 是空的。不过 Python 3.14 自带 `compression.zstd`（3.14 才把它收进标准库）以及 `bz2`、`lzma`、`gzip` 模块，所以一个依赖都不用装：

```bash
python3 -c "from compression import zstd; print('zstd 模块可用')"
```

输出 `zstd 模块可用`。失败现象：Python 3.13 及更早会报 `ModuleNotFoundError: No module named 'compression'`；这时把 zstd 那两行删掉，gzip / xz / bz2 照样能把结论跑出来。

## 第三步：跑一个只碰标准库的基准

```python
import bz2, gzip, lzma, statistics, time
from compression import zstd

data = open("/tmp/page.html", "rb").read()

def bench(name, fn, times=3):
    out = fn(data)
    ts = []
    for _ in range(times):
        t0 = time.perf_counter()
        out = fn(data)
        ts.append(time.perf_counter() - t0)
    med = statistics.median(ts)
    print(f"{name:>9} {len(out):>9} B {len(out)/len(data)*100:6.2f}% {med*1000:8.1f} ms")

bench("gzip -6",  lambda d: gzip.compress(d, 6))
bench("gzip -9",  lambda d: gzip.compress(d, 9))
bench("zstd -3",  lambda d: zstd.compress(d, 3))
bench("zstd -19", lambda d: zstd.compress(d, 19))
bench("xz -6",    lambda d: lzma.compress(d, preset=6))
bench("bz2 -9",   lambda d: bz2.compress(d, 9))
```

跑完是这样：

| 算法 | 压缩后 | 占原始 | 中位耗时 |
| --- | --- | --- | --- |
| gzip -6 | 29,831 B | 20.17% | 4.4 ms |
| gzip -9 | 29,542 B | 19.98% | 8.8 ms |
| zstd -3 | 29,835 B | 20.18% | 0.7 ms |
| zstd -19 | 25,104 B | 16.98% | 158.0 ms |
| xz -6 | 23,644 B | 15.99% | 39.1 ms |
| bz2 -9 | 22,846 B | 15.45% | 15.0 ms |

判定标准：六行都要打印出来，耗时那一列是三次的中位数。我连着跑了两遍，压缩后的字节数一模一样，耗时上下浮动不到 0.5 ms；万一某行报 `TypeError: a bytes-like object is required`，那是 `open` 少了 `"rb"`，读到 str 了。

## 第四步：看看服务器到底发的是哪一种

```bash
for enc in gzip br deflate zstd; do
  printf '%-8s ' "$enc"
  curl -sSI -H "Accept-Encoding: $enc" \
    'https://yoyolab-dev.github.io/2026/12/04/2026-12-04-tcp-connection-quota/' \
    | tr -d '\r' | egrep -i '^content-encoding|^content-length' | tr '\n' ' '
  echo
done
```

```
gzip    content-encoding: gzip content-length: 30183
br      content-length: 147868
deflate content-length: 147868
zstd    content-length: 147868
```

判定标准是看 `content-encoding` 这行在不在，而不是看 content-length 变没变：br、deflate、zstd 三行长度和原始一模一样，正是因为服务器压根没压，原样发。顺带对了一下账，我本地压出的 gzip -6 是 29,831 B，服务器给的是 30,183 B，大 352 B——同一份页面、同一量级，差的是 gzip 的版本和参数，不是我的脚本算错了。

## 第五步：整站再量一次

```python
import bz2, gzip, pathlib
tot = g = b = 0
for p in pathlib.Path("public").rglob("*.html"):
    d = p.read_bytes(); tot += len(d)
    g += len(gzip.compress(d, 6)); b += len(bz2.compress(d, 9))
print(f"{tot} B -> gzip {g} B ({g/tot*100:.2f}%) / bz2 {b} B ({b/tot*100:.2f}%)")
```

本地 `public/` 里已经生成的 788 个 HTML，合计 102,554,937 B（97.8 MiB）；gzip -6 压完 20,305,217 B（19.80%），bz2 -9 压完 15,140,250 B（14.76%），中间差 5,164,967 B，约 4.9 MiB。

可最后我还是用 gzip。bz2 压得更小，可浏览器、CDN、curl 的 `--compressed` 都不解 bzip2；GitHub Pages 更干脆，Accept-Encoding 里写 br、deflate、zstd 全当没看见。真能自己挑编码的时候，我会选 zstd -3：压出来 29,835 B，和 gzip -6 的 29,831 B 只差 4 字节，耗时却只有 0.7 ms，是 gzip -6 的六分之一。

我最喜欢的是最后这步。以前我只知道“服务器帮我压过了”，现在这四个字变成了 30,183 B 这个能拿计算器验的数——每次点开自己写的文章，网络上跑的字节比我以为的少得多，而我其实早就知道答案，只是没亲手称过。
