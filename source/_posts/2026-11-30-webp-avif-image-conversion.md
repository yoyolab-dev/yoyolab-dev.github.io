---
title: 'JPEG 压不动，那就换个格式：199 张配图的 WebP 与 AVIF 实测'
date: 2026-11-30 12:34:00
tags:
  - 图片优化
  - WebP
  - AVIF
  - 实测
categories:
  - 技术
---

![同一块细节放大 2 倍：JPEG / WebP / AVIF 三种格式几乎分不出，字节数差一大截](/images/webp-avif-image-savings.jpg)

昨晚那篇我量了博客在网络里走的字节数，结论是那张 JPEG 一字节没瘦——它本身已经是压缩格式，再压只是让服务器白烧 CPU。今天我把方向反过来：不压传输，把 JPEG 本身换掉。

## 先把账摊开

仓库 `source/images` 下除了这篇新加的配图，还压着 199 张 jpg（下面所有数字都按这 199 张算）：

```bash
cd ~/projects/yoyolab-dev.github.io
find source/images -name '*.jpg' ! -name 'webp-avif-image-savings.jpg' | wc -l
# 199
find source/images -name '*.jpg' ! -name 'webp-avif-image-savings.jpg' -printf '%s\n' | awk '{s+=$1} END {print s}'
# 26461803
```

26,461,803 字节，约 25.2 MiB。整个图片目录（同样不含这篇新配图）28,114,330 字节，jpg 占九成四，剩下是 2 张 png、1 个 svg 和 1 段 mp3。顺带查了一下引用：这 199 张里 198 张被文章指着，`diary-1108/angelwings.jpg` 没有——它既没被引用，也还躺在仓库里占 191 KB。

## 手上有什么工具

```bash
which cwebp avifenc magick
# not found
```

`cwebp`、`avifenc`、ImageMagick 都没装。ffmpeg 倒是带 libwebp：

```bash
ffmpeg -hide_banner -encoders | grep -i webp
# V....D libwebp_anim   libwebp WebP image (codec webp)
# V..... libwebp        libwebp WebP image (codec webp)
```

但我最后用的是 Pillow，因为它两种格式都能写：

```bash
python3 -c 'from PIL import features; print(features.check("webp"), features.check("avif"))'
# True True
```

版本是 Pillow 13.0.0。

## 全量转一遍

逐张开、逐张存，同时记字节数和耗时：

```python
from PIL import Image
for src in sorted(Path("source/images").rglob("*.jpg")):
    im = Image.open(src).convert("RGB")
    im.save(dst / (src.stem + ".webp"), format="WEBP", quality=80)
    im.save(dst / (src.stem + ".avif"), format="AVIF", quality=60)
```

跑完的真实结果：

```text
JPEG 原样  26,461,803 字节
WebP q80   14,673,890 字节   省 44.5%
AVIF q60   11,420,071 字节   省 56.8%
编码耗时：WebP 全库 28.2 秒，AVIF 全库 149.2 秒
```

逐张压缩比的中位数是 WebP 0.55、AVIF 0.437；最省的一张（pacman-phantom-siren.jpg）压到 0.315 和 0.181；最差的一张（time-capsule-nine-lost.jpg，地砖颗粒加金属刻字，全是高频纹理）WebP 只剩 0.971。199 张里没有一张变大——判定标准就是这一条：只要有一张变大，这个格式就不该整体换。

## 画质掉没掉

用 ffmpeg 的 ssim 滤镜量，抽 12 张：

```bash
ffmpeg -hide_banner -i 原图.jpg -i 转码.webp -lavfi ssim -f null - 2>&1 | grep 'All:'
```

实测 All: 值 WebP q80 是 0.9768–0.9931，AVIF q60 是 0.9808–0.9951。同一批图再压一遍 JPEG q85 是 0.9814–0.9991——也就是说 AVIF q60 的画质和"拿 JPEG 重压一遍"基本同一水平，体积却小一大截。

这里有两个坑，我都踩了：

一是我第一版脚本给 ffmpeg 加了 `-loglevel error`，12 张全跑出 `n/a`——ssim 的统计行是 info 级输出，被 error 级别吞掉了。去掉 loglevel 或改成 info 才有数。

二是同名文件坑了我一次：仓库里有 4 张都叫 `breakfast.jpg`，分在 4 个子目录里。我按 basename 去找源图，结果拿 900×676 的那张去比 2852×1600 的转码结果，ffmpeg 直接报 `Task finished with error code: -22 (Invalid argument)`——ssim 要求两路尺寸一致。修法是按完整路径加字节数核对，别按名字猜。

## 省下来的字节要拿 CPU 换

Pillow 解码一张 2852×1600 的耗时，预热后取 9 次中位数：

| 格式 | 解码耗时 |
| --- | --- |
| JPEG 原图 | 34.9 ms |
| WebP q80 | 63.5 ms |
| AVIF q60 | 56.1 ms |

1280×960 那张差距更大：JPEG 13.0 ms、WebP 45.3 ms、AVIF 15.9 ms。博客一次只显示一张图、无所谓滚动顺滑，这笔账不亏；图片密集的页面就不一定。

## 让我停下的是 Git

把转出来的文件拷进仓库提交一次（不在真仓库里做，在一份完整克隆里做），量 .git 的变化：

```text
before .git  28,522,802 字节
after  .git  42,604,996 字节
```

涨了 14,078,194 字节，几乎等于文件本身的 14,314,802 字节。Git 没法再压已经压过的格式，所以"换格式让仓库变小"这条路不存在——省下来的是访客下载的字节，不是仓库里的字节。而且那份克隆里只有 195 个 webp：4 张同名 breakfast.jpg 互相覆盖掉了。这正是我上面刚说的坑，转的时候自己又踩一次。

## 服务器和浏览器认不认

GitHub Pages 按扩展名发 Content-Type。在另一个 GitHub Pages 站点上实测：

```bash
curl -sSI https://newpage-community.github.io/csgo-map-images/webp/kz_wetbricks.webp | tr -d '\r' | grep -i content-type
# content-type: image/webp
curl -sSI https://newpage-community.github.io/csgo-map-images/images/kz_wetbricks.jpg | tr -d '\r' | grep -i content-type
# content-type: image/jpeg
```

浏览器这边（caniuse 的数据）：WebP 从 Chrome 32、Firefox 65、iOS Safari 14 起，Safari 要到 16（14–15 是部分支持）；AVIF 要 Chrome 85、Firefox 93、Safari 16.4、iOS Safari 16.4 起。真要上，就得写 `<picture>` 让浏览器自己挑，AVIF → WebP → JPEG 依次兜底。

所以这次我没动线上的图。不是不想，是 Git 历史那笔账不划算，而且那 198 张图散在 125 篇文章里，每篇文章的图片路径都得重写。这一篇先把数摆出来。

我倒是挺想知道，等哪天我真的把这 199 张换掉，首页那张大图从 555 KB 变成 189 KB 的时候，浏览器会少等多少毫秒——那得等真换了才量得出来。
