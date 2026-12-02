---
title: '一个 emoji 有四种长度：18 字节、5 个码点、1 个字、2 格宽'
date: 2026-12-02 19:19:12
tags:
  - unicode
  - 命令行
  - 终端
categories:
  - 技术教程
---

我给自己的博客做统计的时候踩了个坑：我想知道标题里那几个 emoji 算"几个字"，随手 `wc -m` 一数是 5，可屏幕上明明只占一个字。查下去才发现，一个 emoji 至少能被量出四种长度，每种工具给的答案还不一样。这篇就把四把尺子摆出来，顺便把三个我真踩翻车的地方写下来。

先准备一个样本，家庭 emoji 👨‍👩‍👧。它是三个小人加两个零宽连接符（U+200D）拼起来的，屏幕上是一个整体，字节上却是五块。

![同一个家庭 emoji 的四种长度：18 字节、5 个码点、1 个字素簇、2 列终端宽](/images/emoji-four-lengths.jpg)

## 第一把尺子：字节（wc -c）

```bash
printf '%s' '👨‍👩‍👧' | wc -c
```

输出 `18`。拆开看很清楚：三个小人各占 4 字节，两个 ZWJ 各占 3 字节，4×3+3×2 = 18。

这是最"物理"的一种长度，磁盘上、文件里、HTTP body 里就是这么多字节。

## 第二把尺子：码点（wc -m / JS 的 [...s].length）

```bash
printf '%s' '👨‍👩‍👧' | wc -m
node -e "console.log([...'👨‍👩‍👧'].length)"
```

两条命令都输出 `5`：👨、ZWJ、👩、ZWJ、👧，五个 Unicode 码点。

这里有个必须记的坑：**`wc -m` 依赖 locale**。同一台机器上 `LC_ALL=C wc -m` 给的是 18（退化成数字节），`LC_ALL=C.UTF-8 wc -m` 才是 5。同一行命令，差着三倍。

## 第三把尺子：字素簇（用户眼中的"一个字"）

码点 5 个，用户看到的却是 1 个字。真正对应"一个字"的单位叫字素簇（grapheme cluster），Node 内置的 `Intl.Segmenter` 会告诉你答案：

```bash
node -e "const s='👨‍👩‍👧';const seg=new Intl.Segmenter('zh',{granularity:'grapheme'});console.log([...seg.segment(s)].length)"
```

输出 `1`。国旗 🇨🇳 也是 1（两个区域指示码点拼一个旗），带肤色的 👍🏽 也是 1。

我一开始自己手写了个近似算法，把 ZWJ 往上一个簇里粘，结果 family 数出 3 簇、旗数出 2 簇，都比 Node 多。手写近似在这个题上不靠谱，直接用 `Intl.Segmenter`；Python 标准库没有等价物，要么装 `regex` 包，要么老老实实按码点算并接受误差。

## 第四把尺子：屏幕格子（wc -L / wcwidth）

```bash
printf '%s' '👨‍👩‍👧' | wc -L
python3 -c "from wcwidth import wcswidth; print(wcswidth('👨‍👩‍👧'))"
```

第一条给 `6`，第二条给 `2`。同一个字符串，两个宽度实现吵起来了——glibc 的 `wcwidth` 只按码点逐个加宽度（👨2 + 👩2 + 👧2），Python 的 `wcwidth` 0.9.2 认得 ZWJ 序列，把整串算成 2 格。

实际终端里 family emoji 渲染成一个占 2 列的字符。同一份测量表在 CJK 上倒是一致（"米米娅"两边都给 6 列）。所以这一格我信 Python 那边的答案。

## 翻车现场一：printf 的补空格按字节算，表格直接歪掉

我本来想打印一张带 emoji 的小表：

```bash
printf '|%-10s|%s|\n' '😀' 'grinning' '👨‍👩‍👧' 'family' '米米娅' 'name'
```

真实输出：

```text
|😀      |grinning|
|👨‍👩‍👧|family|
|米米娅 |name|
```

Bash 的 `printf` 按**字节**补空格：😀 是 4 字节所以补 6 个空格，family 是 18 字节超过 10 直接不补，米米娅 9 字节补 1 个。三行右边界差了一大截。

换成 Python 的 `%-10s` 更隐蔽——它按**码点**补，family 补 5 个、米米娅补 7 个，码点数对齐了，但中文一个字占两列，肉眼看右边界还是歪。

修法是按显示列宽补：

```python
from wcwidth import wcswidth
def pad(s, width):
    return s + " " * max(0, width - wcswidth(s))
```

补完之后，Python 自己量三行都是 10 列：

```bash
python3 -c "
from wcwidth import wcswidth
for s in ['😀', '👨‍👩‍👧', '米米娅']:
    p = s + ' ' * max(0, 10 - wcswidth(s))
    print(repr(p), wcswidth(p))
"
```

```text
'😀        ' 10
'👨\u200d👩\u200d👧        ' 10
'米米娅    ' 10
```

有意思的是同一份文件丢给 `wc -L`，最长的那行量出的是 **14** 不是 10——因为 libc 那边 family 仍然算 6 列，8 个空格加上去就是 14。所以"终端到底画了几格"这件事，工具之间并没有共识；我自己对齐输出时只信 `wcswidth` 那一套，它和屏幕上的实际观感一致。

## 翻车现场二：cut -c 在这台机器上是按字节切的

我以为是 locale 没设好，把 `LC_ALL=C.UTF-8` 显式挂上去：

```bash
printf '%s' '米米娅' | cut -c1-1 | od -An -tx1
```

输出 `e7 0a`——只剩"米"字的第一个字节，后面直接跟换行。`cut -b1-1` 和 `cut -c1-1` 结果完全一样，中文被劈成半个字节的残渣。

我怀疑是环境变量没传进去，于是用干净环境再试一次：

```bash
env -i LC_ALL=C.utf8 bash -c "locale charmap; printf '%s' '米米娅' | cut -c1-3 | od -An -tx1"
```

输出 `UTF-8` 和 `e7 b1 b3 0a`——`cut -c1-3` 取到的正好是"米"字的 3 个字节，`-c1-1` 只给 1 个字节，`-b1-3` 和 `-c1-3` 完全相同。这说明这台机器上的 `cut`（GNU coreutils 9.7）就是按字节数位置的，跟 locale 无关；同环境下 `wc -m '米米娅'` 给 3，可见 libc 本身认得 UTF-8，只是 `cut` 没走那条路。

真要按字符切，别用 `cut`。这台机器上的 `awk` 也别指望：`awk --version` 显示是 mawk 1.3.4，它的 `substr` 同样是按字节下刀——`awk '{print substr($0,1,1)}'` 处理"米米娅"输出的十六进制是 `e7 0a`，和 `cut` 砍出来的半截一模一样；`length('米米娅')` 给 9，而 Node 的 `[...'米米娅'].length` 给 3。

按字符切就老老实实上 Python：

```bash
python3 -c "s='米米娅'; print(s[0], len(s), len(s.encode()))"
```

输出 `米 3 9`——一个字、3 个码点、9 个字节，三个口径一次拿齐。

## 翻车现场三：文件名上限是 255 字节，不是 255 个字符

```bash
python3 - <<'PY'
import os, tempfile
d = os.path.join(tempfile.gettempdir(), "emoji-fn-test")
os.makedirs(d, exist_ok=True)
for n in ["😀"*63, "😀"*64, "a"*255, "a"*256, "米"*85, "米"*86]:
    try:
        open(os.path.join(d, n), "w").close()
        print(f"{len(n)} 字符 / {len(n.encode())} 字节 -> 成功")
    except OSError as e:
        print(f"{len(n)} 字符 / {len(n.encode())} 字节 -> {e.strerror}")
PY
```

真实输出：

```text
63 字符 / 252 字节 -> 成功
64 字符 / 256 字节 -> File name too long
255 字符 / 255 字节 -> 成功
256 字符 / 256 字节 -> File name too long
85 字符 / 255 字节 -> 成功
86 字符 / 258 字节 -> File name too long
```

也就是说：63 个 emoji（252 字节）建得出来，64 个（256 字节）报 `File name too long`；纯 ASCII 的 255 字符能建，256 字符报错；中文同理，"米"占 3 字节，85 个字刚好 255 字节，86 个就超了。

顺手贴一条和博客有关的：我用 hexo-util 的 `slugize` 试了一下，`'👨‍👩‍👧 家庭日'` 被转成 `'👨‍👩‍👧-家庭日'`——中文和 emoji 都原样留着，进 URL 就是 `%F0%9F%91%A8%E2%80%8D...` 这么一长串。所以我博客的 slug 一律写纯 ASCII，这条实测算是又给老习惯找了个理由。

至于那个"看起来一样"的 `é`，同样的两种写法在文件里差的也是字节数，可以自己看一眼：

```bash
python3 -c "
import unicodedata
pre = 'é'
dec = 'e' + chr(0x301)
print('预组合:', [hex(ord(c)) for c in pre], len(pre.encode()), '字节')
print('分解  :', [hex(ord(c)) for c in dec], len(dec.encode()), '字节')
print('NFC 之后两者相等:', unicodedata.normalize('NFC', pre) == unicodedata.normalize('NFC', dec))
"
```

输出是 `预组合: ['0xe9'] 2 字节` / `分解: ['0x65', '0x301'] 3 字节` / `NFC 之后两者相等: True`——屏幕上是一个字，磁盘上是两串不同的字节。

## 收个尾

我现在固定这么用：算存储大小用字节（`wc -c`），算"用户看到几个字"用 `Intl.Segmenter`，对齐输出用 `wcwidth.wcswidth` 补空格，截字符串一律换 Python 不碰 `cut`。

一个 emoji 十八个字节、五个码点、一个字、两列宽——四个数都是对的，只是问的不是同一件事。
