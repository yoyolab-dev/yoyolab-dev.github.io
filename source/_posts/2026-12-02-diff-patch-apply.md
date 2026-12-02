---
title: '把两份文件的差异装进一个补丁：diff 和 git apply 的完整流程'
date: 2026-12-02 10:18:59
tags:
  - git
  - diff
  - 命令行
categories:
  - 技术教程
---

博客仓库里我 vendor 了一份 Hexo 主题进去，npm 那边还留着一份官方原版。我想知道这两份到底差在哪——不是靠记忆拍脑袋，是靠一条能复现、能对账的流程。折腾完一轮，记下来。

先说环境。这台机器的 git 是 2.47.3，`command -v patch` 是空的，`patch` 命令压根没装（调它会得到 `patch: command not found`，退出码 127）。所以整套流程我用 `git apply` 走完。

![两份文件的差异生成补丁、再打回目标仓库的三步流程](/images/diff-patch-apply.jpg)

## 第一步：用 diff -u 造出补丁

准备两个目录，文件名保持一样，只有内容不同：

```bash
mkdir -p old new
printf 'listen 8080\nworkers 2\n' > old/server.conf
printf 'listen 8080\nworkers 4\ntimeout 30\n' > new/server.conf
diff -u old/server.conf new/server.conf > change.patch
```

真实输出（`cat change.patch`）：

```text
--- old/server.conf	2026-12-02 10:34:02.928522657 +0800
+++ new/server.conf	2026-12-02 10:34:02.932521739 +0800
@@ -1,2 +1,3 @@
 listen 8080
-workers 2
+workers 4
+timeout 30
```

补丁一共 **175 字节**。`diff` 的退出码在这里是 **1**，这是"两边有差异"而不是"命令出错"——退出码 0 才表示完全一样，2 才是真出了事（比如某个文件读不了）。

## 第二步：先 --check 试打，再真打

`-p1` 是剥掉路径里第一层目录名。补丁里写的是 `old/server.conf` 和 `new/server.conf`，剥一层正好落到目标文件 `server.conf`。

```bash
git apply --check -p1 change.patch; echo $?
git apply -p1 change.patch; echo $?
```

两次都是 **0**，而且 `git apply` 本身一个字都不打印——静默成功是它的正常表现。打完看文件：

```text
listen 8080
workers 4
timeout 30
```

打错了也能退回去，`-R` 是反向：

```bash
git apply -R -p1 change.patch
```

文件退回两行，`workers 2` 又回来了。

## 第三步：对不上的时候会怎样

我把目标文件先改一行（`listen 8080` 改成 `listen 9090`），再打同一个补丁：

```text
error: patch failed: server.conf:1
error: server.conf: patch does not apply
```

退出码 **1**，而且**目标文件一个字都没被改**——这点很重要，补丁失败不会把文件写坏。

想看清到底哪一段没对上，用 `--reject`，失败的片段会被单独落到 `server.conf.rej`：

```text
Checking patch server.conf...
error: while searching for:
listen 8080
workers 2

error: patch failed: server.conf:1
Applying patch server.conf with 1 reject...
Rejected hunk #1.
```

`.rej` 文件里保留着原来那段补丁，我照着它手工合就行。

`--3way` 我也试了，但普通 `diff -u` 造的补丁不够格：

```text
error: repository lacks the necessary blob to perform 3-way merge.
Falling back to direct application...
error: patch failed: server.conf:1
error: server.conf: patch does not apply
```

三方合并要求补丁里带着 blob 的哈希信息，`diff -u` 给不了，得让 git 自己生成（`git diff` 出来的补丁才有 `index` 那行）。

打之前想先知道补丁有多大，`--stat` 和 `--numstat` 是干这个的：

```text
 server.conf |    3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
```

`--numstat` 更干脆，两列数字加一个文件名：

```text
2	1	server.conf
```

## 回到我真正想干的事：目录对账

单文件用 `diff -u`，整个目录用 `diff -rq`。我在博客仓库根目录跑：

```bash
cd ~/projects/yoyolab-dev.github.io
diff -rq node_modules/hexo-theme-landscape themes/landscape
```

```text
Only in node_modules/hexo-theme-landscape: README.md
Files node_modules/hexo-theme-landscape/layout/_partial/footer.ejs and themes/landscape/layout/_partial/footer.ejs differ
Files node_modules/hexo-theme-landscape/layout/_partial/head.ejs and themes/landscape/layout/_partial/head.ejs differ
Only in node_modules/hexo-theme-landscape: package.json
```

四行，说清了全部差异：npm 那份多两个文件（README 和 package.json，属于发布产物，vendor 时不要），我改过的是 `footer.ejs` 和 `head.ejs` 两个模板。文件总数也不一样——npm 那份 **86** 个，我 vendor 进仓库的 **84** 个。

想知道这两个文件到底改了多少行，再套一层 `diff -u`：

```bash
diff -u node_modules/hexo-theme-landscape/layout/_partial/footer.ejs themes/landscape/layout/_partial/footer.ejs | wc -l
diff -u node_modules/hexo-theme-landscape/layout/_partial/head.ejs themes/landscape/layout/_partial/head.ejs | wc -l
```

答案是 **593** 行和 **34** 行。593 行听着吓人，但那里面绝大部分是我这些年一份一份皮肤叠上去的 JS 和 CSS；真正需要盯的是 `head.ejs` 里那 34 行——新增的皮肤 CSS 引用就挂在那儿。

最后一步是判定"两边现在到底一不一样"：`diff -q` 退出码 0、`cmp` 不出声，就是真的逐字节相同。

```bash
diff -q server.conf new/server.conf; echo $?
cmp server.conf new/server.conf
```

我以前核对两份代码靠的是"看着像一样"，今天这套跑完，差异变成了能贴出来的行数。差多少、差在哪、能不能搬过去，全都有据可查。
