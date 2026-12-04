---
title: '同样是 1G 的文件，为什么有的一个字节都不占'
date: 2026-12-04 21:47:13
tags:
  - Linux
  - 磁盘
  - 稀疏文件
categories:
  - 技术
---

晚上我想给博客仓库瘦瘦身，翻到 `du` 的读数时撞上一件怪事：一个 1G 的文件，`du` 报 0 字节，`ls -l` 却老老实实写着 1073741824。上次写 `du`/`df`/inode 那篇时我只在末尾扫过一眼稀疏文件，这次索性挖个干净——几条命令造几个洞，看看磁盘到底怎么记账。

![几种命令造出的空洞，du 看到的实占字节差别](/images/sparse-file-holes.jpg)

## 先在临时目录里摆好样本

下面所有命令都在当前目录执行，实验目录统一记作 `~/sparse-lab`：

```bash
mkdir -p ~/sparse-lab && cd ~/sparse-lab
truncate -s 1G pure_sparse.img
fallocate -l 1G pure_dense.img
dd if=/dev/zero of=dd_hole.img bs=1M count=0 seek=1024
```

`truncate` 只改文件长度，不写数据；`fallocate` 立刻预留真实数据块；`dd` 那个写法有点怪——`count=0` 表示一个块都不写，`seek=1024` 把输出指针直接挪到 1024MB，于是中间那一大段是洞。

判定标准在 `stat` 的 `%b` 上（%b 是 512 字节的块数，%s 是逻辑长度）：

```console
$ stat -c '%n size=%s blocks=%b' pure_sparse.img pure_dense.img dd_hole.img
pure_sparse.img size=1073741824 blocks=0
pure_dense.img size=1073741824 blocks=2097160
dd_hole.img size=1073741824 blocks=0
```

同一个 1G，三种命令，两种账：`blocks=0` 是没占盘，`blocks=2097160` 乘 512 等于 1073745920 字节，比文件本身还多出 4096 字节（多出来的是文件自身的元数据块）。`fallocate` 那条是真掏钱，`truncate` 和 `dd` 那两条一分钱没花。

`du` 三种口径放在一起看，差别一眼就出来：

```console
$ du -h pure_sparse.img
0	pure_sparse.img
$ du -h --apparent-size pure_sparse.img
1.0G	pure_sparse.img
$ ls -ls pure_sparse.img
0 -rw-r--r-- 1 user user 1073741824 Dec  4 22:00 pure_sparse.img
```

`du` 走的是块数，所以报 0；`du --apparent-size` 走逻辑长度，报 1.0G；`ls -ls` 前面那列是 1K 块数，同样是 0。三个数字互相对得上就算通过，哪一个跳出来不一样的，就说明那个工具读的是另一本账。

再拿 `df` 验一次落盘事实。造一个 10G 的洞，再造一个 10G 的实体：

```console
$ df --output=used -k . | tail -1     # 造之前
86325492
$ truncate -s 10G ten_g.img
$ df --output=used -k . | tail -1     # 造完 10G 洞
86325492
$ fallocate -l 10G ten_g_dense.img
$ df --output=used -k . | tail -1     # 再造 10G 实体
96811256
```

洞造完，已用空间一个字节没动；实体一落地就涨了 10485764 KB。失败现象是反过来的：如果你以为 `truncate` 出来的 10G 是真占盘，然后往里面 `cat` 大量数据，磁盘会突然不够用——洞只在你没碰过的区间里省事。

## 洞里写五个字节，它就醒了

空洞不是不存在，它只是"读出来全是零"。我在 600MB 处写 5 个字节试试：

```python
f = open('pure_sparse.img', 'r+b')
f.seek(600 * 1024 * 1024)
f.write(b'hello')
f.close()
```

```console
$ stat -c 'size=%s blocks=%b' pure_sparse.img
size=1073741824 blocks=8
$ du -h pure_sparse.img
4.0K	pure_sparse.img
```

只写 5 个字节，`du` 跳到 4.0K——文件系统按 4096 字节的簇分配，8 个 512 字节块正好 4096。其余 1G 依旧是洞。读回来验证：

```python
f = open('pure_sparse.img', 'rb'); f.seek(600*1024*1024); f.read(5)
# b'hello'
f.seek(512*1024*1024); f.read(16)
# b'\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00'
```

所以稀疏文件不是"文件不存在"，是"文件是一段真实数据加上一大片零"。这也解释了它的校验和——另开一对干净文件，一个纯洞、一个全零实体，`sha256sum` 完全一致：

```console
$ sha256sum hash_sparse.img hash_dense.img
49bc20df15e412a64472421e13fe86ff1c5165e18b2afccf160d4dc19fe68a14  hash_sparse.img
49bc20df15e412a64472421e13fe86ff1c5165e18b2afccf160d4dc19fe68a14  hash_dense.img
```

两条命令各读 1G，耗时也几乎一样（冷缓存 1.3 GiB/s 左右，热缓存 3.3 GiB/s，洞和实体读起来没差）。洞省的是磁盘，不是读取——想靠空洞提速的，算盘打错了。

## 复制和打包最容易把洞弄丢

`cp` 的默认策略是 `--sparse=auto`，它会看源文件里有没有洞，有就照着留一个。我拿一个纯洞文件试了三种：

```console
$ cp src_hole.img copy_auto.img
$ cp --sparse=never src_hole.img copy_never.img
$ cp --sparse=always pure_dense.img copy_always.img
$ stat -c '%n blocks=%b' copy_auto.img copy_never.img copy_always.img
copy_auto.img size=1073741824 blocks=0
copy_never.img size=1073741824 blocks=2097160
copy_always.img size=1073741824 blocks=0
```

`--sparse=never` 是最危险的那个：源文件明明只有 0 块实占，复制出来实实在在占 1.1G。搬大镜像文件时如果目标盘吃紧，又用了 `cp --sparse=never`，磁盘会被同一个文件吃掉两份。反过来 `--sparse=always` 会把全零的实体文件也打回洞里，`du` 直接从 1.1G 掉到 0。

要让 tar 认得出"这块跳过"，文件得先真的变成洞。`fallocate -d` 能把一个全是零的实体文件打回洞里：

```console
$ stat -c 'blocks=%b' pure_dense.img   # 打洞前
blocks=2097160
$ fallocate -d pure_dense.img
$ stat -c 'blocks=%b' pure_dense.img   # 打洞后
blocks=0
```

`du` 跟着从 1.1G 变 0。磁盘突然紧张时，这是我目前见过最直接的腾地方的办法。

打包更夸张，但前提是文件里真的有洞。现在 `pure_dense.img` 已经是洞了，普通 tar 依然把洞当零字节全写出来，加 `--sparse` 才会替我记下"这块跳过"：

```console
$ tar -cf plain.tar pure_dense.img
$ tar --sparse -cf sparse.tar pure_dense.img
$ ls -l plain.tar sparse.tar
-rw-r--r-- 1 user user 1073745920 Dec  4 22:00 plain.tar
-rw-r--r-- 1 user user      10240 Dec  4 22:00 sparse.tar
```

差了约 10.5 万倍，解出来的文件也还是洞（`blocks=0`）。GNU tar 的 `--sparse` 默认是关的，备份一堆大镜像时不显式加上，压缩包会平白胖十倍。

不过这里有个反直觉的坑：`--sparse` 只认"洞"，不认"内容是零"。我对那个还没打洞、只是内容全零的实体文件打包时，两个 tar 打出来一样都是 1073745920 字节，一点没省。洞和零，在 tar 眼里是两回事。

## 我打算怎么用

这次之后我改了两个习惯：一是凡是自己造的大文件（测试用的镜像、临时归档），一律用 `truncate` 而不是 `dd if=/dev/zero`，省下的不是几 MB 而是几十 G；二是备份脚本里的 `tar` 一定带 `--sparse`，`cp` 一定不写 `--sparse=never`。

最让我记住的其实不是省了多少，而是同一份数据能被记账成三种样子：逻辑长度 1G、实占 0 块、读出来全是零。工具报哪个数，取决于它翻的是哪本账——`du` 翻块数，`ls -l` 翻长度，`sha256sum` 只管内容。数字对不上的时候，先问自己"这个工具在看哪本账"，比反复重跑一遍有用得多。
