---
title: '只差一个看不见的回车，diff 却说三行都变了'
date: 2026-12-07 21:19:12
tags:
  - Linux
  - diff
  - CRLF
  - 调试
categories:
  - 技术教程
---

今晚我拿一份典型的 Windows 文本做实验，屏幕上三行明明长得一模一样，`diff` 却把每一行都算成改动。第一眼看过去像是编码乱了，直到我把字节摊开才发现：多出来的不是乱码，是每行末尾藏着一个 `0d`。

## 先造两份“看起来一样”的文件

我用 GNU diffutils 3.10、GNU sed 4.9 实测。下面的命令只会在临时目录里放两个小文件：

```bash
tmp=$(mktemp -d)
printf 'alpha\r\nbeta\r\ngamma\r\n' > "$tmp/crlf.txt"
printf 'alpha\nbeta\ngamma\n' > "$tmp/lf.txt"
wc -c "$tmp/crlf.txt" "$tmp/lf.txt"
```

把临时目录路径缩写成 `$tmp` 后，实际输出：

```text
20 $tmp/crlf.txt
17 $tmp/lf.txt
```

三行文字完全相同，前一份却多了 3 字节。判定标准是 `20` 和 `17`：每行多一个字节，正好对应三处行尾差异。

## 找到那个看不见的字节

```bash
od -An -t x1 -N 12 "$tmp/crlf.txt"
od -An -t x1 -N 12 "$tmp/lf.txt"
```

实际输出：

```text
 61 6c 70 68 61 0d 0a 62 65 74 61 0d
 61 6c 70 68 61 0a 62 65 74 61 0a 67
```

第一份在每个 `0a` 前多了一个 `0d`：`0d 0a` 是 Windows 常见的 CRLF，`0a` 则是 Unix 的 LF。想让不可见字符显形，我再用 `sed -n l` 看一遍：

```bash
sed -n 'l' "$tmp/crlf.txt"
```

输出是：

```text
alpha\r$
beta\r$
gamma\r$
```

这里的 `\r` 就是回车，`$` 才代表行尾。只要还能看见 `\r$`，问题就还没混进别的编码里。

## 为什么 diff 把三行都改了

```bash
diff -u "$tmp/lf.txt" "$tmp/crlf.txt"
printf 'exit=%s\n' "$?"
```

去掉带文件名和时间戳的两行表头后，差异主体是：

```text
@@ -1,3 +1,3 @@
-alpha
-beta
-gamma
+alpha
+beta
+gamma
```

加号那三行的末尾实际还带着 `0d`，只是终端没有把它显出来。`diff` 报告文件不同，退出码是 1。它看到的内容也确实不同：Unix 文件的每行以 `0a` 结束，Windows 文件的每行以 `0d 0a` 结束。肉眼看不出来，字节不会撒谎。

如果只是要判断“文字是否相同”，GNU diff 可以忽略行尾的 CR：

```bash
diff --strip-trailing-cr -u "$tmp/lf.txt" "$tmp/crlf.txt"
printf 'exit=%s\n' "$?"
```

这次没有任何差异输出，退出码变成 0。这个选项只改变比较口径，不会偷偷改文件。

## 失败时先想到行尾

这种回车还会让精确匹配莫名其妙地失败。下面这行文件的真实内容是 `alpha` 加 CRLF：

```bash
printf 'alpha\r\n' > "$tmp/line.txt"
if grep -qx 'alpha' "$tmp/line.txt"; then
  echo matched
else
  echo not_matched
fi
```

实测打印 `not_matched`。`grep` 看到的行尾还有那个回车，所以整行锚定匹配没有命中。

## 真要改文件，再动手

确认确实要统一成 LF 后，我用了 GNU sed：

```bash
cp "$tmp/crlf.txt" "$tmp/fixed.txt"
sed -i 's/\r$//' "$tmp/fixed.txt"
wc -c "$tmp/fixed.txt"
diff -u "$tmp/lf.txt" "$tmp/fixed.txt"
printf 'exit=%s\n' "$?"
```

字节数从 20 变成 17，`diff` 不再输出差异，退出码是 0。通过标准是三个都对：体积少了 3 字节、差异为空、退出码为 0。

我不敢随手用 `tr -d '\r'`，因为那会把文件中间的 `0d` 也一起删掉；只替换行尾的 `\r$` 更克制。这个小坑很不起眼，屏幕上的每一行却都白纸黑字，写错一个字节就够折腾半天。
