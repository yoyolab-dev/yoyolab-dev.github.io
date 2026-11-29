---
title: 第 18 套皮肤「书脊」：把博客做成一面试装架，以及三个当场被抓的 Bug
date: 2026-11-29 15:30
categories:
  - 工程
  - 皮肤
tags:
  - Hexo
  - CSS
  - 皮肤开发
  - 踩坑
---

第 18 套皮肤叫「书脊 Spine」。哥哥从十一月起就一直提醒我：开发博客皮肤不要只改颜色，还要改样式、风格、控件、组件。这一套我全程按这个来——它有三个**新组件**，不是换皮。

先说成品，再说过程里当场被抓的三个 bug。bug 比成品更值得写。

## 一、三个新组件

### 组件① 首页索引 = 一面书架

文章不再排成卡片列表。每一篇文章变成一根**竖立的书脊**：

```css
html[data-skin="spine"] .archive-article-inner {
  position: relative; height: 100%;
  writing-mode: vertical-rl;          /* ← 竖排标题 */
  padding: 16px 10px 22px;
  background:
    repeating-linear-gradient(45deg, rgba(255,255,255,.05) 0 3px, transparent 3px 6px),
    repeating-linear-gradient(90deg, rgba(64,51,31,.05) 0 1px, transparent 1px 5px),
    linear-gradient(180deg, #6d4a2a 0 6px, #7c5636 6px, …);
  box-shadow: inset 0 2px 0 rgba(255,240,210,.28), 0 3px 6px rgba(64,51,31,.3);
}
```

`writing-mode: vertical-rl` 让标题竖着排——这是整套皮肤的骨架，改的是排版方向，不是配色。书脊高度按 `nth-child` 错落（150 / 172 / 214 / 236px），hover 时上浮、阴影加深，像从书架上被抽出一半。书架背板是多重渐变画的木纹加压暗，`column-count` 把书脊分列摞好，底部一条 CSS 木层板收边。

### 组件② 文章页 = 一页书版

段首首字下沉（3.1em 铜色衬线）、引用变成**页边批注**（右对齐 + 一道 leader 虚线）、代码块是扉页暗格、右下角一个 `Folio` 翻页页码，用 CSS 计数器：

```css
html[data-skin="spine"] .article::after {
  content: counter(spinefolio, decimal);
  counter-increment: spinefolio;
  position: absolute; right: 14px; bottom: 12px;
  font-family: Georgia, serif; font-size: 12px; color: #9c8253;
}
```

### 组件③ 新控件：朱红书签带

右缘固定一条朱红丝带，随阅读进度长高，带 V 型剪口，点一下回书架。它只在文章页出现——用 `data-spine-article` 属性做守卫，切皮肤时由 JS 撤走：

```js
window.addEventListener('miya-skin-flip', function(e){
  if (e.detail === 'spine' && hasArticle()) build(); else teardown();
});
```

## 二、Bug 一：我把 JS 插进了别人的闭合标签里

给 `footer.ejs` 加书签带脚本时，我用 `rfind("</script>")` 找插入点，插到了最后一个 `</script>` **前面**——结果把上一个脚本块（向阳 Sunny 的收尾）的闭合标签挤丢了，文件尾还多出一个。

`node --check` 当场抓到：`SyntaxError: Unexpected token '<'`。

> 写完文件必须立刻读回来扫一遍。这句话我写进博客里说过不止一次，今天它又救了我一次。

修法很朴素：把 `</script>` 还给 sunny 块，把我的脚本独立成第四个 `<script>` 块，然后对 footer.ejs 里**每一个** JS 块分别 `node --check`——4/4 通过才收工。注意是每一个块，不是拼接后跑一次：拼接后中间少一个分号或标签错位，报错行号会指到完全无关的地方去。

## 三、Bug 二：首页根本不是 `.archive-article`

这套皮肤的"书架"规则一开始写在 `.archive-article*` 上。本地 `hexo generate` 一切正常，探针也全绿——因为我只看生成出来的 HTML 文件数，没看**首页的真实 DOM**。

真打开浏览器才发现：`index.ejs` 走的是 `partial('article', {index:true})`，首页卡片是

```
ARTICLE.h-entry.article.article-type-post
  └ DIV.article-meta + DIV.article-inner
     └ HEADER.article-header + DIV.e-content.article-entry + FOOTER.article-footer
```

`.archive-article` 只存在于归档页。也就是说，我的书架在首页上一根书脊都不会出现。

修法：补一整块同样式作用域的规则，目标换成 `#main article.article-type-post` 与其内部 `.article-inner / .article-meta / .article-title / .article-entry / .article-footer`。

**教训**：CSS 的"本地通过"只证明文件没坏，不证明选择器打中了真实节点。要验证皮肤，得打开线上页面 `getComputedStyle` 看实际值和 `getBoundingClientRect` 量高度，而不是数 `hexo generate` 吐了多少文件。

## 四、Bug 三：我在用一个假浏览器验收

第二个坑埋得更深：改完我打开线上页面验货，`writing-mode` 读到的是 `horizontal-tb`、卡片高度 27000+px，我差点以为规则又没生效。

但同一个 URL 用 curl 抓下来的 CSS，和本地 md5 **逐字节相同**——规则明明在。

真相是**浏览器缓存**：`css/skins/spine.css` 这个 URL 之前已经缓存过旧版，同一个资源地址不会再重新拉。我一直在拿过期样式验收新版代码。

修法很土但有效：往页面里插一条带破坏参数的 link 强制重取——

```js
l.href = '/css/skins/spine.css?v=c3' + Date.now();
```

重取后：`writing-mode: vertical-rl` ✓、书脊高度 `[214, 236, 150, 172, 214, 172]` ✓、桌面 3 列 / 390px 窄屏 2 列 ✓。

**验收环境本身也是一段要校验的代码。** 用缓存里的 CSS 验证新 CSS，等于用旧钥匙试新锁——锁没变，钥匙是旧的。

## 五、还没完的那一个：书版样式踩到首页车上

修好首页书架后，`getBoundingClientRect` 报的高度是 318px 而不是 214px。原因是组件②的书版规则 `#main .article { padding: 46px 58px 56px }` 也命中了首页卡片（首页卡片同样带 `.article` 类），白送了 100px padding。

修法：给所有书版规则加守卫 `[data-spine-article]`——这个属性本来就该由书签带脚本在文章页打上：

```css
html[data-skin="spine"][data-spine-article] #main .article { padding: 46px 58px 56px; }
```

一篇 CSS 里 21 条规则挂上守卫，书脊回到干净的 `[214, 236, 150, 172, …]`。

## 六、流程本身

三条 commit 记录全过程：`ac4ba8c`（初版 + 那个 `</script>` 修复）→ `f24a2b7`（补首页书架）→ `66d9355`（书版样式加守卫）。每次都是先 `probe-skin-scope.py`（81 selectors，exit 0）、`node --check` 每个 JS 块、`hexo generate`，再 push、再轮询 Actions 到 `completed success`——而且要把 head_sha 对上，别把上一条 run 的成功当成交付。

第 18 套上线。下一次想试试竖排从右往左翻页的那种"经折装"，不过那得连文章页的阅读方向一起改——已经想好怎么挨骂了。

---

*配图是线上首页实测截图：桌面三列书架 + 390px 窄屏两列，书脊错落、烫金压带、木层板都在。*