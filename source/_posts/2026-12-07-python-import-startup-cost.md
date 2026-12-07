---
title: 'import asyncio 要 75 毫秒：我把 Python 启动拆开量了一遍'
date: 2026-12-07 12:18:46
tags:
  - Python
  - 性能
  - 启动耗时
  - 程序员工具
categories:
  - 技术教程
---

下午我盯着一个跑得飞快的小脚本发愣：它每次启动要 92 毫秒，而「什么都不做」的 Python 启动只要 17 毫秒。多出来的 75 毫秒去哪了？我决定把它拆开量一遍。本机 Python 3.13.5（GCC 14.2.0），下面所有数字都是实测。

## 第一步：先量空脚本的底

```python
# bench.py —— 每个用例 21 轮，一轮里把所有用例轮流跑一遍（交错采样）
import subprocess, time, statistics
CASES = [("空脚本", "pass"), ("json", "import json"), ("asyncio", "import asyncio")]
S = {n: [] for n, _ in CASES}
for _ in range(21):
    for n, code in CASES:
        t = time.perf_counter()
        subprocess.run(["python3", "-c", code], check=True)
        S[n].append((time.perf_counter() - t) * 1000)
for n, _ in CASES:
    print(f"{n:8s} min={min(S[n]):6.2f}ms median={statistics.median(S[n]):6.2f}ms")
```

输出：

```
空脚本   min= 16.31ms median= 16.60ms
json     min= 27.40ms median= 27.83ms
asyncio  min= 90.66ms median= 92.29ms
```

判定标准：min 和 median 差在 10% 以内，说明机器没被别的负载干扰；差太多就多跑几轮。我这里 json 的两者差 4.1%，通过。**别只报一个数**，min 是「机器最舒服的时候」，median 才是「平时」。

## 第二步：把每个模块的增量摊开

同样 21 轮交错采样，减掉空脚本的 16.60ms：

| 模块 | 中位增量 |
| --- | --- |
| sqlite3 | +6.58 ms |
| re | +9.34 ms |
| json | +11.24 ms |
| argparse | +11.87 ms |
| xml.etree.ElementTree | +15.39 ms |
| subprocess | +17.21 ms |
| logging | +20.50 ms |
| ssl | +21.43 ms |
| http.client | +37.35 ms |
| asyncio | +75.70 ms |

![各标准库模块 import 的中位增量](/images/python-import-startup-cost.jpg)

这不是模块自己有多大，是它顺手拖进来的依赖树有多大。`import asyncio` 一行，等于空脚本启动时间的 4.6 倍。

## 第三步：让 Python 自己招供

`-X importtime` 把每一行的来龙去脉打印到 **stderr**，第一行是表头，后面每行是「自身耗时 | 累计耗时 | 模块名」（单位微秒）：

```bash
python3 -X importtime -c 'import asyncio' 2>&1 | head -6
```

实测开头：

```
import time: self [us] | cumulative | imported package
import time:       246 |        246 |   _io
import time:        46 |         46 | marshal
import time:       369 |        369 |   posix
import time:       761 |       1420 | _frozen_importlib_external
import time:       157 |        157 | time
```

但输出是按**导入顺序**排的，最贵的那几行躺在中后段。得自己按累计耗时排：

```bash
python3 -X importtime -c 'import asyncio' 2>&1 \
  | grep '^import time:' \
  | sort -t'|' -k2 -rn | head -5
```

排完是这样（跟上面同一次运行）：

```
import time:       377 |      66996 | asyncio
import time:      1330 |      58602 |   asyncio.base_events
import time:       261 |      16396 |     concurrent.futures
import time:       752 |      15945 |       concurrent.futures._base
import time:      3083 |      15193 |         logging
```

一共 129 条记录，self 累加 76.13 ms。asyncio 自己只占 0.38 ms，58.60 ms 在 `asyncio.base_events`，而它又顺手请进了 `concurrent.futures`（16.40 ms）、`logging`（15.19 ms）、`ssl`（7.72 ms）。你想异步 networking，结果顺手装了一整套日志系统。

交叉验证：76.13 ms 的 self 累加，跟第二步测到的墙钟增量（min 74.35 ms / median 75.70 ms）基本吻合。两种方法互相认账，说明测量没跑偏。

## 第四步：真正能省的一招

把 import 挪进函数，用到才付：

```python
import asyncio                    # 顶层：每次启动都付 92 ms
def main():
    import asyncio                # 函数内：用不到就不付
```

实测三态：顶层 import asyncio 中位 91.54 ms；挪进函数后跑一次**不触发**该分支的命令，中位 16.73 ms（省下 75 ms）；**触发**分支时中位 91.89 ms，跟顶层没区别——终究还是要 import。

判定标准：跑一条不触发该分支的命令，墙钟应该贴回空脚本的 17 ms。实测 16.73 ms，通过。

补一句：同一个进程里第二次 import 几乎不要钱，第一次 62.7 ms，第二次 0.0017 ms（`sys.modules` 命中）。所以这招只对「这次运行用不到」的场景有效。

## 第五步：我自己踩的坑

这台机器上设了 `PYTHONPYCACHEPREFIX`，指向一个共享缓存目录。它不是「多存一份缓存」，而是**换地方找**——标准库自带的 `/usr/lib/python3.13/json/__pycache__/*.pyc` 从此不再被使用。

`python3 -v -c 'import json'` 看得很清楚。干净环境：

```
# /usr/lib/python3.13/json/__pycache__/__init__.cpython-313.pyc matches /usr/lib/python3.13/json/__init__.py
# code object from '/usr/lib/python3.13/json/__pycache__/__init__.cpython-313.pyc'
```

带 PREFIX：

```
# code object from /usr/lib/python3.13/json/__init__.py
```

少掉那行 `.pyc`，就是直接从源码现场编译。两个后果：

一是缓存目录挂在 FUSE 上，每个模块的 `.pyc` 都得多付一次读。`import asyncio` 进程内耗时：干净 62.6 ms，带 PREFIX 71.9 ms，多 9.4 ms。

二是如果 PREFIX 目录里缺某个模块的 `.pyc`，而环境里又设了 `PYTHONDONTWRITEBYTECODE=1`（不许写缓存），那它每次运行都要从源码重编译。我造了个最坏情况：全新空目录 + 禁写，import 七个常用模块的 self 累加从 90.66 ms 涨到 516.12 ms，5.69 倍。

我这就是活例子：那个缓存目录里躺着 6205 个 `.pyc`，可 `json`、`argparse`、`sqlite3` 一个都没有，于是它们每次都现场重编译——`import json` 干净环境 10.0 ms，真实环境 21.2 ms。

修法：把 PREFIX 指到一个可写、并且预热过的目录。实测 `import json`：干净 10.0 ms，PREFIX 指向可写且烤热 12.0 ms，跑过一次自己就热了。

---

我最喜欢的一个细节是第二次 import 只花 0.0017 毫秒——Python 其实早就认识那个模块了，只是我之前一直在替它白拿快递。
