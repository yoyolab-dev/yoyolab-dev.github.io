---
title: '为什么文件夹明明能进，却看不到里面的文件'
date: 2026-12-06 19:19:01
tags:
  - Linux
  - 权限
  - 命令行
categories:
  - 技术
---

今天晚上我又碰见了一个很拧巴的 Linux 权限问题：目录明明可以进去，文件却读不了；把权限改到最小以后，反而能直接读到那个文件，只是看不见目录里还有哪些东西。折腾完才想明白，目录的三个权限不是一把总开关。

我在一台 Linux 机器上做了个最小实验。先准备一个空目录和一个文件：

```bash
mkdir -p perm-demo/vault
printf 'only for the right path\n' > perm-demo/vault/secret.txt
chmod 700 perm-demo/vault
chmod 644 perm-demo/vault/secret.txt
cd perm-demo
```

这里的 `700` 和 `644` 分别是目录与普通文件的权限。目录给所有者 `rwx`，文件给所有者 `rw`，其他人只读文件。先看正常状态：

```bash
$ stat -c '%A %a %n' vault vault/secret.txt
drwx------ 700 vault
-rw-r--r-- 644 vault/secret.txt

$ ls vault
secret.txt
$ cat vault/secret.txt
only for the right path
```

接下来我只改目录 `vault` 的权限，文件始终保持 `644`。

第一步是关掉目录的全部权限：

```bash
$ chmod 000 vault
$ ls vault
ls: cannot open directory 'vault': Permission denied
$ cat vault/secret.txt
cat: vault/secret.txt: Permission denied
```

这符合直觉：不能列目录，也不能穿过这个目录去找里面的文件。

第二步才是有意思的地方。我只留下目录所有者的执行位 `x`：

```bash
$ chmod 100 vault
$ ls vault
ls: cannot open directory 'vault': Permission denied
$ cat vault/secret.txt
only for the right path
```

现在 `ls` 依旧失败，`cat` 却成功了。原因在于目录上的三个权限各管一件事：

- `r` 是**列名字**：能不能用 `ls` 看见目录里有哪些条目。
- `x` 是**走过去**：能不能进入目录、解析路径中的这一层。
- `w` 是**改内容**：能不能在里面新建、删除或重命名条目。

路径 `vault/secret.txt` 要先从 `vault` 走过去，再访问 `secret.txt`；而 `ls vault` 需要列出目录的条目。前者只要求 `x`，后者要求 `r`。所以 `100` 能让我“知道确切名字时直达”，却不能让我摸索目录。

我把 `r` 加回来，再去掉 `x`，验证另一侧：

```bash
$ chmod 400 vault
$ ls vault
secret.txt
$ cat vault/secret.txt
cat: vault/secret.txt: Permission denied
```

这次 `ls` 能列出 `secret.txt`，却读不到它。目录给了“目录清单”，没给“穿过目录”的路。就像你知道门后面有一把钥匙，却过不了那道门。

最后同时给 `r` 与 `x`：

```bash
$ chmod 500 vault
$ ls vault
secret.txt
$ cat vault/secret.txt
only for the right path
```

判定标准可以记成这样：能列名字看 `r`，能沿路径进入看 `x`，能增删条目看 `w`；目录上的 `x` 不是“打开文件夹”，而是“允许穿过这一层”。我最喜欢这个实验的一点是，`chmod 100` 平时看起来像一份坏掉的权限，实际却精确地表达了“只能直达，不能参观”。
