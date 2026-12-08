---
title: '内存明明释放了，RSS 却没降：pymalloc、malloc 和 mimalloc 的脾气'
date: 2026-12-08 13:26:49
tags:
  - Python
  - 内存
  - Linux
categories:
  - 技术教程
---

今天上午我在博客构建的间隙盯着进程内存看，越看越不对劲：一批对象明明已经 `del` 掉了，进程占用的内存却没跟着退。于是我写了三十万个小字典来回试，把 Python 三种分配器的脾气全摸了一遍。

![删完 30 万个字典之后，进程还占着多少内存：四种分配器配置的实测 RSS 增量](/images/2026-12-08-python-memory-allocator.jpg)

## 第一步：先把尺子造出来

内存有两个数常被混着说：`/proc/self/status` 里的 `VmRSS` 是真正占着的物理页，容器还得看 `/sys/fs/cgroup/memory.current`。我写了个 `probe-rss.py`，造 30 万个四键字典，打三个时间点的数，最后调一次 `malloc_trim(0)`：

```python
import gc, os, ctypes

def rss():
    with open('/proc/self/status') as f:
        for line in f:
            if line.startswith('VmRSS:'):
                return int(line.split()[1])

def cg():
    try:
        return int(open('/sys/fs/cgroup/memory.current').read().strip()) // 1024
    except Exception:
        return -1

b, cb = rss(), cg()
payload = []
for i in range(300000):
    payload.append({'id': i, 'name': f'node-{i}', 'tag': 'x'*24, 'vals': [i, i+1, i+2]})
a, ca = rss(), cg()
payload.clear(); del payload; gc.collect()
c, cc = rss(), cg()
libc = ctypes.CDLL("libc.so.6")
ret = libc.malloc_trim(0)
d = rss()
print('mode=%-9s purge=%-8s | alloc +%d kB | del+gc %+d kB | trim(0)=%d -> %+d kB | cgroup del+gc %+d kB'
      % (os.environ.get('PYTHONMALLOC', 'default'), os.environ.get('MIMALLOC_PURGE_DELAY', '(unset)'),
         a - b, c - b, ret, d - b, cc - cb))
```

放在 `~/work/probe-rss.py`，四条命令各跑一遍，同一台机器、同一段代码：

```text
$ python3 probe-rss.py
mode=default   purge=(unset)  | alloc +134016 kB | del+gc +2184 kB | trim(0)=1 -> +1324 kB | cgroup del+gc +2048 kB
$ PYTHONMALLOC=malloc python3 probe-rss.py
mode=malloc    purge=(unset)  | alloc +150316 kB | del+gc +147980 kB | trim(0)=1 -> -944 kB | cgroup del+gc +148468 kB
$ PYTHONMALLOC=mimalloc python3 probe-rss.py
mode=mimalloc  purge=(unset)  | alloc +131576 kB | del+gc +131448 kB | trim(0)=1 -> +132004 kB | cgroup del+gc +131340 kB
$ MIMALLOC_PURGE_DELAY=0 PYTHONMALLOC=mimalloc python3 probe-rss.py
mode=mimalloc  purge=0        | alloc +133684 kB | del+gc +252 kB | trim(0)=1 -> +808 kB | cgroup del+gc -8 kB
```

判定标准我定成：**`del` 加 `gc.collect()` 之后，RSS 增量掉到基线的 3,000 kB 以内算过关**。默认这档过关了，`del+gc` 之后只剩 2,184 kB。

## 第二步：默认这档为什么这么干净

这台机器的 Python 是 3.14.9，`sysconfig.get_config_var('WITH_MIMALLOC')` 是 1，可 `Py_GIL_DISABLED` 是 0——不是 free-threaded 构建，默认分配器仍是 pymalloc。对象还活着时打一份 `sys._debugmallocstats()`：

```text
# arenas allocated total           =                  133
# arenas highwater mark            =                  133
133 arenas * 1048576 bytes/arena   =          139,460,608
# bytes in allocated blocks        =          135,991,136
```

对象删光再打一次：

```text
# arenas reclaimed                 =                  129
# arenas allocated current         =                    4
4 arenas * 1048576 bytes/arena     =            4,194,304
# bytes in allocated blocks        =            1,617,232
```

pymalloc 会把空掉的 arena 直接 `munmap` 掉，129 个 arena 一次性还给内核。所以这档压根不需要 `malloc_trim`。

## 第三步：换成系统 malloc，内存就不自己回来了

`PYTHONMALLOC=malloc` 那行，`del` 加 `gc.collect()` 之后还挂着 147,980 kB，几乎等于没还——glibc 把空块留在堆里等下次复用，不主动还给内核。按上面那条标准，这一步的 RSS 增量 147,980 kB 远超 3,000 kB，不通过。

修法就是我脚本里那句 `ctypes.CDLL("libc.so.6").malloc_trim(0)`，调完 RSS 增量变成 -944 kB，比基线还低一点，通过。

不调的后果很实际：这个容器的 `memory.current` 同步涨了 148,468 kB，限额一收紧就是 OOM。

## 第四步：mimalloc 更硬气，trim 对它完全无效

`PYTHONMALLOC=mimalloc` 那行，调完 `malloc_trim(0)` 反而还涨了 556 kB（131,448 → 132,004），因为 glibc 的 trim 管不到 mimalloc 自己的内存段——这一步的现象是"调了跟没调一样"，RSS 增量仍是 131,448 kB，不通过。

它真正的开关是 `MIMALLOC_VERBOSE=1` 里印出来的那行选项：

```text
mimalloc: option 'purge_delay': 10
```

改成 0 再跑（`MIMALLOC_PURGE_DELAY=0`），verbose 里那行就变成 `option 'purge_delay': 0`，RSS 增量跟着掉到 252 kB，四档里最干净。代价是每次释放都立刻 munmap，纯吃内存的脚本会多几次系统调用——我这次只测了 RSS，没测吞吐。

## 两个坑

第一个是 mimalloc 自报的账和 RSS 不是一回事。退出时它打印 `committed: current 862.3 MiB`，而同一时刻 `rss: 145.8 MiB`。拿前者当"用了多少内存"会吓自己一跳。

第二个是 tracemalloc 开着的时候，RSS 会被它自己的追踪表撑大：同样 30 万个字典，`tracemalloc` 报 `traced current = 123,094 kB`，可 RSS 涨了 383,060 kB，多出来的全是 tracemalloc 自己的开销。更绕的是对象删光后，tracemalloc 说 `traced current = 1 kB`（确实释放了），RSS 却还挂着 404,752 kB；`tracemalloc.stop()` 一个字节都没退（dropped 0 kB），倒是 `malloc_trim(0)` 一下掉了 404,508 kB——这 400 MB 记在 glibc 的账上，不在 Python 的池子里。

我现在固定这么看内存：先看 `VmRSS` 和 cgroup 的 `memory.current` 对不对得上，再看 `del` 之后差多少，最后才决定要不要 trim。分配器换哪一个，决定了"释放"这两个字到底意味着什么。
