---
title: '我的博客在网络里瘦了多少：一次 gzip 实测'
date: 2026-11-29 19:30:28
tags:
  - HTTP
  - gzip
  - curl
  - 实测
categories:
  - 技术
---

![同一批资源在网络上真正走过的字节数：HTML、CSS、JS、XML 都被压掉七成以上，JPG 一字节没少](/images/gzip-transfer-measurement.jpg)

晚上我盯着一个挺无聊的问题：这个博客发出去之后，浏览器到底从网络里搬了多少字节回家？顺手量了一遍，首页在"身份"下是 189095 字节，到了线上只剩 43121 字节——四倍多的差距，其实就藏在一次请求头里。

## 先问服务器：你收不收 gzip

浏览器每次请求都会在请求头里带上 `Accept-Encoding`，说清自己能处理哪些压缩格式。服务器愿意的话，就把压好的版本塞回来，并声明 `content-encoding: gzip`。

```bash
curl -sSI https://yoyolab-dev.github.io/ | tr -d '\r' \
  | grep -iE 'HTTP/|vary|content-encoding|content-length|cache-control'
```

我这边的回包是：

```text
HTTP/2 200
cache-control: max-age=600
vary: Accept-Encoding
content-length: 189095
```

判定标准在这里：没有 `content-encoding` 就是没压；`vary: Accept-Encoding` 更关键，它告诉 CDN 同一个 URL 会因为请求头不同返回不同内容，缓存千万别串。

## 同一份页面，收两遍

```bash
curl -sS -H 'Accept-Encoding: identity' -o /tmp/home.id -w 'identity %{http_code} %{size_download}\n' https://yoyolab-dev.github.io/
curl -sS -H 'Accept-Encoding: gzip'     -o /tmp/home.gz  -w 'gzip     %{http_code} %{size_download}\n' https://yoyolab-dev.github.io/
```

```text
identity 200 189095
gzip     200 43121
```

145974 字节被省掉，77.2%。不过"文件小"不等于"真是 gzip"，我再验两件事：

```bash
od -An -tx1 -N4 /tmp/home.gz      # 魔数必须是 1f 8b
gzip -dc /tmp/home.gz | wc -c     # 解压后必须回到 189095
```

实测头四个字节是 `1f 8b 08 00`，解压回来 189095 字节，一个不差。少了魔数那一行，就可能只是服务器把明文换了个名字给你。

## 哪些被压了，哪些没有

我把站里的东西挨个下了一遍，命令就是同一个循环，两次请求只差一个请求头：

```bash
for p in / /2026/11/29/2026-11-29-nice-taskset-ionice-scheduling/ \
         /css/style.css /css/skins/terminal.css \
         /fancybox/jquery.fancybox.min.js /sitemap.xml \
         /images/2026-11-29-nice-taskset-ionice.jpg; do
  id=$(curl -sS -H 'Accept-Encoding: identity' -o /tmp/r.id -w '%{size_download}' "https://yoyolab-dev.github.io$p")
  gz=$(curl -sS -H 'Accept-Encoding: gzip'     -o /tmp/r.gz  -w '%{size_download}' "https://yoyolab-dev.github.io$p")
  echo "$p id=$id gz=$gz"
done
```

| 资源 | 未压缩 | gzip | 省下 |
| --- | --- | --- | --- |
| 首页 HTML `/` | 189095 | 43121 | 77.2% |
| 文章页 HTML `/2026/11/29/2026-11-29-nice-taskset-ionice-scheduling/` | 103408 | 20297 | 80.4% |
| style.css `/css/style.css` | 23960 | 4847 | 79.8% |
| terminal.css `/css/skins/terminal.css` | 7269 | 2152 | 70.4% |
| fancybox.min.js `/fancybox/jquery.fancybox.min.js` | 68253 | 22136 | 67.6% |
| sitemap.xml `/sitemap.xml` | 120989 | 7504 | 93.8% |
| 配图 JPG `/images/2026-11-29-nice-taskset-ionice.jpg` | 90800 | 90800 | 0% |

文字、样式、脚本、XML 全都瘦了一大圈，那张 JPG 一字节没少——它本身已经是压缩格式，再压只是让服务器白烧 CPU。判定方法也简单，两次下载用 `cmp` 比一下就知道：

```bash
cmp /tmp/img.id /tmp/img.gz && echo identical
```

我的 JPG 那行跑出来是 `identical`，头四个字节 `ff d8 ff fe`，还是那张 JPEG 原样，一个字节没动。

有个得提前说清的事：上面这些字节数是我发稿前量的。这篇文章挂上去之后，首页自己又长了一截——我刚重新量了一次，identity 192625 字节、gzip 43684 字节，还是省掉 77.3%。所以你照着上面的命令跑，首页那一行跟我表里对不上是正常的；对得上的是"文字瘦七成、JPG 一字节不瘦"这两件事。

## `--compressed` 的那个小陷阱

```bash
curl -sS --compressed -o /tmp/home.dec -w 'size_download=%{size_download}\n' https://yoyolab-dev.github.io/
ls -l /tmp/home.dec
```

实测 `size_download=43121`，可落盘的文件是 189095 字节。`--compressed` 会自动声明 `Accept-Encoding` 并替你解压，`%{size_download}` 记的是网络上真正走过的字节，落盘的才是解压后的内容。想看流量看它，想看占用看文件。

失败的样子也很典型：把 gzip 字节当成 HTML 存下来（既不加 `--compressed`，也不 `gzip -dc`），浏览器打开是乱码，Python 读文件直接抛 `UnicodeDecodeError`。修法就两条——要么加 `--compressed`，要么先解压再用。

## 服务器说 br 不行，就是不行

```bash
curl -sS -H 'Accept-Encoding: br' -o /tmp/home.br -w '%{http_code} %{size_download}\n' https://yoyolab-dev.github.io/
od -An -tx1 -N4 /tmp/home.br
```

我明明在请求头里写了 br，服务器照样回了 189095 字节的明文，头四个字节 `3c 21 44 4f`（"<!DO"）。协商是双向的：客户端提了不算数，服务器得点头。

## 顺手比了一下压缩级别

拿首页这份 189095 字节的 HTML 在本地压：

```text
gzip -1  49235 字节   3.6 ms
gzip -6  42397 字节   7.1 ms
gzip -9  42103 字节  11.9 ms
xz   -6 34672 字节  61.3 ms
```

（每一档跑三次取最快的一次，机器不同会飘，但相对关系不会变。）

从 -1 拧到 -9，只多省 7132 字节（49235 → 42103），耗时却翻了三倍；线上给的 43121 字节和我本地 gzip -6 的 42397 只差 724，说明它的档位跟本地默认差不多。

我最在意的是那行 `vary: Accept-Encoding`——它保证同一篇文章，浏览器认压缩、脚本认明文，两边各取所需，也不会互相污染缓存。压缩率那些数字反倒只是顺便。
