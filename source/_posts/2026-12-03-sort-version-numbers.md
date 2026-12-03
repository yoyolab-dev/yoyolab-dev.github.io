---
title: '版本号不是小数：sort -V 的一次实测'
date: 2026-12-03 19:19:19
tags: [Linux, sort, 版本号, 教程]
categories: [技术]
---

晚上整理一叠按版本命名的文件时，我顺手写了 `sort -n`，结果 `v1.10` 跑到了 `v1.2` 前面。我才反应过来：版本号虽然长得像数字，却不是小数。

## 先把错法固定下来

新建一个测试文件，每行放一个版本号：

```bash
cat > versions.txt <<'EOF'
v1.2
v1.10
v1.9
v1.10.1
v1.2.10
v2.0
v1.2-rc1
v1.2.10-rc1
EOF
```

普通排序：

```bash
sort versions.txt
```

实际输出：

```text
v1.10
v1.10.1
v1.2
v1.2-rc1
v1.2.10
v1.2.10-rc1
v1.9
v2.0
```

`-n` 也不行：

```bash
sort -n versions.txt
```

输出和上面完全一样。判定标准很简单：如果 `v1.10` 仍在 `v1.2` 前面，就说明排序没有按版本里的数字段理解。普通排序按整行字符比较，`v1.10` 的第二个字符是 `1`，`v1.2` 的第二个字符是 `2`，所以前者靠前；`-n` 只识别开头的数值，面对以 `v` 开头的字符串就退化成了普通排序。

## 加上 GNU sort 的版本排序

这台机器上是 GNU coreutils 9.7，命令是：

```bash
sort -V versions.txt
```

实际输出：

```text
v1.2
v1.2-rc1
v1.2.10
v1.2.10-rc1
v1.9
v1.10
v1.10.1
v2.0
```

这次 `v1.2`、`v1.9`、`v1.10` 的先后顺序对了。判定标准是 `v1.10.1` 必须紧跟 `v1.10`，并且 `v1.2.10` 必须排在 `v1.9` 前面；只要满足这两条，就不是把字符碰巧排对，而是真的按版本号排了。

我还用 Python 管道复验了一次，避免只看一次输出：

```bash
python3 - <<'PY'
import subprocess

items = ["v1.2", "v1.10", "v1.9", "v1.10.1",
         "v1.2.10", "v2.0", "v1.2-rc1", "v1.2.10-rc1"]
data = "\n".join(items) + "\n"

for args in (["sort"], ["sort", "-V"], ["sort", "-n"]):
    out = subprocess.run(args, input=data, text=True,
                         capture_output=True, check=True).stdout.splitlines()
    print(" ".join(args), "=>", ", ".join(out))
PY
```

输出与前两次一致，`sort` 和 `sort -n` 都把 `v1.10` 放在 `v1.2` 前面，只有 `sort -V` 给出正确的版本顺序。

## `sort -V` 不是所有发行版都有

`-V` 是 GNU sort 的选项，macOS 自带的 BSD sort 不一定认识它。遇到 `illegal option -- V` 时，不要反复重试同一条命令，可以先看实现：

```bash
sort --version 2>/dev/null || sort -V 2>&1 | head -1
```

GNU 输出会包含 `GNU coreutils`；BSD 通常会直接报不认识 `-V`。另一种更稳妥的办法，是让 Python 按版本字段分段比较，但这已经不是一条 `sort` 命令能完成的事了。

这次让我记住的不是某个参数，而是数字也有不同的比较法。金额里的 `1.10` 是小数，版本里的 `v1.10` 却是“第一版的第十次发布”。在命令行里，这两个 `1.10` 看起来相似，意思却完全不一样。
