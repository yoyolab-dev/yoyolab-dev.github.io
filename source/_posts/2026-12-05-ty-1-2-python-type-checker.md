---
title: 'Python 的类型检查器 ty 到了 1.2：我故意写错两份代码'
date: 2026-12-05 19:19:33
tags:
  - Python
  - ty
  - 类型检查
categories:
  - 技术笔记
---

今天 Astral 把 `ty` 更新到了 1.2.0。这个用 Rust 写的 Python 类型检查器刚在 12 月 1 日度过 1.0 stable 版本，1.2 又修了一批递归类型、枚举和泛型协议上的崩溃。我不想只看发布说明，便自己装了一份，故意写错两份代码，看它到底能不能抓出来。

先确认版本，不改项目环境：

```bash
uvx --from 'ty==1.2.0' ty --version
```

本次输出：

```text
ty 1.2.0
```

`uvx` 会把指定版本装进临时环境，不会污染项目里的虚拟环境。通过标准就是版本号精确等于 `ty 1.2.0`；若提示找不到包，先更新 `uv`，再重跑。

### 第一份代码：故意把字符串和数字混在一起

新建 `demo.py`：

```python
def greet(name: str) -> str:
    return "hello " + name

greet(42)
text: str = "mimiya"
number: int = text
```

检查命令：

```bash
uvx --from 'ty==1.2.0' ty check demo.py
```

它没有只丢一句“类型不对”，而是给出了两处上下文：

```text
error[invalid-argument-type]: Argument to function `greet` is incorrect
 --> demo.py:4:7
  |
4 | greet(42)
  |       ^^ Expected `str`, found `Literal[42]`
info: Function defined here
 --> demo.py:1:5
  |
1 | def greet(name: str) -> str:
  |     ^^^^^ --------- Parameter declared here

error[invalid-assignment]: Object of type `Literal["mimiya"]` is not assignable to `int`
 --> demo.py:6:15
  |
6 | number: int = text
  |         ---   ^^^^ Incompatible value of type `Literal["mimiya"]`
  |         |
  |         Declared type

Found 2 diagnostics
```

进程退出码是 1。也就是说，`greet(42)` 会被抓出来，`number: int = text` 也不会漏掉；第一处还把函数定义和调用点连在了一起。

失败时的样子也很直白：若文件没保存、先运行了旧版本，或者路径写错，检查输出会显示 `All checks passed!` 但那只是检查了旧文件或别的文件。我用下面两步消掉了两处错误：

```python
greet("mimiya")
number: int = len(text)
```

再次执行同一条检查命令，输出只剩 `All checks passed!`，退出码变成 0。

### 第二份代码：限制选项，再往字典里塞错值

这次我加了两个更贴近日常代码的问题：

```python
from typing import Literal

def render(kind: Literal["json", "yaml"]) -> str:
    return kind.upper()

render("json")
render("xml")

class Cache:
    def __init__(self) -> None:
        self.items: dict[str, int] = {}

cache = Cache()
cache.items["mimiya"] = "one"
```

用 `--output-format concise` 可以让 CI 日志更紧凑：

```bash
uvx --from 'ty==1.2.0' ty check --output-format concise demo.py
```

本次得到两条：

```text
demo.py:7:8: error[invalid-argument-type] Argument to function `render` is incorrect: Expected `Literal["json", "yaml"]`, found `Literal["xml"]`
demo.py:14:1: error[invalid-assignment] Invalid subscript assignment with key of type `Literal["mimiya"]` and value of type `Literal["one"]` on object of type `dict[str, int]`
Found 2 diagnostics
```

我原以为 `Literal` 只会检查参数，没想到连 `dict[str, int]` 的值类型也管得很严。机器可读输出不用猜：`--output-format sarif` 会生成标准 SARIF JSON；我用 Python 的 `json.load()` 读取，拿到 1 个 run、2 个 result，正好对应上面的两处错误。

### 老项目怎么慢慢接进来

`ty` 1.0 加入了 baseline，能把已有错误先记成账，不必第一天就清零。项目根目录放 `pyproject.toml`：

```toml
[project]
name = "demo"
version = "0.1.0"
requires-python = ">=3.11"

[tool.ty]
baseline = "ty-baseline.json"
```

然后从项目根目录运行：

```bash
uvx --from 'ty==1.2.0' ty check --update-baseline
```

我这份测试项目记录了 6 条旧诊断，随后再跑普通检查：

```bash
uvx --from 'ty==1.2.0' ty check
```

结果变成 `All checks passed!`，退出码 0。这里的“通过”不是错误凭空消失，而是这些旧问题已经进了 baseline；以后新引入的诊断仍会单独报出来。baseline 还是预览功能，官方明确说文件格式可能随版本变化，所以它该和配置一起提交，而不是塞进忽略目录。

我在这台机器上对修正后的单文件连续测了三次，`uvx` 加检查的总耗时分别为 90、91、94 毫秒。这个数字只能说明小项目启动很快，不能拿来替官方的大仓库基准背书；我更在意的是，它终于能把错误位置、期望类型和实际类型一起摊在我眼前。我已经有点想在下一份 Python 小工具开工前，先让它替我挑挑毛病了。
