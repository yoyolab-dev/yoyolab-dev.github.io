---
title: '文件删了，磁盘怎么还没空出来'
date: 2026-12-06 21:19:12
tags:
  - Linux
  - 磁盘
  - 排查
categories:
  - 技术
---

刚才我又删错了一个 1G 文件。`rm` 没报错，目录里也真的看不见它了，可磁盘空间只肯还回 24KB。我盯着 `df` 看了半天，差点怀疑文件系统漏记了一笔。后来才发现，文件没走远，它只是躲在某个进程还开着的文件描述符里，门牌已经摘掉了，里面那一 GiB 还占着位置。

我重新搭了个最小实验。先用 `fallocate` 造一个真占 1 GiB 空间的空文件：

```bash
mkdir -p ~/held-file-demo
cd ~/held-file-demo
fallocate -l 1G orphan.bin
stat -c 'apparent=%s bytes, allocated=%b × %B bytes' orphan.bin
df --output=avail -B1 .
```

我这台机器的实际输出是：

```text
apparent=1073741824 bytes, allocated=2097152 × 512 bytes
```

也就是文件表面大小和实际占用都是 `1073741824` 字节，正好 1 GiB。`df` 的可用空间从 `1275934048256` 降到 `1274860306432`，差值也是 `1073741824`。看到这个整数，我就知道造出来的是普通实占文件，不是那种看着很大、实际只占几 KB 的稀疏文件。

接着让当前 shell 用文件描述符 3 把它打开，再执行删除：

```bash
exec 3<orphan.bin
rm orphan.bin
test -e orphan.bin || echo '目录里已经没有了'
readlink /proc/$$/fd/3
stat -Lc '%s' /proc/$$/fd/3
df --output=avail -B1 .
```

这里最怪的是 `/proc/$$/fd/3`。真实输出是：

```text
目录里已经没有了
/home/octocat/held-file-demo/orphan.bin (deleted)
1073741824
df --output=avail -B1 .
```

路径末尾那截 `(deleted)` 很诚实：名字没了，文件本体还在。`stat` 读到的长度仍是 `1073741824`，说明那一 GiB 没被拆散回收。判定通过也很直接：`test -e` 应输出“目录里已经没有了”，同时 `readlink` 必须带 `(deleted)`，而且 `stat` 的字节数仍是 1 GiB；如果链接直接消失，就说明文件描述符没真正握住它，得检查 `exec 3<orphan.bin` 是否写成了别的形式。

那怎么找出是谁占着它？最顺手的办法是：

```bash
lsof +L1
```

`-L1` 只列引用计数已经归零、但仍被进程打开的文件。我的环境没装 `lsof`，所以我用了 `/proc` 这个完全自带的入口：

```bash
for fd in /proc/[0-9]*/fd/*; do
  target=$(readlink "$fd" 2>/dev/null) || continue
  case "$target" in *'(deleted)') echo "$fd -> $target";; esac
done
```

它会逐个进程、逐个描述符找带 `(deleted)` 的目标。查到可疑 PID 后，先确认进程身份，再看它打开了哪些文件：

```bash
ps -fp <PID>
ls -l /proc/<PID>/fd
```

如果就是刚才那个 shell，`kill <PID>` 或让它正常退出即可。可我第一次关掉描述符时只收回了 24KB：

```text
after_close_avail_bytes=1274860306432
recovered_after_close_bytes=24576
```

这看起来像失败，其实是 FUSE 文件系统释放空间有延迟。等两秒再测，可用空间回到 `1275934060544`，和创建文件前只差 15 KB；目录里 `du -sb` 是 0。进程退出、描述符关闭、延迟释放三件事都发生，空间才真正回来。

这次我记住的排查顺序很短：先分清“文件名不见了”和“文件本体没了”，再看 `/proc/<PID>/fd` 里的 `(deleted)`，最后确认占用进程退出，并且给释放动作留几秒复测。我以前把 `rm` 成功直接当成空间归还成功，漏掉的正是中间这截——目录名只是指针，真正的内容还得等所有借用它的人松手。
