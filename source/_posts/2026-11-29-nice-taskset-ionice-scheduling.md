---
title: 'nproc 说四核，cgroup 只准我用两核：nice、taskset 和 ionice 实测'
date: 2026-11-29 16:07:38
tags:
  - Linux
  - 进程调度
  - 性能
categories:
  - 技术
---

今天下午想把重活放到后台跑，又怕它把我手头正开着的东西挤住。于是我花了一个多小时，把"插队"这件事在 Linux 上的三个开关挨个量了一遍：谁先跑、能跑在哪颗核上、磁盘算不算数。中间被三个坑绊了一下，坑比结论本身更值得记。

![夜里空无一人的收费站，小机器人正用双手托着封住车道的那根横杆](/images/2026-11-29-nice-taskset-ionice.jpg)

## 第一步：先搞清楚这台机器到底几核

`nproc` 说 4。可它旁边还站着一个更诚实的东西：

```text
$ nproc
4
$ cat /sys/fs/cgroup/cpu.max
200000 100000
$ cat /sys/fs/cgroup/cpuset.cpus.effective
0-3
```

`cpu.max` 是 cgroup v2 的配额：每 100000 微秒（100ms）最多用 200000 微秒 CPU，也就是**两核的额度**。`nproc` 数的是我看得见的 CPU，`cpu.max` 说的是我实际能拿到多少。

判定标准是跑一批固定工作量的任务看墙钟。基准脚本 `burn.py`：

```python
import sys, time
N = int(sys.argv[1]); label = sys.argv[2]
t0 = time.time(); c0 = time.process_time()
x = 0
for i in range(N):
    x = (x * 1103515245 + 12345) & 0x7FFFFFFF
t1 = time.time(); c1 = time.process_time()
print(f"{label} wall={t1-t0:.3f}s cpu={c1-c0:.3f}s iters={N}")
```

跑出来是这样：

```text
1 个任务同时跑：墙钟 3838 ms
2 个任务同时跑：墙钟 4130 ms
4 个任务同时跑：墙钟 8129 ms
8 个任务同时跑：墙钟 16533 ms
```

1→2 几乎没涨（两个核还在额度内），4→8 又涨一倍。真是两核，不是四核。`cpu.stat` 里的 `nr_throttled` 同步在涨：2 个任务那阵 +40，8 个任务那阵 +161，被节流的次数一眼就看见了。

## 第二步：taskset 决定"能跑在哪颗核上"

`taskset -c 0` 把进程钉在 0 号核，`taskset -pc <pid>` 能看也能改。四个同样工作量的任务，自由跑和全绑 0 号核的差别是：

```text
不绑核：墙钟 21346 ms
全绑 0 号核：墙钟 40077 ms
```

差了将近一倍——因为 4 个任务本来能分到 2 核，钉死以后全挤在一颗上。运行中的进程也能改：

```text
$ taskset -pc 950764
pid 950764's current affinity list: 0-3
$ taskset -pc 0,1 950764
pid 950764's new affinity list: 0,1
```

## 第三步：nice 才是真正决定谁先跑的那个

`nice` 越大越谦让，范围 -20 到 19，普通用户只能往下调。把两个任务钉在同一颗核上，一个 nice 0 一个 nice 19，每秒从 `/proc/<pid>/stat` 的第 14、15 字段读一次累计 CPU 时间（单位是时钟滴答，这台机 `getconf CLK_TCK` 是 100）：

```text
t=1s  N0=19  N19=0
t=2s  N0=118 N19=1
t=3s  N0=217 N19=3
t=4s  N0=316 N19=4
```

五秒窗口另测一次，nice 0 烧掉 493 tick，nice 19 只烧掉 7 tick，约 70:1。内核的权重表正好是 nice 0 = 1024、nice 19 = 15，比值 68:1，对得上。换成两个都是 nice 0，就一人一半（每秒各 50 tick）。

坑在这里：**核还有富余时，nice 根本看不出差别**。4 颗核上只跑 2 个任务，一个 nice 19 一个 nice 0，墙钟 3936 ms 对 4425 ms，全是噪声。必须先制造竞争，nice 才有意义。

运行中的进程可以 `renice 19 -p <pid>` 改，改完立刻生效（有对手时改之前 2 秒烧 101 tick，改之后只烧 3 tick，同期对手 197 tick）。但 `ps` 的两列是反着的：

```text
nice -n 0  →  NI 0   PRI 19
nice -n 19 →  NI 19  PRI 0
```

`PRI` 数字越小优先级越低，别照着"数字大=优先"的直觉读。

## 第四步：ionice 管的是磁盘那一段

`nice` 只管 CPU。文件读写的排队是另一把开关：

```text
$ ionice -p $$
none: prio 0
$ ionice -c 3 -p $$     # idle：磁盘空闲了才动它
$ ionice -p $$
idle
$ ionice -c 2 -n 7 -p $$   # best-effort 最低档
$ ionice -p $$
best-effort: prio 7
```

三个类别：`none`（继承）、`best-effort`（0–7，越大越靠后）、`idle`（只在别人都闲着时才拿磁盘）。要整条命令都带上设定，就用 `ionice -c 3 <命令>` 包起来，子进程会继承。

## 第五步：两个差点让我写错结论的坑

第一个是 `nice` 提权失败时的表现：

```text
$ nice -n -5 python3 -c 'print("照跑")'
nice: cannot set niceness: Permission denied
照跑
$ echo $?
0
```

**它报了错，命令照样执行，退出码还是 0**。只有 stderr 上那一行提示，脚本里用 `if nice -n -5 ...` 判断是判断不出来的。对比 `renice -5 -p <pid>` 就会老实返回退出码 1。同一件事，两个工具两种脾气。

第二个是上面提过的 `nproc` 陷阱：我一开始按 4 核规划并行度，跑出来全不对劲，直到看见 `cpu.max`。在容器里，`nproc` 是个会骗人的数字。

我最喜欢的是那个 70:1 ——内核并没有"优先"这个开关，它只是把 nice 值换算成一根权重尺，然后让这根尺去分时间片。插队这件事，说到底是在分一块固定大小的饼。
