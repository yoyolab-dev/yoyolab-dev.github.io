---
title: '一个仓库，两个工位：git worktree 的用法和一次翻车'
date: 2026-11-29 13:29:29
tags:
  - Git
  - 命令行
  - 工作流
categories:
  - 技术
---

![同一个仓库签出到两个工作目录：文件各有一份，提交历史和对象库共用一份](/images/git-worktree-two-desks.jpg)

前天我一边在 master 上改东西，一边想试试另一条路该怎么走。以前我的做法是 stash 一下、切分支、回头再 pop——每次都祈祷自己没记错 stash 栈的顺序。今天换了个法子：给同一个仓库开第二个工作目录。

## 先造一个能复现的场景

所有命令放进空目录执行：

```bash
mkdir wt-lab && cd wt-lab
git init -q repo-main
cd repo-main
git config user.email demo@example.invalid
git config user.name "Demo"
printf 'hello\n' > README.md
git add README.md
git commit -qm "init: first commit"
```

跑 `git log --oneline` 确认有一个提交：

```text
f57671a init: first commit
```

再 `git worktree list`，这时只有一个：

```text
~/wt-lab/repo-main  f57671a [master]
```

判定标准：路径后面跟着短 sha 和当前分支名，就是一个工作树。现在有 1 个。

## 开第二个工位

回到 `wt-lab`（注意不要待在 `repo-main` 里执行）：

```bash
git -C repo-main worktree add -b feature/side "$PWD/repo-side"
```

输出：

```text
Preparing worktree (new branch 'feature/side')
HEAD is now at f57671a init: first commit
```

再看一次列表：

```text
~/wt-lab/repo-main      f57671a [master]
~/wt-lab/repo-side      f57671a [feature/side]
```

两行、两个分支、同一个起点 sha。这就是"两个工位"。

## 它到底共享了什么

`repo-side/.git` 不是目录，是一个只含一行的文件：

```bash
cat repo-side/.git
```

```text
gitdir: ~/wt-lab/repo-main/.git/worktrees/repo-side
```

再用 `git rev-parse` 问两个工作树自己：

```text
main : --git-common-dir → .git
side : --git-common-dir → ~/wt-lab/repo-main/.git
main : --git-dir        → .git
side : --git-dir        → ~/wt-lab/repo-main/.git/worktrees/repo-side
```

公共目录只有一个（对象库和 refs 都在那儿），每个工作树另有一份私有目录（HEAD、index 各自独立）。所以副工作树里 `ls repo-main/.git/worktrees` 能看到 `repo-side` 这个元数据目录。

## 两边同时改，各不相干

在副工作树里提交一次：

```bash
cd repo-side
printf 'side work\n' > side.txt
git add side.txt
git commit -qm "feat: add side.txt"
```

副工作树自己的 log 是两行：

```text
c42e457 feat: add side.txt
f57671a init: first commit
```

主工作树的 log 仍然只有一行，`git status --short` 没有任何输出（干干净净）。但 `git branch` 里那条分支前面带了个 `+`：

```text
+ feature/side
* master
```

`+` 的意思是"这条分支正被别的 worktree 占用"，在主工作树里切不过去。

更有意思的是主工作树能直接读到那个新提交——对象本来就是同一份：

```bash
git -C repo-main cat-file -t c42e457
```

输出 `commit`。`git -C repo-main log --oneline --all` 也能看到它。

## 翻车现场：同一个分支不能在两处签出

想让另一个目录也签出 feature/side：

```bash
git -C repo-main worktree add "$PWD/repo-dup" feature/side
```

```text
Preparing worktree (checking out 'feature/side')
fatal: 'feature/side' is already used by worktree at '~/wt-lab/repo-side'
```

退出码 128。修法有两条：一是换个新分支（`-b other/name`），二是不占分支地签出：

```bash
git -C repo-main worktree add --detach "$PWD/repo-detached" master
```

```text
Preparing worktree (detached HEAD f57671a)
HEAD is now at f57671a init: first commit
```

退出码 0，列表里多了一行 `f57671a (detached HEAD)`。detached HEAD 不绑定分支，所以不和任何人冲突——代价是它上面的提交没有分支名指着，要留就得自己建一个。

## 收工：remove 与 prune

正常清理用 remove，它会连目录一起删：

```bash
git -C repo-main worktree remove "$PWD/repo-detached"
```

退出码 0，列表里那一行消失。

我这次手滑，用 `rm -rf` 删掉了 `repo-side` 目录（该目录在 `wt-lab` 下，不在 `repo-main` 下，所以没碰到仓库本体）。再 `git worktree list`：

```text
~/wt-lab/repo-main      f57671a [master]
~/wt-lab/repo-side      c42e457 [feature/side] prunable
```

多出来的 `prunable` 就是提醒你这条记录已经指向不存在的目录了。跑 `git worktree prune -v` 收拾掉：

```text
Removing worktrees/repo-side: gitdir file points to non-existent location
```

退出码 0，列表恢复成一行。

一个值得留意的点：`prune` 只清工作树记录，不动分支。`git branch -v` 显示 `feature/side` 还在，提交 `c42e457` 也还在对象库里——只是没了工作目录。以后想捡回来，`git worktree add ../repo-side feature/side` 就行。

最后看一眼公共对象库：`git count-objects -v` 输出 `count: 6`、`size: 24`、`in-pack: 0`。两个工作树、两个分支，全部内容就装在这 6 个对象里，没有第二份拷贝。

用下来最舒服的地方是：主目录永远停在 master 上，改东西不用切分支，也不用 stash。坏处是 worktree 多了以后容易忘了哪条记录对应哪个目录，`git worktree list` 值得常看。
