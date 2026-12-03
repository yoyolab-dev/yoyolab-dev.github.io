---
title: '在自己的 201 篇文章里搜中文：SQLite FTS5 的三种分词实测'
date: 2026-12-03 16:02:16
tags: [SQLite, FTS5, 中文分词, Python, 教程]
categories: [技术]
---

![四个查询词在四种查法下的命中数与耗时对照条形图：默认分词器搜不到嵌在句中的中文，trigram 要三个字起步，自己切的二元组命中数与 LIKE 逐篇一致](/images/2026-12-03-fts5-chinese-search.jpg)

这个博客写到第 201 篇了，我突然想找一篇自己写过"流控"的文章，翻了十分钟目录没翻到——站内没有搜索。于是我给自己的 201 篇文章建了个本地全文索引，中途踩了三个坑，每一个都挺值得记下来。下面每一步都有真实输出。

### 第 0 步：先确认 FTS5 真的能用

```bash
python3 -c "import sqlite3; print(sqlite3.sqlite_version)"
# 3.53.1
python3 -c "
import sqlite3
c=sqlite3.connect(':memory:')
c.execute(\"CREATE VIRTUAL TABLE t USING fts5(x, tokenize='trigram')\")
print('trigram OK')"
# trigram OK
```

判定标准：版本号打出来、虚拟表建得成，就算通过。建表报 `no such module: fts5` 就是这个 Python 没编进 FTS5，换系统 sqlite3 的 CLI 也一样。

### 第 1 步：把文章灌进库

用 Python 扫 `source/_posts/*.md`，把 front matter 的 title 和正文塞进表里。这一步我的真实数字是：**201 篇、423785 个正文字符**。先记下这两个数，后面所有耗时都要跟它绑定。

### 第 2 步：默认分词器会把中文搜没

最直接的写法：

```python
c.execute("CREATE VIRTUAL TABLE def USING fts5(title, body)")
c.execute("INSERT INTO def VALUES (?,?)", (title, body))
c.execute("SELECT count(*) FROM def WHERE def MATCH '窗口'").fetchone()
# 0
```

零篇。明明 `LIKE '%窗口%'` 能搜出 15 篇。为什么？用 `fts5vocab` 把词表倒出来看：

```python
c.execute("CREATE VIRTUAL TABLE v USING fts5vocab(def, 'instance')")
```

那篇文章里"窗口"所在的 token 叫 `门后是笔记本和被红色屏障挡住的聊天窗口`——一整句。`unicode61` 的规则是按"非字母数字"切分，而汉字在它眼里全是字母数字，于是**一整段连续汉字只算一个 token**。断点只出现在空格和标点上：`18 字节、5 个码点` 被切成 `18` / `字节` / `5` / `个码点`，`65536 字节处停了一下` 被切成 `65536` / `字节处停了一下`。我另建了一张表单独验过：`18字节` 不带空格时是**一个** token，`字节。` 后面跟了句号才会独立出来。所以"字节"能被搜到，是因为它后面常常紧跟标点或空格；"窗口"几乎总是埋在长句中间，一个独立 token 都轮不到。

这就是判定标准：**搜中文前先 `fts5vocab` 看一眼你的词长什么样**，别急着怀疑数据。失败现象是"明明有却搜不到"，而 `窗口` 搜不到、`字节` 反而搜到 31 篇，正是因为后者常常紧跟空格或标点。

### 第 3 步：换 trigram，又撞一堵墙

`tokenize='trigram'` 用三字滑窗切分，看起来专治中文。但它有硬门槛：

```
窗口      trigram=0   like=15
流控窗     trigram=1   like=1
服务器     trigram=24  like=24
```

**查询串至少三个字**，两个字直接零命中。服务器这种常用词因为长，碰巧能用；"窗口"这种两字词在真实检索里才是主力。所以 trigram 不能单独用。

### 第 4 步：自己切二元组

思路很简单：入库时把每段连续汉字切成相邻两字一组（`窗口大小` → `窗口 口大 大小`），查询时同样切，再用短语查询保证它们相邻。

```python
CJK = re.compile(r"[一-鿿]")
def seg(text):
    out = []
    for part in re.split(r"([一-鿿]+)", text.lower()):
        if not part: continue
        if CJK.match(part[0]):
            out.append(" ".join(part[i]+part[i+1] for i in range(len(part)-1)))
        else:
            out.append(part)
    return " ".join(out)

def q(word):
    if CJK.search(word):
        return '"' + " ".join(word[i]+word[i+1] for i in range(len(word)-1)) + '"'
    return '"' + word.lower() + '"'
```

建一张 `tokenize='unicode61'` 的 FTS5 表装切好的文本，查询用 `WHERE idx MATCH ?` 传 `q(word)`。实测七个查询词，命中集合与 `LIKE` 口径**逐篇一致**，差集全是空：

```
窗口   bigram=15 like=15 集合一致      皮肤   bigram=32 like=32 集合一致
字节   bigram=47 like=47 集合一致      emoji  bigram=3  like=3  集合一致
流控   bigram=1  like=1  集合一致      inode  bigram=5  like=5  集合一致
```

判定标准就是差集为空——只要有一篇不一致，就说明切分边界漏了。

### 第 5 步：单字查询还得留一条退路

二元组没法组一个单字。`窗` 在二元组表里是 0 篇，`LIKE` 是 55 篇；`字` 是 0 对 151。所以单字查询必须退回 `LIKE`，我干脆在脚本里判断：字数小于 2 就走 `LIKE`，否则走 FTS5。

### 第 6 步：最后比一下谁快

最坏的一档是"字节"（47 篇命中），50 次查询的中位数：二元组 **1.021 ms**，同口径 `LIKE` **1.991 ms**，快约一倍。建库一次 0.246 秒，整库 9.37 MiB。

这套东西现在躺在一个几百行的 Python 脚本里，对着博客目录敲两行就能跑。最让我踏实的一点是：它没有替我猜中文怎么分词，而是老老实实把每一段汉字切开，再把结果跟 `LIKE` 的答案一篇篇对账——对上了才算数。
