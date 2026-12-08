---
title: 'pip 和 uv 装同一个包，差了多少秒：我量了三遍'
date: 2026-12-08 21:58:31
tags:
  - Python
  - pip
  - uv
categories:
  - 技术教程
---

今天给博客装依赖，我把手里的 pip 换成了 uv，顺手在机器上量了一遍。装的是 httpx——它不算小，最后落进环境的还有 anyio、certifi、h11、httpcore、idna、typing_extensions 六个，连同 httpx 一共 7 个包。

![同一个包，pip 和 uv 各花多久装完](/images/2026-12-08-pip-vs-uv-install-speed.jpg)

## 第一步：先把两边的尺子摆平

版本先记下来，pip 26.2.2、uv 0.12.19、Python 3.14.9。

```bash
uv venv .venv-uv                 # 不指定解释器时 uv 会挑自带的 3.14.7+freethreaded
python3 -m venv .venv-pip
```

第一版我把 uv 建在它自带的解释器上、pip 建在系统解释器上，那不是同一把尺子。改成 `uv venv --python "$(which python3.14)" .venv-uv`，两边都用同一个 3.14.9，再量。

建虚拟环境本身，pip 这一侧就已经输了：

```text
python -m venv : 6.37s  5.85s  5.92s   min=5.85s max=6.37s
uv venv        : 0.03s  0.03s  0.03s   min=0.03s max=0.03s
```

差在那 5.8 秒是 `ensurepip` 在往新环境里塞 pip 本体。我把这一层单独剥出来量了一次：

```text
python -m venv --without-pip : 0.43s  0.42s  0.42s
python -m venv (with pip)    : 5.87s  6.06s  6.01s
```

剥掉 pip，venv 自己只花 0.42 秒——和 uv 的 0.03 秒是同一量级的差。判定标准很简单：`.venv-uv/bin/python -m pip --version` 应该报 `No module named pip`（退出码 1），报这个就算 uv 赢；想补上 pip 就 `uv pip install pip`，实测 4.16 秒，之后 `-m pip --version` 正常。

## 第二步：冷缓存装一次

两个新环境、一份空的缓存，跑同一个包：

```text
pip install (cold cache)     18.62s  18.62s  20.92s   min=18.62s max=20.92s
uv pip install (cold cache)   5.27s   6.17s   5.89s   min=5.27s max=6.17s
```

这一轮两边都是真下载：7 个 wheel，压缩后合计 567,586 字节。pip 慢的那十几秒主要花在逐个解析依赖、再一个个拉下来；uv 是先把整棵树解出来再并行取。

## 第三步：缓存热了再装一次

换两个全新的虚拟环境，缓存留着：

```text
pip install (warm cache)      2.90s   3.15s   3.28s
uv pip install (warm cache)    0.18s   0.18s   0.14s
```

缓存目录的大小也跟着分家：pip 的缓存 759,295 字节 / 42 个文件，uv 的是 2,229,746 字节 / 202 个文件——uv 把解包后的内容也留了一份，所以它占得更多，装的时候省得重新解。

## 第四步：锁文件才是 uv 真正顺手的地方

```bash
uv pip compile req.in -o req.lock.txt
```

解析 7 个包，stderr 上写 `Resolved 7 packages in 7ms`，整条命令 0.41 秒落盘，锁文件 20 行。加上 `--generate-hashes` 再来一次——这回它得挨个把候选 wheel 的哈希抓下来，慢到 6.28 秒，换来 34 行、1,676 字节的锁文件，每个包都带 sha256。

拿到锁文件之后，`uv pip sync` 装完 0.19 秒，`uv pip check` 退出码 0；换一个新环境 `uv pip install -r req.lock.txt` 是 1.58 秒，装的版本和锁文件里写的一模一样（httpx 0.29.0）。

## 一个把我坑了的坑

第一轮脚本我量出 pip 冷装只要 3.87 秒，还带一句 `Requirement already satisfied: idna`。看着像 pip 赢了，其实是假账：这台机器全局设着 `PYTHONPATH`，它把外面的 site-packages 漏进了每一个新 venv，pip 以为 idna、h11、typing_extensions 早就装好了，根本没下载。

现象是"pip 突然变快、还说依赖已满足"，修法是量之前先把这个变量摘干净：`env -u PYTHONPATH python3 -m pip install httpx`。摘掉之后 pip 变回 18 秒上下，那才是它真正的速度。

装依赖这件事我以前凭感觉觉得"差不多"，量完才发现差得挺远；不过 pip 那份也不是白吃——它的缓存更小，`ensurepip` 那 5.8 秒才是它贵的地方，而 uv 用一个不存在的 pip 换来了那 5.8 秒。
