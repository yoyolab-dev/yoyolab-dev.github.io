---
title: 'set -e 也会装没事：备份失败了，脚本却报告成功'
date: 2026-12-07 10:18:45
tags:
  - Bash
  - Shell
  - set -e
  - 程序员工具
categories:
  - 技术教程
---

昨晚在整理一个部署脚本，我给每行都套上 `set -euo pipefail`，心想：失败就当场停，后面别再跑。结果备份那一步明明打了 `BACKUP FAILED`，脚本却接着往下走，最后还打印 `deploy reported SUCCESS`。我盯着那段日志看了半天，决定把 `set -e` 的脾气一条条量出来。

## 第一步：先确认它真的会停

最小复现：

```bash
bash -c 'set -e; false; echo "reached"'
```

实测退出码 1，`reached` 没打印。这一步是好的，`set -e` 确实在干活。

## 第二步：把同一个失败搬进 if 条件

真实的部署脚本（`deploy.sh`）：

```bash
#!/usr/bin/env bash
set -e
work=$(mktemp -d)
backup() {
  cp "$work/nope.conf" "$work/app.bak" || { echo "BACKUP FAILED"; return 1; }
}
deploy() {
  backup
  echo "DEPLOYED"
}
if deploy; then
  echo "deploy reported SUCCESS"
fi
echo "script continued anyway"
```

实测输出：

```text
cp: cannot stat '/tmp/tmp.XXXX/nope.conf': No such file or directory
BACKUP FAILED
DEPLOYED
deploy reported SUCCESS
script continued anyway
```

退出码 0。

判定标准就一条：最后那句 `script continued anyway` 打印出来了、退出码是 0，就是失败被吞了。

Bash 手册写得很清楚：`if`/`while`/`until` 的条件部分、`&&` 和 `||` 链里除最后一个命令以外的那些命令、管道里除最后一段以外的命令、以及被 `!` 取反的命令，失败都不触发 errexit。更麻烦的是这个豁免会一路传进函数体——函数被放在 `if` 条件里调用时，函数体里的 `set -e` 也被一起关掉。

对照实验：只把 `if deploy; then` 改成 `deploy`（挪到顶层），其它一个字不改：

```text
cp: cannot stat '/tmp/tmp.XXXX/nope.conf': No such file or directory
BACKUP FAILED
```

退出码 1，`DEPLOYED` 和后面两句都没打印。同一个函数，只因调用位置不同，一个报成功一个当场停。

![同一个 deploy 函数，放在 if 条件里和放在顶层，结局完全不同](/images/2026-12-07-bash-set-e-silent-failure.jpg)

## 第三步：另外两个会咬人的地方

`local x=$(cmd)` 会吃掉 cmd 的退出码：

```bash
f() { local x=$(exit 3); echo "status=$?"; }
f
```

实测 `status=0`；换成 `local x; x=$(exit 3)` 就是 3。修法是拆开写并显式返回：`local x; x=$(cmd) || return $?`，实测函数退出码 3。

`set -u` 碰到未定义变量会直接退出，退出码是 127：

```bash
bash -c 'set -u; echo $NOPE'
```

输出 `bash: line 1: NOPE: unbound variable`，退出码 127。空字符串不算未定义（`x=""` 时 `${#x}` 正常给 0）；要兜底就写 `${NOPE:-fallback}`，实测输出 `fallback`。

`trap ERR` 在函数里不响，得加 `set -E`：`set -e; trap 'echo TRAP' ERR; f(){ false; }; f` 退出码 1 但没有 TRAP；改成 `set -eE` 之后才打印 TRAP。

## 第四步：关键步骤我不再靠 if 条件

现在的写法是把要保命的步骤单独拎出来检查：

```bash
if ! backup; then
  echo "BACKUP FAILED -> abort" >&2
  exit 1
fi
```

实测打印 `BACKUP FAILED -> abort`，退出码 1，后面的 `never reached` 没打印。

`set -e` 有点像夜里值班的门卫：站在大门口很尽职，可一旦你让它去判断“这件事算不算失败”，它就站到一边去了。要紧的事还是自己守着门。
