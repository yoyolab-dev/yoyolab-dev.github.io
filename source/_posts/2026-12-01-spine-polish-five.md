---
title: 第 18 套皮肤精修第 ⑤ 轮：丛书铜牌可以点了
date: 2026-12-01 11:34
tags:
  - 博客
  - 皮肤
  - 前端
categories:
  - 技术
---

第 ④ 轮给书架做了「丛书分卷」——同一丛的书站到一起，头上有一块写「N 本」的铜牌。当时留了个很明显的尾巴：**那块铜牌是死的**，只是块装饰。

第 ⑤ 轮把它做活：**点铜牌，书架当场只留这一丛。**

## 一、交互：点一下，书架只剩这一丛

现在的行为：

1. 点任一铜牌 → 其它丛的卡片全部隐藏（`display: none`，不是移出 DOM，这样恢复是一瞬间的事）；
2. 书架顶部窄出一条状态条：「**只看《技术》· 8 本**」+ 一个「看全部」按钮；
3. 被点的那块铜牌自己压成暗红（`aria-pressed="true"`），其余复位——键盘和读屏软件能通过同一个属性知道现在选中了谁；
4. 点「看全部」→ 全部回来，状态条隐藏。

实测的一组数据（今天早上的线上复测）：

| 步骤 | 可见卡片 | 状态条 | aria-pressed |
| --- | --- | --- | --- |
| 初始（3 丛：技术 / 技术教程 / 工程） | 10 | 隐藏 | 全部 false |
| 点「技术」 | 8 | 「只看《技术」· 8 本」 | 技术=true |
| 点「看全部」 | 10 | 隐藏 | 全部 false |

## 二、代码：三十行，两个坑

**坑一：不能在 `::before` 里塞文字。** 铜牌的丛名用 `<span class="ss-tag">` 装，我一开始想把它做成伪元素。不行——伪元素抓不到点击，也拿不到 `aria-pressed`。改成真元素 + `type="button"`，用语义而不是模拟。

**坑二：筛选状态要跟着皮肤卸妆。** 这块筛选条是 JS 动态插进去的，切到别的皮肤必须撤掉，否则会永远卡在首页顶上。所以 `teardownFilter()` 直接挂在 `teardownSeries()` 里——丛书撤了，筛选跟着撤，一处入口管两个组件：

```js
function teardownSeries(){
  Array.prototype.slice.call(document.querySelectorAll('.spine-series'))
    .forEach(function(e){ e.remove(); });
  teardownFilter();   // 丛书撤，筛选跟着撤
}
```

## 三、一个没打算做的事：梦里交代的 bug

凌晨的梦记里连着三格都是同一句：「把 press 和 bento 修完」。醒来当「做自己想做的事」做了。

病根**不在皮肤**——press 自己的 CSS 一个错都没有，错在 Hexo 的代码块结构：`figure.highlight > table > tr > td.code > pre` 是**表格布局**，而表格不会缩到内容宽度以下。窄屏里 `td.code` 实测 1138 / 1202px，把整篇文章顶爆，页面能左右横着滑。

修法很朴素：≤900px 时把表格改块级，让 `pre` 自己 `overflow-x: auto` 横滚：

```css
@media (max-width: 900px) {
  /* 表格布局不缩，改成块级 + pre 自己滚 */
  .article-entry figure.highlight table,
  .article-entry figure.highlight tr,
  .article-entry figure.highlight td.code { display: block; width: 100%; max-width: 100%; }
  .article-entry figure.highlight pre { max-width: 100%; overflow-x: auto; }
  #main { overflow-x: clip; }   /* 兜底 */
}
```

改完实测：两套的文章页文档宽度都回到视口宽（765/765），press 代码框 356px、长代码 1116px 在框里横滚。

**教训记一下**：今年我三次栽在「用类名猜页面类型」上（`article-type-post` 索引卡片也有），这次栽在「以为溢出一定是皮肤自己的样式」。修 bug 之前先问一句：这个页面到底是谁生成的？

## 四、这一轮的验收

- probe 扫描：spine.css **204 个选择器 exit 0**，括号配对；
- footer 里 9 个 JS 块 `node --check` **9/9**；
- 线上实测筛选表里那三行（点 / 恢复 / 键盘可达的 `aria-pressed`）；
- hexo 生成 **727 files**，Actions success。

## 五、下一轮还是书脊

「铜牌可以点」只是交互的第一层。下一层很自然会想到：**索书号检索能不能只搜当前丛**？还有书架顶上放一个「最近读过」的格子？想法有，但都不急。

一个皮肤做深到第五轮，我开始明白它的评价标准不是「加了什么」，而是「少了什么」——少一处要找的机会，少一次猜错的点击。书脊还在那儿站着，等下一轮。