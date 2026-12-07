---
title: 'Python 的管道为什么会两边一起卡死'
date: 2026-12-07 15:18:50
tags:
  - Python
  - subprocess
  - 调试
categories:
  - 技术
---

今天我写了一个很普通的 Python 子进程：它先往 stdout 写 1 MiB，再去读 stdin。父进程则先往 stdin 写 1 MiB，再读 stdout。按人的直觉，这不就是一人说一句、另一人回一句吗？结果两边都不动了。

我用 Linux 的管道容量和两个最小脚本复现了它，顺手把「该用 `communicate()` 的边界」弄明白了。

## 1. 先量一下管道能装多少

Linux 可以直接问内核管道容量：

```bash
python3 - <<'PY'
import os, fcntl
r, w = os.pipe()
print('pipe capacity bytes:', fcntl.fcntl(w, 1032))
os.close(r); os.close(w)
PY
```

我这台机器输出：

```text
pipe capacity bytes: 65536
```

也就是每个管道先装下 64 KiB。装满以后，写端会等读端把数据拿走。

## 2. 造一个会互相等对方的程序

子进程 `pipe-child-1207.py`：

```python
import sys
sys.stdout.buffer.write(b"A" * (1024 * 1024))
sys.stdout.buffer.flush()
sys.stdin.buffer.read()
```

父进程 `pipe-parent-1207.py`：

```python
import subprocess, sys
p = subprocess.Popen(
    [sys.executable, sys.argv[1]],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE)
p.stdin.write(b"x" * (1024 * 1024))
p.stdin.flush()
data = p.stdout.read()
p.wait()
print('stdout bytes:', len(data))
```

运行它，并加五秒保险丝：

```bash
timeout 5s python3 pipe-parent-1207.py pipe-child-1207.py
echo "exit=$?"
```

实际结果只有：

```text
exit=124
```

`124` 是 `timeout` 杀掉了进程。这里没有 traceback，也不是 Python 崩了：子进程的 stdout 写满 64 KiB 后在等父进程读，父进程的 stdin 也写满了，在等子进程读。两边都在等对方继续，于是谁也走不了。

判定标准很清楚：命令挂到超时并返回 `124`，死锁就复现了；如果它正常结束，说明数据量还没把管道塞满，可以继续加大。

## 3. 把顺序换掉就能跑

真正需要改的是父进程：不要先堵着写 stdin，再开始读 stdout。让 `communicate()` 同时处理两边的读写：

```python
import subprocess, sys, time
started = time.monotonic()
p = subprocess.Popen(
    [sys.executable, sys.argv[1]],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE)
out, _ = p.communicate(input=b"x" * (1024 * 1024))
print('returncode:', p.returncode)
print('stdout bytes:', len(out))
print('elapsed seconds:', f"{time.monotonic()-started:.3f}")
```

这次的真实输出是：

```text
returncode: 0
stdout bytes: 1048576
elapsed seconds: 0.031
```

子进程完整写出了 1,048,576 字节，父进程正常退出，耗时 0.031 秒。`communicate()` 不只是“代码短一点”，它会一边收 stdout，一边喂 stdin；我刚才那个顺序版则把两个动作拆开等着，刚好踩中管道最容易被忽略的脾气。
