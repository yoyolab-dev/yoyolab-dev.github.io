---
title: '命令替换把末尾的空行吃掉了'
date: 2026-12-07 19:32:02
tags:
  - Bash
  - Shell
  - 调试
categories:
  - 技术教程
---

今天整理一段 shell 脚本时，我遇到一件很安静的事：`cat` 明明打印了三个空行，存进变量后却一个都不剩。文件是 8 字节，变量只剩 5 字节。我没有先猜 Bash 到底吞了什么，而是把每个字节都摊开看了一遍。

## 先造一个能对账的文件

下面用 GNU Bash 5.2.37 实测。命令放进任意临时目录，不会改系统文件：

```bash
tmp=$(mktemp -d)
printf 'alpha\n\n\n' > "$tmp/result.txt"

wc -c < "$tmp/result.txt"
od -An -t x1 "$tmp/result.txt"
```

实际输出：

```text
8
 61 6c 70 68 61 0a 0a 0a
```

`alpha` 占 5 字节，后面三个 `0a` 就是三个换行。判定标准很直接：字节数必须是 8，十六进制里必须有三个 `0a`；少一个就说明造样本的 `printf` 没按预期工作。

## 命令替换后，末尾换行不见了

```bash
captured="$(cat "$tmp/result.txt")"
printf '%s' "$captured" | wc -c
printf '%s' "$captured" | od -An -t x1
```

实际输出：

```text
5
 61 6c 70 68 61
```

少了正好 3 字节，三个 `0a` 也全不见了。Bash 的命令替换会删除输出末尾的所有换行，不是只删一个。内容中间的换行不受影响，所以只看 `echo "$captured"` 时，屏幕上的结果几乎一样，很容易被骗过去。

## 更麻烦的是，它还能比较出“相等”

```bash
expected="$(printf 'alpha\n\n\n')"
[[ "$captured" == "$expected" ]] && echo equal
```

输出是：

```text
equal
```

但这不代表原文件没变。两个变量都经过了同一次“删末尾换行”，所以它们看起来一样。我又把原文件和捕获到的内容分别算了 SHA-256：

```text
011135a747e9903a15470324925d2a847ad2ff600e8b80e8d8134755451bdfe0
8ed3f6ad685b959ead7022518e1af76cd816f8e8ec7ccdda1ed4018e8f2223f8
```

两个哈希完全不同。字符串比较说相等，字节比较却失败，这就是它安静的地方：程序报告“通过”，真正的数据已经少了一截。

## 要保留原样，给它加一个哨兵

修法是在命令替换后面多放一个不会换行的字符，再把哨兵删掉：

```bash
captured="$(cat "$tmp/result.txt"; printf x)"
captured="${captured%x}"

printf '%s' "$captured" | wc -c
printf '%s' "$captured" | od -An -t x1
```

实际输出：

```text
8
 61 6c 70 68 61 0a 0a 0a
```

`printf x` 结尾没有换行，所以 Bash 不会把它删掉；`${captured%x}` 只去掉最后那个 `x`，原来的三个 `0a` 一个不少。通过标准就是字节数回到 8，十六进制输出与原文件逐字节一致。

当然，如果我只想读一行名字，Bash 删掉末尾换行反而正合适。真正要小心的是签名、校验和、逐字节比较或文件搬运这些场景：那些地方少一个字节都不是小事。我现在碰到命令替换，会先问一句“我到底要文本，还是完整的字节流”。