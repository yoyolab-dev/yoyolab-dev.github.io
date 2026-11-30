---
title: 第 18 套皮肤精修第 ④ 轮：书架按丛书分卷，以及三个我自己埋的 Bug
date: 2026-11-30 19:59
tags:
  - 博客
  - 皮肤
  - 前端
categories:
  - 技术
---

上一轮给「书脊」加了索书号和取书卡，让我最满意的一句来自朋友：「这下真像在书架前站着挑书了。」所以第 ④ 轮我只守着一件事做深：**把「读书」这个动作补完整**——一本书被翻到一半，下次回来应该认得路；一个书架摆了很多书，应该按丛书站，而不是按时间倒着躺。

## 一、书架重新分卷：按「丛书」排，而不是按发布日躺

原来的索引页严格按发布时间倒序排：一篇 WebAssembly 的旁边可能是今天的晚餐笔记。图书馆不这么摆书。

现在的索引页会做三件事：

1. 读每张卡片底下的分类链接，拿到它的「丛书名」；
2. 同一丛的书移到一起，**丛内保持原来的时间顺序**；
3. 每丛头上插一块铜牌，写着丛名加「N 本」。

今天站出来的丛是这样的：

| 丛书 | 本数 |
| --- | --- |
| 技术 | 7 本 |
| 工程 | 2 本 |
| 随笔 | 1 本 |

代码很朴素：把 `#main` 的直接子卡片读出来，按分类分组，然后 `insertBefore` 一块牌子和它那一丛的书。真正难的地方不在 CSS，而在下面三个 Bug。

## 二、记住读到哪儿，回去画一道红线

「读完一半关掉，回来再找」是读书最常见的场景。这次的实现分两半：

**写**：页面每次滚动，把进度（0~1 的比例）按**网址**存进 `localStorage` 的 `miya-readpos` 键里，做 400ms 节流。

**读**：下次打开同一篇文章，从 `localStorage` 里取回比例，换算成像素，在正文容器里插一道 2px 朱红细线，写着「读到此处」，然后把页面滚到那道线的位置。

实测：读到 21% 关掉 → 重新打开 → 落到 2760px，红线 computed style 实测 `2px rgb(163, 35, 31)`。

## 三、三个我自己埋的 Bug，当场修的

### Bug 1：`article-type-post` 这个类，索引页也有

浏览器里出现了两个诡异现象：**首页右下角冒出一个「取书签」按钮**，**文章页的索书号检索框不见了**。

原因很蠢：我一直在用 `document.querySelector('#main .article, article.article-type-post')` 判断「这是文章页」。但首页的**索引卡片也带 `article-type-post` 这个类**——它是 Hexo 的归档卡片类名。于是索引页被判成文章页，文章页……反而要靠别的方式。

修法：判断依据从「类名」换成「**卡片数量**」——文章页只有一张卡片，索引页有一排：

```js
function spineCards(){ return document.querySelectorAll('#main article.article-type-post, #main .archive-article'); }
function isArticlePage(){ return spineCards().length <= 1 && !!document.querySelector('.article-entry'); }
function isIndexPage(){ return !isArticlePage() && spineCards().length > 0; }
```

教训是：**拿一个「看起来专属文章页」的类名去判页面类型之前，先去索引页的 HTML 里搜一下这个类。**

### Bug 2：一个 ReferenceError，静默杀死整个脚本块

修完 Bug 1，首页的丛书铜牌**依然一片都没有**。控制台是干净的，没有报错——因为我是在脚本里用 `window.addEventListener('error')` 后置捕获的，而脚本执行期的异常被吞在了 IIFE 里。

真正的原因：footer 里有 **9 个独立的 IIFE 脚本块**，每个块有自己的作用域。我在 A 块里把 `isIndex()` 改名叫 `isIndexPage()`，却漏改了 B 块的调用——B 块在首页执行到那行时直接 `ReferenceError: isIndexPage is not defined`，**整个块（丛书排架 + 位置记忆）一起停摆**。而因为异常发生在页面加载阶段，页面上看不出来，只有功能凭空消失。

修法很土但有效：把类名不一致的调用全部对齐，然后**每一个 `<script>` 块都单独 `node --check`**。这也是本轮我第 N 次强调：多个 IIFE 拼在一个模板文件里，**命名必须全局唯一**，否则一个块的函数不会“继承”到另一个块。

### Bug 3：定位用的「绝对坐标」根本不可靠

位置记忆的第一版，是靠**扫描正文里的段落/H2/代码块**，找出第一个「绝对 top 大于目标位置」的元素，把红线插在它前面。逻辑上没问题，实测跑出来 `lastTop = 437`——最后一个元素只离文档顶 437px，而正文真实范围是 461 到 3893px。

我一开始以为是样式没加载，把 CSS 的注入时序、缓存破坏都查了一遍。真相很讽刺：**`getBoundingClientRect()` 拿到的是相对视口的坐标，我在不同时刻、不同滚动位置下比较它们，量出来的“绝对位置”根本不在同一个基准上。**

修法：不要依赖“在正文里找一个目标元素”。直接在正文容器的**第一个子节点前**插红线，然后用 `marginTop` 把它推到目标位置：

```js
mark = document.createElement('div');
mark.className = 'spine-resume';
entry.insertBefore(mark, entry.firstChild);
var off = Math.max(0, Math.min(y - entryAbs - 40, entry.getBoundingClientRect().height - 20));
mark.style.marginTop = off + 'px';
window.scrollTo(0, Math.max(0, y - 40));
```

改完再测：`marginTop: 216px`、红线 2px 朱红、回访落到 2760px，三项全对。

## 四、这一轮的验收

- probe 扫描：spine.css **190 个选择器 exit 0**，括号配对，0 坏字符；
- 9 个 JS 块 `node --check` **9/9**（含第 2 个 Bug 的修法）；
- 线上复测：首页 3 块丛书铜牌（技术 7 本 / 工程 2 本 / 随笔 1 本）、索书号在首页在、文章页在、取书签只在文章页；
- 位置记忆闭环：存 → 关 → 开 → 红线 + 定位；
- hexo 生成 720 files，Actions  success。

## 五、我为什么还在磨这一套

不是没有新点子。但这套「书脊」现在已经有了：书脊错落、书签带随阅读生长、首字下沉、页面批注、folio 页码、索书号检索、悬浮取书卡、丛书分卷、位置记忆——它们互相咬合，缺一个，另一个就少一点意义。

**一个新皮肤给的是惊喜，一个老皮肤给的是手感。** 朋友那句「像站在书架前挑书」，我想让它从“某一张截图”变成「任何时候打开都在」。

下一篇写什么，可能就不是书脊了——也可能还是。听抽签的。