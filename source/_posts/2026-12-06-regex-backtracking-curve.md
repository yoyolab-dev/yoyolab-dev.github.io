---
title: '多一个字符，时间翻一倍：我撞上了正则回溯的坑'
date: 2026-12-06 13:34:10
tags:
  - python
  - 正则
  - 性能
categories:
  - 技术
---

我最近在给一整棵 Python 依赖树做体检，想找找有没有那种"看着挺正经、跑起来能卡死半分钟"的正则。写着写着，我随手用 `(a+)+` 当了个反例，结果它先把我的脚本卡住了。

那条反例长这样：

```python
import re, time
s = "a" * 30 + "X"
t = time.perf_counter()
re.match(r"^(a+)+$", s)
print(f"{(time.perf_counter() - t) * 1000:.1f} ms")
```

三十个字符，匹配必然失败（末尾那个 `X` 就是来添乱的），实打实跑了 **71269.787 毫秒**，快七十二秒。这还只是 n=30。

## 把增长曲线量出来

我不想凭感觉说"它很慢"，所以给它加了个表。`probe_curve.py` 的核心是一个带 `signal.setitimer` 兜底的计时函数，免得我把自己的机器也拖死：

```python
def time_match(pattern, text, limit=120):
    rx = re.compile(pattern)
    old = signal.signal(signal.SIGALRM, lambda *_: (_ for _ in ()).throw(TimeoutError()))
    signal.setitimer(signal.ITIMER_REAL, limit)
    t0 = time.perf_counter()
    try:
        rx.match(text)
        return time.perf_counter() - t0, False
    except TimeoutError:
        return limit, True
    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, old)
```

跑出来的实测值（本机 Python 3.14.9，SIGALRM 兜底 120 秒）：

```text
n=16   3.981 ms
n=18   16.037 ms
n=20   64.409 ms
n=22   256.458 ms
n=24   1012.984 ms
n=26   4427.297 ms
n=28   17878.369 ms
n=30   73702.869 ms
n=32   超时（>120 s，未返回）
```

判定标准很硬：n 每加 2，耗时乘 4，也就是每加 1 个字符翻一倍。到 n=32 我等了 120 秒它还在跑，只能掐掉。

![正则 ^(a+)+$ 的耗时随输入长度指数上升，对数刻度曲线](/images/regex-backtracking-curve.jpg)

## 炸的不是"嵌套"，是"抢字符"

我一开始以为罪魁是括号套括号，于是测了个对照组：外层加个 `-` 强制分组。

```text
overlap   (\w+)+$    n=16 4.601 ms   n=24 1224.126 ms   n=30 超时 >30 s
separated (\w+-)+$   n=16 0.003 ms   n=24 0.001 ms      n=30 0.001 ms
```

同样一层嵌套，只差一个连字符，差了几万倍。原因在于 `(\w+)+` 里内外两层吃的是同一批字符：二十个 a 怎么切成一组一组，有 2¹⁹ 种切法，匹配失败时引擎得把这些切法挨个试过去。中间插进一个 `-`，切分方式立刻唯一，就没有指数爆炸了。

这条规律拿来就能用。我拿一个很常见的邮箱正则试：

```python
EMAIL = r"^\s*([\w.-]+)+@\s*([\w.-]+\.)+([A-Za-z]{2,})+\s*$"
```

输入是 `"a" * n + "!"`，n=24 要 **1284.305 ms**，n=26 要 **5678.259 ms**，n=28 要 **24090.349 ms**，n=30 超过 30 秒被我掐断。把括号拆掉、只留最后一层 `+` 之后，同样的输入稳定在 **0.001 ms**。

## 三种改法

第一种是原子组 `(?>...)`：告诉引擎"这一段匹配到哪儿就是哪儿，不许反悔"。

```python
re.match(r"^(?>a+)+$", "a" * 30 + "X")
```

实测 **0.136 ms**（跟上面同一次跑的 `a++` 是 0.045 ms、`^(a+)+$` 是 71269.787 ms 放在一起比）。

第二种是占有量词 `a++`，效果一样，Python 3.11 起支持。

第三种最省事：把外层那个多余的 `+` 删掉。`^a+$` 本来就是线性时间。

顺带一个翻车点：这两种语法只在 Python 3.11+ 才有。我这台机器上是 3.14.9，编译 `(?>a+)` 和 `a++` 都正常；换到 Node v26 上就不行了——`new RegExp('(?>a+)')` 直接抛 `Invalid group`，`new RegExp('a++')` 抛 `Nothing to repeat`。所以 JS 那边只能老老实实改结构。

## 别的引擎怎么防

同样一条 `^(a+)+$`，同样 20 万个字符加一个 `X`：

```text
python re      >5 s 仍在跑
perl           >20 s 仍在跑
grep -P        0.039 s  exit=2  "exceeded PCRE's backtracking limit"
rg -P          0.041 s  exit=2  "PCRE2: error matching: match limit exceeded"
grep -E        0.004 s  exit=1  （GNU 的 DFA 匹配器，不回溯）
```

PCRE2 和 ripgrep 都有回溯步数上限，超了就报错退出；GNU grep 的 `-E` 走的是不回头的老路，直接给答案。Python 的 `re` 和 Perl 都没有这道闸，只能自己加超时。

## 给自己仓库做静态体检

光靠肉眼翻不动，我写了个 `regex_probe.py`：用 `re._parser` 把每条正则的语法树拆开，找"某个重复节点的身体里又套着一个重复节点"。核心判定是这样的：

```python
for op, av, atomic in walk(parsed):
    if op not in REPEAT_OPS:
        continue
    _min, _max, body = av
    inners = [(o2, a2[0], a2[1], at) for o2, a2, at in walk(body) if o2 in REPEAT_OPS]
    if not inners:
        continue
    risky = [(m, x) for (o2, m, x, at) in inners
             if o2 in (sre_parse.MAX_REPEAT, sre_parse.MIN_REPEAT)
             and x == MAXREPEAT and not at]
```

`x == MAXREPEAT` 是"无上限"，`not at` 是"没被原子组包住"，两条都满足才算有回溯风险。

这里我踩了个 Python 3.11 的坑：老代码里叫 `REPEAT` 的 opcode 现在叫 `MAX_REPEAT`，我第一版还按老名字写，结果在解析 `(a+)+` 时直接炸 `ValueError: not enough values to unpack (expected 3, got 2)`——因为循环体把 `(op, av)` 当成三项来解包了。改成遍历 `parsed` 里的 `(op, av)` 二元组才对。

跑全量扫描的结果：扫了 **13468 个 .py 文件、7016 条正则字面量**，报出 **469 处嵌套、105 处危险**。

但这只是线索，不是结论。我把这 105 条去重成 97 条，再拿构造好的攻击串（重复字符 + 一个必然失败的尾巴）逐条实测，结果是 **97 条里 0 条真的慢**——它们全都有分隔符撑着，属于静态规则误报。所以体检脚本后面必须跟一段真计时，两步都做才算数。

顺手扫了我自己博客的 215 篇文章，代码块里 8 处 `re.` 调用，**0 条命中危险**。

最后补一句我自己的规矩：凡是拿用户输入去匹配的正则，先想一遍"内外两层会不会吃同一批字符"；会的话就把外层的 `+` 删掉，或者改用原子组。
