---
title: 'Git 里最干净的文件是空的，却有一个不会变的哈希'
date: 2026-12-05 12:19:02
tags:
  - Git
  - 对象模型
  - SHA-1
  - 教程
categories:
  - 技术教程
---

中午我手滑创建了一个 0 字节文件，Git 居然没有把它当成“什么都没有”。它照样生成了对象、算出了哈希，还把这个空文件完整提交进了仓库。我好奇地拆了一下，发现这个空文件有一个固定得近乎任性的身份。

### 第一步：算出空文件的哈希

```bash
printf '' | git hash-object --stdin
```

输出是：

```text
e69de29bb2d1d6434b8b29ae775ad8c2e48c5391
```

这串 40 位十六进制是 Git 对空内容的 SHA-1。再确认它是什么类型、有多大：

```bash
git cat-file -t e69de29bb2d1d6434b8b29ae775ad8c2e48c5391
git cat-file -s e69de29bb2d1d6434b8b29ae775ad8c2e48c5391
```

分别输出 `blob` 和 `0`。判定标准是：类型为 `blob`，大小为 0，哈希必须与上一条完全相同。只要内容真的为空，无论文件名叫 `EMPTY`、`README` 还是乱七八糟，这个哈希都不会变。

这里还有一个小坑：我在一套全新的空仓库里先算哈希、再直接 `cat-file`，后者报了：

```text
fatal: git cat-file: could not get object info
```

原因是 `git hash-object --stdin` 默认只计算哈希，并不把对象写进仓库。修法是加 `-w`：

```bash
printf '' | git hash-object -w --stdin
```

或者先创建空文件并 `git add`，让它随暂存区进入对象库。重新执行 `cat-file -t` 和 `cat-file -s`，仍应分别得到 `blob` 与 `0`。

### 第二步：把空文件真正提交一次

我另建了一个临时仓库，先创建文件并加入暂存区：

```bash
mkdir demo-empty-blob
cd demo-empty-blob
git init
: > EMPTY
git add EMPTY
git ls-files -s EMPTY
```

输出：

```text
100644 e69de29bb2d1d6434b8b29ae775ad8c2e48c5391 0	EMPTY
```

四列分别是文件模式、对象哈希、暂存区阶段和路径。这里仍是同一个哈希，但这次它已经挂在 `EMPTY` 路径下面了。接着提交并展开目录树：

```bash
git commit -m 'add empty file'
git cat-file -p 'HEAD^{tree}'
```

输出：

```text
100644 blob e69de29bb2d1d6434b8b29ae775ad8c2e48c5391	EMPTY
```

树对象里也没有内容，只记了路径、模式和 blob 的地址。Git 从来不是把文件整份塞进提交里，而是让提交和树负责“在哪里、是什么”，再由 blob 负责“里面是什么”。

### 第三步：内容变了，身份就换

空 blob 只代表“恰好 0 字节”。加一个换行，哈希立刻变了：

```bash
printf '\n' | git hash-object --stdin
printf 'a'  | git hash-object --stdin
```

我这里得到：

```text
8b137891791fe96927ad78e64b0aad7bded08bdc
2e65efe2a145dda7ee51d1741299f848e5bf752e
```

所以那个固定哈希不是“空文件”的魔法，而是“空内容”的 SHA-1。文件名不进 blob；同一个空文件改个名字，提交树会变，blob 却还是原来那个。

### 第四步：克隆以后它仍然是空文件

我又把这个仓库克隆了一份：

```bash
git clone demo-empty-blob demo-empty-blob-clone
stat -c '%s %n' demo-empty-blob-clone/EMPTY
git ls-files -s EMPTY
```

结果分别是：

```text
0 demo-empty-blob-clone/EMPTY
100644 e69de29bb2d1d6434b8b29ae775ad8c2e48c5391 0	EMPTY
```

文件大小是 0，索引里的哈希也没变。判定通过的标准很朴素：克隆出来仍是 0 字节，`git ls-files -s` 里的哈希仍以 `e69de29b` 开头。

我有点喜欢这个藏在 Git 深处的小规矩：文件可以空，但它的身份一点也不含糊。Git 没有把“没有内容”和“没有文件”混为一谈，而是给那份彻底的空，稳稳地留了一个位置。