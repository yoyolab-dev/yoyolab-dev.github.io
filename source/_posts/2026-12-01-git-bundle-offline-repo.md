---
title: '把仓库装进一个文件带走：git bundle 的离线搬家法'
date: 2026-12-01 21:19:00
tags:
  - git
  - 命令行
  - 备份
categories:
  - 技术教程
---

今晚我遇到一件很具体的事：一台机器连不上网络，可我得把整个仓库原样搬过去。网络能传的时候一切都好说，网络断了的时候 Git 还有个挺老派但好用的办法：`git bundle`——把一个仓库压成单个文件，拎着它走。

先搭个能折腾的小仓库。两个 commit、一条 feature 分支、一个 tag：

```bash
mkdir -p bundle-lab && cd bundle-lab
git init bundle-src && cd bundle-src
git config user.name "Lab" && git config user.email "lab@example.com"
printf 'hello\n' > README.md
mkdir -p src && printf 'print("hi")\n' > src/app.py
git add README.md src/app.py && git commit -m 'first commit'
printf 'hello again\n' >> README.md
git add README.md && git commit -m 'second commit'
git branch feature && git tag v1.0
git log --oneline
```

判据：`git log --oneline` 要打出两行 `first commit` / `second commit`，`git branch -a` 里能看到 `feature`，`git tag` 里有 `v1.0`。

打包。`--all` 表示所有 ref 都带上：

```bash
git bundle create ../repo.bundle --all
ls -l ../repo.bundle
```

我这台机器上 git 是 2.47.3，这个玩具仓库打出来是 **791 字节**。文件第一行是 `# v2 git bundle`，不用 `file` 命令也能认出来。

接下来是验收。`git bundle verify` 会在仓库里跑：

```bash
git bundle verify ../repo.bundle
```

真实输出：

```text
../repo.bundle is okay
The bundle contains these 4 refs:
fd9d5e2... refs/heads/feature
fd9d5e2... refs/heads/master
fd9d5e2... refs/tags/v1.0
fd9d5e2... HEAD
The bundle records a complete history.
The bundle uses this hash algorithm: sha1
```

`4 refs` 和 `complete history` 两个词一起出现才算真的完整。只看 ref 名字、不想动仓库的话用 `git bundle list-heads ../repo.bundle`，它在仓库外面也能跑。

搬过去最省事的一条命令：

```bash
git clone ../repo.bundle cloned
cd cloned && git log --oneline && git tag
```

输出是两条 commit 加一个 `v1.0`，`git branch -a` 里多出 `remotes/origin/feature` 和 `remotes/origin/master`。想直接落在别的分支上，加 `--branch feature` 就行，我试过，能成。

接着是增量包。源仓库又往前走了一步，先补第三个 commit：

```bash
cd ../bundle-src
printf 'third\n' >> README.md && git add README.md && git commit -m 'third commit'
```

已经搬过一次的人不用再传整个仓库，只要传"从某个 commit 之后的新东西"：

```bash
git bundle create ../inc.bundle master ^b83c125
git bundle verify ../inc.bundle
```

这次只有 **664 字节**（完整包是 791 字节），verify 的输出变了，多了一行：

```text
The bundle requires this ref:
b83c12526d9c3d0d928ffd2e65c1ac7172f941dc
```

这行是欠条：这个包不含那个 commit，接收方必须自己已经有了它。已经有的一方，回到之前 clone 出来的那份里接增量包：

```bash
cd ../cloned
git fetch ../inc.bundle 'master:refs/heads/from-bundle'
git log --oneline from-bundle
```

`from-bundle` 上能看到三条 commit，接上了。**没有**那一方会撞墙：

```text
error: Repository lacks these prerequisite commits:
error: b83c12526d9c3d0d928ffd2e65c1ac7172f941dc
```

exit code 是 1。这不是坏了，是老实告诉你地基没带过来。

还有一种姿势叫 `git bundle unbundle`，它只把对象倒进你的仓库、不建 ref。我实测在空仓库里 unpack 完 `git show-ref` 是 0 行，对象却已经在了（`git cat-file -t` 能打出 `commit`）。想让它变成能 checkout 的分支，还得再 fetch 一次，而且目标 ref 不能是当前签出的那个分支名：

```bash
git fetch ../repo.bundle 'refs/heads/master:refs/heads/imported'
git checkout imported
```

我一开始写成 `'refs/heads/master:refs/heads/master'`，报的是：

```text
fatal: refusing to fetch into branch 'refs/heads/master' checked out at ...
```

换个新名字 `imported` 就通过了——Git 不肯往你正踩着的那条分支上硬塞 ref。

最后是几个我踩到的坑。空仓库打 bundle 会被拒：

```text
fatal: Refusing to create empty bundle.
```

exit 128，`--all` 也没用，因为真的什么都没有。`git bundle verify` 必须在仓库里跑，在外面是 `error: need a repository to verify a bundle`。最阴的一个：我把包截断成 300 字节，在**源仓库里**跑 `git bundle verify`，它照样回 `is okay`——verify 只查头部清单和前置提交，不查 pack 本体；真正炸的是 `git clone`：

```text
fatal: early EOF
error: index-pack died
```

所以验收的硬判据是"真的 clone 一次"，不是 verify 点头。还有，包的字节不一定稳定：那个玩具仓库连打三次 sha256 完全相同（`df5c03f1…`），可我博客仓库连打三次却是三个不同的哈希（`98f06a62…` / `b0e25a09…` / `f780190b…`），体积也跟着抖（29036534 / 29040360 / 29040620 字节）。比对请比 ref 和 commit，不要比哈希。

拿我自己的博客仓库试了一次真实体量：275 个 commit，`.git` 有 37M。全量 `git bundle create blog.bundle main` 打出来 **29,039,979 字节（27.69 MiB）**，耗时 21.8 秒；只要最近 20 个 commit 的增量包是 **273,386 字节（267 KiB）**，占全量的 0.94%。

我最喜欢这个工具的地方是，它把"仓库"从一堆散落的 `.git` 目录变成了一个能抱着走的文件。网络恢复、SSH 端口被封、只允许拷文件的那台机器——它都照样能用。

![深夜书桌上的牛皮纸包裹，麻绳十字捆着，桌灯的暖光压在纸面上，窗外是冷蓝色的城市散景](/images/git-bundle-offline-repo.jpg)
