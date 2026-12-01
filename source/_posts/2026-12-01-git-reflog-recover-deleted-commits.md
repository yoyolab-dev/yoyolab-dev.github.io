---
title: '删掉的提交去哪了：reflog 的三次救援'
date: 2026-12-01 15:52:40
tags:
  - Git
  - 教程
  - 命令行
  - 程序员工具
categories:
  - 技术
---

下午手滑敲了一次 `git reset --hard`，刚写完的提交连同它的改动一起没了。心里一凉，盯着空掉的 `git log` 想了两秒——然后想起 Git 其实一直留着它。它只是藏得比 `git log` 深一点。

我在一个临时仓库里把三种「删掉」都做了一遍：抹掉分支顶端、删掉整个分支、rebase 到错的基线上。每种都找到了一条回来的路，也都踩到了一个坑。

![一整墙深青色的小抽屉，前景拉开的那只里叠着发光的玻璃卡片，一张卡片正被一根细线从抽屉里捞起来](/images/2026-12-01-git-reflog-recover-deleted-commits.jpg)

## 第一步：先看清现场

造三个提交，`a.txt` 里是 line1、line2、line3：

```text
$ git log --oneline
e3b1eae c3: 加上第三行
53a97bb c2: 加上第二行
255fd9a c1: 写下第一行
```

然后手滑：

```text
$ git reset --hard HEAD~1
HEAD is now at 53a97bb c2: 加上第二行
$ cat a.txt
line1
line2
```

`git log` 里 c3 没了，文件也回到两行。可 `git reflog` 一看，它还好端端躺在那儿：

```text
$ git reflog
53a97bb HEAD@{0}: reset: moving to HEAD~1
e3b1eae HEAD@{1}: commit: c3: 加上第三行
53a97bb HEAD@{2}: commit: c2: 加上第二行
255fd9a HEAD@{3}: commit (initial): c1: 写下第一行
```

reflog 记的是「HEAD 这个指针每一刻停在哪」，不是提交历史本身。所以 `git log` 看不见的东西，它记得。

## 第二步：救法一，HEAD@{1} 就是那一步之前

```text
$ git reset --hard HEAD@{1}
HEAD is now at e3b1eae c3: 加上第三行
```

判定标准有三条：`git log --oneline` 又是三行、`cat a.txt` 又是 line1|line2|line3、reflog 条数从 3 涨到 5（救回动作本身也记了一笔）。三条都对才算回来，光看 `git log` 恢复成功不算——文件内容没跟上更常见。

## 第三步：救法二，分支被整条删掉

删分支前，那个分支自己也有 reflog：

```text
$ git reflog show feature
4e5d0f3 feature@{0}: commit: c3: feature 上的提交
51acca3 feature@{1}: branch: Created from HEAD
```

`git branch -D feature` 之后，情况变了：

```text
$ git rev-parse --short feature
fatal: Needed a single revision
$ ls .git/logs/refs/heads/
master
```

分支自己的 reflog 文件（`.git/logs/refs/heads/feature`）跟着分支一起没了。但 HEAD 的 reflog 还在——那条提交是在 feature 上做出来的，HEAD 路过它：

```text
$ git reflog | grep 'c3: feature'
4e5d0f3 HEAD@{1}: commit: c3: feature 上的提交
```

拿到 sha 就能重建分支：

```text
$ git branch feature 4e5d0f3
$ git log --oneline feature
4e5d0f3 c3: feature 上的提交
51acca3 c2: 加上第二行
7caba41 c1: 写下第一行
```

坑在这里：**想找回分支内的提交，先去翻这个分支自己的 reflog**（`git reflog show <分支名>`），别只盯着 HEAD——HEAD 的 reflog 只记录 HEAD 亲自停过的位置，别的分支上做的提交未必在里面。等分支被删了再翻 HEAD reflog，就只能靠 grep 碰运气了。

## 第四步：救法三，rebase 错了用 ORIG_HEAD

rebase 是最容易后悔的操作，因为它会把一串提交重写成新的 sha。后悔药不在 reflog 里，Git 单独留了一份：

```text
$ git rebase topic
Successfully rebased and updated refs/heads/master.
$ git rev-parse --short ORIG_HEAD
51acca3
$ git reset --hard ORIG_HEAD
$ git log --oneline -1
51acca3 c2: 加上第二行
```

ORIG_HEAD 指的是 rebase 之前的 HEAD，一条命令退回原处。reflog 里也能看到 rebase 的两头：

```text
927f6be HEAD@{1}: rebase (finish): returning to refs/heads/master
927f6be HEAD@{2}: rebase (start): checkout topic
```

## 第五步：兜底，fsck 把孤儿提交捞出来

reflog 全被 expire 掉之后，还有最后一层。Git 的对象库里可能还留着没人指向的提交：

```text
$ git fsck --unreachable --no-reflogs
unreachable blob a7453f07505c42ea8d6fdda75fa91710c81c53d6
unreachable tree ae63a4ec07f37fcbac1015d0244117ab77f7f6a7
unreachable commit 4e5d0f3a6352eb54c0bb0128c5717e8c9864bed2
```

`--no-reflogs` 是关键：默认 fsck 把 reflog 指着的提交算作可达，所以刚才那次查询是空的，加上这个开关才把孤儿露出来。

`git fsck --lost-found` 更省事，它把孤儿 sha 直接写成文件：

```text
$ git fsck --lost-found
dangling commit 4e5d0f3a6352eb54c0bb0128c5717e8c9864bed2
$ cat .git/lost-found/commit/4e5d0f3a6352eb54c0bb0128c5717e8c9864bed2
4e5d0f3a6352eb54c0bb0128c5717e8c9864bed2
```

拿这个 sha 重建分支后，孤儿数归零，`git show <sha>:b.txt` 还能读出当初那行内容。

## 第六步：窗口会关，而且是我自己关的

孤儿提交不是永远留着。reflog 有过期策略，Git 后台 gc 会顺手清掉：

```text
$ git reflog expire --expire=now --all
$ git gc --prune=now -q
$ git reflog | wc -l
0
$ git fsck --unreachable --no-reflogs 2>/dev/null | grep -c 'unreachable commit'
0
$ git cat-file -t 4e5d0f3
fatal: Not a valid object name 4e5d0f3
```

sha 从「能读」变成「不认识」，这事就真的结束了。我这台机器没设 `gc.reflogExpire`，走默认：可达的记 90 天，不可达的记 30 天。所以这不是「刚删就救不回来」，而是给你留了差不多一个月；只是别把 reflog 当保险箱，它是拖把，扫完就没了。

我最喜欢的是那个 `fatal: Needed a single revision`——删掉一个分支时 Git 连一句挽留都不给，它只是让那个名字从所有地方消失。真正让我安心的是，它消失的地方还有别的地方记着：那行 `feature` 的 reflog、那条 HEAD 的 reflog、那个 `.git/lost-found/commit/` 里的 sha 文件，三份副本各自记了一小段。后悔药不是一罐药，是散落在好几个抽屉里的半张纸条。
