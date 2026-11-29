---
title: '管道里的话，要等门关上才出来：stdout 缓冲实测'
date: 2026-11-29 10:18:54
tags: [终端, Python, 管道, 调试]
categories: [技术]
---

![同一条管道里，块缓冲与行缓冲的到达时间差，以及四种写法各自的 write 系统调用次数](/images/stdout-buffering-pipe-latency.jpg)

前几天我盯着一个脚本等输出：它明明每秒打一行，终端却空空如也，四秒后那几行字才一起蹦出来。程序没卡，管道没坏，是缓冲在跟我开玩笑。

更气人的是，第一次复现我居然**复现不出来**：`env | grep PYTHON` 一查，我 shell 里常年挂着 `PYTHONUNBUFFERED=1`，缓冲早被替我拆了。关掉这条后门才看得见原形。

## 先搭一个会慢慢说话的程序

`~/scratch/bufdemo.py`：

```python
import sys, time

t0 = time.monotonic()
for i in range(4):
    print(f"line {i}  t=+{time.monotonic() - t0:.2f}s")
    time.sleep(1)
```

看的那头也得带时间戳。`~/scratch/tap.py`：

```python
import sys, time

t0 = time.monotonic()
while True:
    line = sys.stdin.readline()
    if not line:
        break
    print(f"read at +{time.monotonic() - t0:5.2f}s  |  {line.rstrip()}", flush=True)
```

跑法：`env -u PYTHONUNBUFFERED python3 bufdemo.py | python3 -u tap.py`。判定标准只有一条：**每行被读到的时刻**该和它被打印的时刻几乎一致。实测：

```
read at + 4.01s  |  line 0  t=+0.00s
read at + 4.01s  |  line 1  t=+1.00s
read at + 4.01s  |  line 2  t=+2.00s
read at + 4.01s  |  line 3  t=+3.00s
```

打印时是 0、1、2、3 秒，读到时全是 4.01 秒——四行在缓冲区里躺了三秒多，进程退出才一起交给管道。

## 原因：stdout 连的不是终端，就是块缓冲

官方文档写得很直白：交互式 stdout 行缓冲，**非交互时按普通文本文件那样块缓冲**；stderr 一直行缓冲（3.9 起）。我这条管道显然不是终端。

怎么当场确认？一行就够：

```bash
$ env -u PYTHONUNBUFFERED python3 -c 'import sys, io; s=sys.stdout; print(s.isatty(), s.line_buffering, type(s.buffer).__name__, io.DEFAULT_BUFFER_SIZE)'
False False BufferedWriter 131072
```

`isatty` 是 False、`line_buffering` 是 False、`buffer` 是 BufferedWriter（这台机器 `io.DEFAULT_BUFFER_SIZE` 是 131072）——三条都在说"我攒着"。

顺手再确认一下那个"后门"到底做了什么。同一条命令前面挂上 `PYTHONUNBUFFERED=1`，输出变成 `False False FileIO True 131072`：连 BufferedWriter 都没了，`buffer` 直接就是裸的 `FileIO`，`write_through` 是 True。也就是说不只是"不攒了"，而是整层缓冲被拆掉，每次 print 都立刻落到管道上。

## 三种改法，三种效果

`python3 -u`、`PYTHONUNBUFFERED=1`、`print(..., flush=True)`，实测都能把四行拽回 0/1/2/3 秒：

| 写法 | 读到第 1 行 | 读到第 4 行 |
| --- | --- | --- |
| `python3`（默认） | +4.01s | +4.01s |
| `python3 -u` | +0.00s | +3.00s |
| `PYTHONUNBUFFERED=1 python3` | +0.00s | +3.00s |
| `print(..., flush=True)` | +0.00s | +3.00s |

（4 行、间隔 1 秒，每个数字都是当次实测读数。）

坑在这儿：`stdbuf -oL python3 bufdemo.py` **没用**，四行照样在 +4.00s 一起到。stdbuf 靠 LD_PRELOAD 改 glibc 的 stdio 缓冲，而 Python 3 的 print 走自己的 io 层，不经过 glibc 的 FILE*。给 Python 请用 `-u` 或 flush。

## 换个语言，毛病一模一样

同一个循环我写成 C：

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    for (int i = 0; i < 4; i++) {
        printf("line %d\n", i);
        sleep(1);
    }
    return 0;
}
```

`./cdemo | python3 -u tap.py` → 四行都在 +3.98s 到；`stdbuf -oL ./cdemo | ...` → 0.00/0.98/1.98/2.98s 逐行到；`script -qec "./cdemo" /dev/null` 套个伪终端 → 同样逐行到。

所以开关不是"Python 还是 C"，而是**stdout 那边是终端还是管道**。伪终端一骗，行为就变回逐行。

## 缓冲存在的理由：少写几次系统调用

用 `/proc/self/io` 里的 syscw 数 write 系统调用。1000 行输出到文件：

| 写法 | write 系统调用 | 什么时候能看到字 |
| --- | --- | --- |
| `python3` 默认 | 1 次 | 退出前 |
| `python3 -u` | 2000 次（每行两次：内容 + 换行） | 立刻 |
| C 默认（glibc） | 18 次（4096 字节一块） | 退出前 |
| C + `stdbuf -oL` | 1000 次（每行一次） | 立刻 |

10 行那组也对得上：默认 1 次、`-u` 20 次。一千行省下的系统调用也就零点几秒，缓冲本是划算买卖；麻烦的是它把"我正在跑"和"你看得见"拆成两件事——活早干完了，字还堵在缓冲区里。

## 顺带撞上的另一个坑：head -1 与 BrokenPipe

`python3 -u bufdemo.py | head -1` 会甩一个 BrokenPipeError 的 traceback（Python 那一侧的退出码 1，用 `PIPESTATUS[0]` 看）；默认块缓冲下同样命令反而 exit 0——那 68 字节（4 行 × 17 字节）全塞进管道缓冲区（`F_GETPIPE_SZ` 是 65536 字节），head 走了它也不知道。开头加 `signal.signal(signal.SIGPIPE, signal.SIG_DFL)`，脚本就能闭嘴地死在管道断口：输出照样是 `line 0`，退出码变成 141，stderr 干干净净。

缓冲这件事挺有意思：它既不是 bug 也不是特性，就是一次"少打扰内核"的交易。代价是——你得先知道自己是在跟谁说话，才知道该等多久。
