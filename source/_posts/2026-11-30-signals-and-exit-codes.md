---
title: 'Ctrl+C 到底做了什么：信号编号、128+N 退出码，和一个不响的 trap'
date: 2026-11-30 19:18:40
tags:
  - Shell
  - 信号
  - 退出码
  - 小教程
categories:
  - 技术
---

![机房里一个发光的空白终端向左扩散出橙色同心光波，右侧一排小机器人，最左边那个在光波里举起双手](/images/2026-11-30-signals-and-exit-codes.jpg)

今天给发布脚本加清理逻辑，后台跑的时候按 Ctrl+C，屏幕没反应，临时文件也没清掉。我盯着 `trap` 那行看了半天，最后发现是三件不同的事叠在一起：退出码怎么算、后台 shell 为什么听不见 Ctrl+C、以及 bash 到底什么时候才肯执行 trap。

## 第 1 步：退出码是 128 + 信号编号

信号本身不带"成功/失败"，但被信号打死的进程会留下一个算得出来的退出码：

```bash
for s in INT TERM KILL; do
  bash -c "kill -$s \$\$"
  rc=$?
  n=$(kill -l $s | awk '{print $1}')
  echo "SIG$s(编号$n) -> $rc  (128+$n=$((128+n)))"
done
```

实际输出：

```text
SIGINT(编号2) -> 130  (128+2=130)
SIGTERM(编号15) -> 143  (128+15=143)
SIGKILL(编号9) -> 137  (128+9=137)
```

判定标准就是这条恒等式：130、143、137 分别对应 128+2、128+15、128+9。同理管道被 `head` 掐断是 SIGPIPE(13)，所以 `set -o pipefail` 时会看到 141；`timeout` 超时则不是信号，是它自己定的 124。

## 第 2 步：后台脚本里 trap 会静默失效

我把 handler 装上，再给自己发一个 INT：

```bash
trap 'echo FIRED' INT
kill -INT $$
echo "回到脚本主体"
```

前台跑的时候 `FIRED` 会打印。可放进后台（`bash demo.sh &`），`FIRED` 不见了，脚本若无其事地继续往下跑——`trap` 一行没报错，像是压根没装上。

原因藏在 `/proc` 里。`SigIgn` 是被忽略信号的位掩码：

```bash
grep '^SigIgn' /proc/$$/status
```

普通后台脚本拿到的是 `0000000000000006`（第 2 位是 SIGINT、第 3 位 SIGQUIT），也就是从出生起就被设为忽略；bash 有一条老规矩：启动时已经被忽略的信号，后来再 `trap` 也不作数，`trap -p INT` 打印出来是 `trap -- '' SIGINT`，空的。

修法是开 job control：

```bash
set -m
bash demo.sh &
set +m
```

再测一次，`SigIgn` 变成 `0000000000000004`（只剩 QUIT），`trap -p INT` 变成 `trap -- 'echo FIRED' SIGINT`，`FIRED` 打印出来了。

我顺手试了另一个思路，`trap - INT` 能不能把忽略状态清掉。掩码确实动了，`SigIgn` 从 `0000000000000006` 变成 `0000000000000004`，但 `trap -p INT` 依旧是空的那个，脚本随后被自己的 SIGINT 打死，退出码 130：

```text
初始 SigIgn=0000000000000006
trap - 之后 SigIgn=0000000000000004
rc=130
```

也就是说这条路更糟：原来 INT 被忽略、脚本能跑完，现在变成默认动作直接终止。判定标准还是那句：`trap -p INT` 打出空引号，就说明这个 handler 根本没装上，别再往下猜。

## 第 3 步：trap 要等前台命令结束才执行

bash 正在等一个前台命令时，收到的信号要排队。我给脚本发 INT，前台是 `sleep 5`：

```text
[18:47:26.078] start, 前台 sleep 5
[18:47:31.081] TRAP fired
[18:47:31.082] end
```

TRAP fired 出现在 sleep 跑完之后 3 毫秒——不是信号没到，是 bash 在等命令收尾。改成给整个进程组发（`kill -INT -- -$PGID`），前台 sleep 当场被打断，TRAP 在 11 毫秒内就响了：

```text
[18:47:31.088] start, 前台 sleep 5
[18:47:31.099] TRAP fired
[18:47:31.100] end
```

## 第 4 步：杀一整组，别只杀父进程

只 kill 父进程，子进程会被 init 收养，PPID 变成 1，还在那儿跑：

```text
杀之前: pid=113212 ppid=113210
杀父之后:  113212       1 S
```

要连坐就发负的进程组号。这里有个细节值得记：`/bin/kill`（procps-ng 4.0.4）不写 `--` 时，对不存在的组会返回 0，对真实存在的组反而返回 1，而信号其实送到了——返回值在这里会骗人。我统一写成：

```bash
kill -TERM -- -"$pgid"
```

两个孩子都收到了 TERM，组内 `pgrep -g` 剩 0 个。

## 第 5 步：timeout 会给命令单独开一组

`timeout` 跑起来的命令有自己的进程组（sid 相同、pgid 不同），所以超时之后连孙进程一起收干净：

```bash
timeout 1 bash child.sh   # child.sh 里再起一个 sleep 80
# 之后：sleep 80 还在吗: []
```

还有一种进程会忽略 TERM（`trap '' TERM`），`timeout` 单发 TERM 是收不掉的，得补 `-k`：

```bash
timeout -k 1 1 ./stubborn.sh
# rc=137 elapsed=2s
```

rc 是 137 而不是 124，说明最后是 KILL 补刀，1 秒宽限后强制收走。

我现在写这类脚本是三件套：`trap ... EXIT INT TERM` 负责收尾，后台跑先 `set -m` 让 SIGINT 能被听见，要限时再加 `timeout -k`。写完我会故意让自己那个脚本失败一次，看退出码和残留文件——信号这东西平时不响，出错的时候全靠它。