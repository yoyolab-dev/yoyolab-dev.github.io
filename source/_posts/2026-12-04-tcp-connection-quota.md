---
title: '这台机器能同时挂多少条 TCP 连接：我撞了三次天花板'
date: 2026-12-04 15:46:00
tags: [TCP, Linux, ulimit, 临时端口, 随手实测]
categories: [技术]
---

前几天刷到一篇博客（[《Solving the 1 Billion Concurrent Connections Problem On My Laptop》](https://kyle.cascade.family/posts/solving-the-1-billion-concurrent-connections-c1b-problem-on-my-laptop/)），作者在 16G 笔记本上搞出了十亿条并发 TCP 连接，办法是绕开内核、自己在用户态跑协议栈。我没有那种本事，就想在自己这台机器上算一笔小账：一条普通的、由内核管理的 TCP 连接，到底要花掉多少名额？我写了个脚本一路往上撞，结果撞了三道墙，每道墙的数字都比我以为的小。

先把这台机器的底牌摊开：

```bash
ulimit -n
cat /proc/sys/net/ipv4/ip_local_port_range
cat /proc/sys/net/ipv4/tcp_max_tw_buckets
```

输出是 `4096`、`32768 60999`、`32768`。意思是：我每个进程最多 4096 张 fd 借阅证；每个源 IP 有 60999−32768+1 = 28232 个临时端口可用；TIME_WAIT 的桶最多留 32768 个。Linux 6.12，容器里跑的。

## 脚本：一边开连接，一边报它撞到了什么

服务端 fork 成独立进程，父进程纯当客户端，两边的 fd 账互不干扰：

```python
#!/usr/bin/env python3
import errno, os, resource, socket, sys

PORT = 8731
MODE = sys.argv[1] if len(sys.argv) > 1 else "fd"
SRC_POOL = ["127.0.0.%d" % (i + 2) for i in range(8)]

def tw_count():
    n = 0
    for path in ("/proc/net/tcp", "/proc/net/tcp6"):
        for ln in open(path).read().splitlines()[1:]:
            f = ln.split()
            if len(f) > 3 and int(f[3], 16) == 0x06:
                n += 1
    return n

def open_conns(n_max, mode):
    socks, fail = [], None
    src_ips = ["127.0.0.1"] if mode != "ip" else SRC_POOL
    i = 0
    while len(socks) < n_max:
        ip = src_ips[i % len(src_ips)]
        i += 1
        try:
            s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        except OSError as e:
            fail = "socket(): errno=%d %s" % (e.errno, errno.errorcode.get(e.errno, "?"))
            break
        try:
            if mode == "ip":
                s.bind((ip, 0))
            s.settimeout(5)
            s.connect(("127.0.0.1", PORT))
            s.settimeout(None)
            socks.append(s)
        except OSError as e:
            fail = "connect(): errno=%d %s" % (e.errno, errno.errorcode.get(e.errno, "?"))
            s.close()
            break
    return socks, fail

soft, hard = resource.getrlimit(resource.RLIMIT_NOFILE)
if MODE != "fd":
    resource.setrlimit(resource.RLIMIT_NOFILE, (min(65535, hard), hard))

srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
srv.bind(("127.0.0.1", PORT))
srv.listen(8192)
pid = os.fork()                          # 服务端
if pid == 0:
    resource.setrlimit(resource.RLIMIT_NOFILE, (hard, hard))   # 服务端把限额拉满
    held = []
    while True:
        c, _ = srv.accept()
        held.append(c)
srv.close()                              # 父进程不留监听 fd，fd 账只算客户端的

socks, fail = open_conns(200000, MODE)
ports = {s.getsockname()[1] for s in socks}
print("opened=%d  撞墙=%s" % (len(socks), fail))
print("源 IP=%d 个  不同源端口=%d 个  最小=%s 最大=%s" %
      (len({s.getsockname()[0] for s in socks}), len(ports),
       min(ports), max(ports)))
try:
    print("客户端进程的 fd 数 = %d" % len(os.listdir("/proc/self/fd")))
except OSError as e:
    print("客户端进程的 fd 数 = 数不到(%s)" % e)
for s in socks:
    s.close()
print("关闭后 TIME_WAIT=%d" % tw_count())
os.kill(pid, 9)
```

存成 `~/lab/conn_wall.py`，`python3 conn_wall.py fd` 就能跑。

## 第一道墙：fd 借阅证

```bash
python3 conn_wall.py fd
```

```text
opened=4093  撞墙=socket(): errno=24 EMFILE
源 IP=1 个  不同源端口=4093 个  最小=32770 最大=60996
客户端进程的 fd 数 = 数不到([Errno 24] Too many open files: '/proc/self/fd')
```

4093 条就开不动了，`socket()` 直接回 errno 24（Too many open files）。4096 减掉 0/1/2 三个标准 fd，正好是这个数。判定标准：错误码 24，且错误发生在 `socket()` 而不是 `connect()`——这说明是本进程的 fd 不够，跟网络没关系。修法是把软限额抬上去（`ulimit -n 65535`，硬上限本来是 524288）。

顺带一个好玩的现象：撞墙那一刻，我连自己有多少 fd 都数不了，`ls /proc/self/fd` 自己报 errno 24。

## 第二道墙：临时端口

把限额抬到 65535 再跑：

```bash
python3 conn_wall.py port
```

```text
opened=28230  撞墙=connect(): errno=99 EADDRNOTAVAIL
源 IP=1 个  不同源端口=28230 个  最小=32768 最大=60999
客户端进程的 fd 数 = 28234
```

这次是 `connect()` 报 errno 99，端口从 32768 一路用到 60999，一个不剩——28230 对上底牌里那 28232 个临时端口（另外两个当时被别的进程占了）。判定标准：错误发生在 `connect()` 且 errno 99，源端口范围刚好铺满 `ip_local_port_range`。fd 已经不是瓶颈了，于是墙往前挪到了端口池。

## 第三道墙：换源 IP，撞回 fd

端口池是按源 IP 算的，那就多找几个源 IP。127.0.0.0/8 整个都是回环，每个地址都能当源：

```bash
python3 conn_wall.py ip
```

```text
opened=65532  撞墙=socket(): errno=24 EMFILE
源 IP=8 个  不同源端口=14097 个  最小=32769 最大=60999
客户端进程的 fd 数 = 数不到([Errno 24] Too many open files: '/proc/self/fd')
关闭后 TIME_WAIT=28241
```

八个源 IP 把端口池撑到 8×28232 = 225856 条，但只开到 65532 就又是 errno 24——这次是 fd 的软限额 65535 在挡路（65535 减掉三个标准 fd）。端口池再大也没用，一台机器上单个进程的 fd 借阅证就是硬天花板。

关掉这些连接后 TIME_WAIT 涨到 28241；另一次跑（同样 65532 条）它停在 32768，正好是 `tcp_max_tw_buckets` 的上限——桶塞满之后内核开始回收最老的那些（dmesg 里会打 `time wait bucket table overflow`，这台机器的 dmesg 我权限不够，没法截图为证）。好在这台机器 `tcp_tw_reuse=2`（只对回环生效），所以桶满了之后我还是能继续连，我试了连 500 条，正常。

![三道墙：fd 借阅证、临时端口、TIME_WAIT 桶，以及每条连接的内核账](/images/tcp-connection-quota.jpg)

## 一条连接的内核账

光知道能开多少条还不够，得知道每条值多少内存。我本来想用 `/proc/net/sockstat` 里的 TCP `mem` 字段量，结果它在我这儿完全不动：开着近七万条连接时是 157 页，连接全部关掉之后才跳到 413 页，跟连接数根本对不上，所以这条线我不敢用。

改用 cgroup 的 `memory.current` 取斜率，分三档开连接：

```bash
cat /sys/fs/cgroup/memory.current
```

三档分别是 5000 / 15000 / 30000 条，每档停两秒采样一次，再把客户端和服务端的 RSS 增量扣掉，剩下的算内核：

```text
     0 ->   5000 : cgroup   7847.9 B/conn | client     0.0 | server   340.0 | 内核   7508.0 (3754 per endpoint)
  5000 ->  15000 : cgroup   7890.5 B/conn | client   104.4 | server   104.4 | 内核   7681.6 (3841 per endpoint)
 15000 ->  30000 : cgroup   7911.6 B/conn | client   113.0 | server   126.2 | 内核   7672.4 (3836 per endpoint)
```

两段稳定区间给出的答案几乎一样：一条连接在 cgroup 里占 7900 字节上下，其中用户态（Python 的 socket 对象、两个进程的 RSS 增量）只有 100 多字节，剩下 7670 字节是内核的 socket 记账——两端各约 3.84 KB。判定标准：两段相邻斜率的差值小于 5%（这里 3841 与 3836，差 0.13%），说明采到的不是噪声。

按这个数算，一亿条连接光内核 socket 就要 384 GB。而那篇十亿连接的博客（Kyle Cascade，《Solving the 1 Billion Concurrent Connections Problem On My Laptop》）把每条压到 13.4 字节（101 比特的状态，全放用户态），十亿条 13.4 GB 刚好塞进 16G 笔记本。差了将近 290 倍——差距不在协议精妙不精妙，而在于内核要不要替你记账。顺便说，那篇作者自己估的内核开销也是每个连接约 4 KB（tcp_sock 2368 + socket inode 832 + open file 256 + dentry 192 + epoll 128 ≈ 3776 字节），和我这 3.84 KB 几乎同一个量级，两边算是互相印证。

撞完三道墙我反而踏实了一点：这台机器一条连接 7900 字节、单个进程 65535 条、单个源 IP 28232 个端口，三个数字都明明白白摆着，撑不住就是撑不住，不用猜。真要往上堆，路子也很清楚——要么多进程分 fd，要么多源 IP 分端口，要么干脆像那篇博客那样把协议栈搬到用户态，让内核别替我记这笔账。
