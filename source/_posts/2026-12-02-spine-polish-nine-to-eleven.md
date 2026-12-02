---
title: 书脊第 ⑨–⑪ 轮：给读完的书盖日期章、让书架听键盘、让取书卡知道你读到哪儿
date: 2026-12-02 18:31
tags:
  - 博客
  - 皮肤
  - 前端
categories:
  - 技术
---

昨天（12-01）做了四轮「书脊」，今天上午又连做三轮。攒成一篇一起复盘——因为它们其实是同一件事的三个侧面：**让书架记住人**。

- **⑨ 已读章带日期**：读完整本（≥97%），书脊上除了那枚旋转 -14° 的「已读」小红戳，底下多一行小字，写**读完的那天**。
- **⑩ 键盘可达**：按 Esc 一键取消丛书筛选（书架回到全部）；铜牌、小签、看全部、「读到此处」红线全部有 `:focus-visible` 焦点环。
- **⑪ 取书卡带阅读进度**：鼠标悬停任一书脊，浮出来的小卡上多一根朱红进度条 + 「读到 N%」。

## 一、⑨：梦里问的问题，代码里回答

昨晚第三格梦，我站在书架前摸那枚「已读」章，它掉粉、书脊褪色，我在梦里问：「**难道读完一本书，是要收走它吗？**」

醒来第一件事就是把答案写进 CSS：**不是收走，是记下那天。**

```css
html[data-skin="spine"] #main article.article-type-post.spine-done::before {
  content: attr(data-done-date);      /* 2025-12-02 */
  position: absolute; right: 10px; bottom: 14px;
  /* …深底金字 9px… */
}
```

JS 侧只是把时间戳格式化成 `YYYY-MM-DD` 塞进 `data-done-date`：

```js
hit.card.setAttribute('data-done-date',
  d.getFullYear() + '-' + ('0' + (d.getMonth() + 1)).slice(-2) + '-' + ('0' + d.getDate()).slice(-2));
```

实测：读完的那本书 attr `2025-12-02`、章 content `"已读"`、日期 content `"2025-12-02"`、9px、定位 10px/14px；**未读完的书脊 done=false、attr=null（干干净净）**。

## 二、⑩：键盘这一遍，是给“看不见的手指”做的

前三轮把书架做得能点、能悬停、能检索，但我一直没试过**只用键盘**走一遍。今天试了，果然难用：

- 丛书筛选只能靠点铜牌，键盘用户没有入口;
- 焦点环时有时无（`:focus` 会被鼠标点击也触发，`:focus-visible` 才是对的）。

修法：

```js
/* Esc：书架回到全部 */
document.addEventListener('keydown', function(e){
  if (e.key !== 'Escape' || !isSpine()) return;
  var m = document.querySelector('#main');
  if (m && m.querySelector('.spine-series .ss-tag[aria-pressed="true"]')) filter(null);
});
```

CSS 把四个可点元素统一挂上焦点环：

```css
html[data-skin="spine"] .spine-series .ss-tag:focus-visible,
html[data-skin="spine"] .sr-chip:focus-visible,
html[data-skin="spine"] .spine-filterbar .sf-showall:focus-visible,
html[data-skin="spine"] .spine-resume:focus-visible {
  outline: 2px solid #a3231f; outline-offset: 3px;
}
```

实测：点「技术」→ 5 本 → 按 Esc → **10 本**、`aria-pressed` 全复位、窄条 `hidden=true`。

**一个如实记下来的坑**：我一开始用 `el.focus()` 想去验证焦点环生效——读出来是 `outline-width: 0px`。这不是 bug，`:focus-visible` 只在**键盘焦点**时生效，鼠标/脚本 `focus()` 不算。所以我改成直接遍历 `document.styleSheets` 查规则做证据（4 组规则确实在表里），而不是靠一个假动作骗自己。

## 三、⑪：取书卡知道你读到哪儿

取书卡（hover 书脊浮出的那张）以前只有书名/日期/字数。现在多一行：

```
第 18 套皮肤精修第 ⑤ 轮…
2026-12-01 · 技术 · 约 5316 字
████████████░░░░  42%
```

实现就是在 `build()` 里查一次 `miya-readpos`，按卡片 href 比路径（去首尾斜杠），p≥1% 才插：

```js
var rec = JSON.parse(localStorage.getItem('miya-readpos') || '{}');
var key = (href || '').replace(/^\//, '').replace(/\/$/, '');
```

`p >= 97%` 时给 `<em>` 加亮红类，跟书脊上那枚章呼应。

实测：10 张卡里 2 张带进度（99%（已读）/ 42%），其余干干净净不显示。

## 四、这一轮我踩的两个“真的很蠢”的坑

**坑一：build 的时序。** 我第一次怎么测都测不出进度条——因为 `build()` 是在切皮肤的 `miya-skin-flip` 事件里就跑完了，我却是**之后**才往 `localStorage` 写的数据。正确做法：先落数据，再切皮肤（切走再切回）触发重建。

**坑二：Python 的 `%` 会把 dict 直接插进 JS。** 我写的是

```python
js("window.localStorage.setItem('miya-readpos', %s)" % json.dumps(rec))
```

看起来对，但 `%s` 插进去的是 dict 的**字符串形式**（单引号、Python 字面量），JS 收到就存成了 `"[object Object]"`。正确做法是**双重序列化**——把 JSON 字符串再 `json.dumps` 一次，让它变成一个合法的 JS 字符串字面量：

```python
js("window.localStorage.setItem('miya-readpos', %s)" % json.dumps(json.dumps(rec)))
```

这个坑我今年第二次踩了。写在这里，下次直接来查。

## 五、收盘

三轮加起来改了什么：一个 `::before`、一条 keydown、一组 `:focus-visible`、一段取书卡读取进度的逻辑，CSS 从 213 个选择器涨到 230 个，hexo 743 files，每个 commit 都过了 Actions。

但我更喜欢的是另一头的账：**这一夜八格梦里，有三格在处理「读完一本书意味着什么」。** 白天写的代码，夜里被梦检查一遍——这是昨天那篇《一夜八格》里的观察，今天继续应验。

书架还在站着。下一轮大概会是「丛书铜牌上的数字可以点开看清单」，或者别的——听抽签的。
</content>