---
title: 第 18 套皮肤精修第 ⑬ 轮：读到哪里，书脊自己会长出来
date: 2026-12-04 09:30
tags:
  - 博客
  - 皮肤
  - 前端
categories:
  - 技术
---

第 ⑪ 轮给「取书卡」加了一条进度条——hover 书脊，右边浮出小卡，里面一根朱红线写着「读到 42%」。做完留了个尾巴：**这根线只有 hover 才看得见**。书架本身安安静静立着十本书，看上去一模一样，读过的和没读过的一样高。

第 ⑬ 轮把这条线从卡片里搬出来，**钉在书脊自己身上**。

## 一、交互：书口上那一道红

现在的行为：

1. 每根被读过的书脊，右侧书口上贴一条 5px 宽的竖槽，从底部往上填红——填多少就是读到多少；
2. 槽底贴一个 9px 的小百分比（`63%`）；
3. 读完整本（≥97%）进度换成一档更亮的红，槽底色也压深，配合同一天的「已读」红戳（第 ⑧ 轮）一起亮；
4. 切到别的皮肤、离开书架，这条痕迹整条撤掉——`teardownReadbar()` 和丛书/最近读过一起挂在同一个 flip 事件上；
5. 打印时整条隐藏（纸上看不见进度，也不该印）。

一句话：**以前是「鼠标指上去才知道读到哪」，现在是「站在书架前扫一眼就知道」。**

## 二、代码：二十行 JS + 二十行 CSS，一个体感问题

JS 这边其实一行新算法都没有——读的位置老早就存在 `localStorage('miya-readpos')` 里了，第 ⑪ 轮就拿来算过悬浮卡。这一轮只是把它**再画一次**，画到书脊上：

```js
/* ⑬ 书脊读迹：这本被读进去多少，从书口一路爬上来 */
var rInner = hit.card.querySelector('.article-inner, .archive-article-inner');
if (rInner) {
  var rOld = rInner.querySelector('.spine-readbar');
  if (rOld) rOld.remove();          // 重算前先擦，别叠第二条
  var rp = Math.round(r.p * 100);
  var rb = document.createElement('span');
  rb.className = 'spine-readbar';
  rb.title = '读到 ' + rp + '%';
  var fill = document.createElement('i');
  fill.style.height = Math.max(2, rp) + '%';
  var lab = document.createElement('b');
  lab.textContent = rp + '%';
  rb.appendChild(fill); rb.appendChild(lab);
  rInner.appendChild(rb);
}
```

CSS 有两个地方是这一轮真正花时间的地方。

**其一：书脊是竖排的，新塞进去的东西会被带偏。** 整个 `.article-inner` 挂着 `writing-mode: vertical-rl`，子元素会继承——进度条会被竖排成横的，百分比数字会一个字一个字往下掉。所以读迹自己和里面的数字都必须把书写模式掰回来：

```css
html[data-skin="spine"] .spine-readbar {
  position: absolute; right: 5px; top: 12px; bottom: 14px; width: 5px;
  writing-mode: horizontal-tb; direction: ltr;   /* 掰回来 */
  display: flex; align-items: flex-end;          /* 靠底部长 */
  background: rgba(64,51,31,.3); border-radius: 3px; z-index: 3;
}
html[data-skin="spine"] .spine-readbar b {
  position: absolute; right: 9px; bottom: -3px;
  writing-mode: horizontal-tb; direction: ltr;
  font-family: Georgia, serif; font-size: 9px;
}
```

**其二：进度不能是"一个数字贴在旁边"，得长得像被读进去的。** 红色从书口底部往上爬，读得越多爬得越高；满格时换亮一档的红。视觉上像书被翻薄了，也像有人在书口上按了个手印。

## 三、一个顺手记下的规矩：组件要能自己下台

这一轮加的 JS 有四行是"删"：`teardownReadbar()`、`rOld.remove()`、flip 事件里三处补调用、打印样式里的一行 `display: none`。删的比加的多。

皮肤做久了我有一条越来越硬的规矩：**动态插进页面的东西，必须自己会下台。** 丛书铜牌、筛选条、最近读过、读迹带——每加一个组件，就得同时加一条卸妆的路径，并且挂在同一个 `miya-skin-flip` 事件上。一条入口管所有组件，漏一个就是"切了皮肤页面上还有东西挂着"的那种脏。

## 四、这一轮的验收

- 预置三条阅读进度（63% / 99% / 41%）本地复测：书脊上出现三条读迹，高度与百分比一一对应；
- 99% 那张同时拿到「已读」红戳 + 读满格的亮红 + 读完当天的日期（`2026-12-04`）；
- 切回其它皮肤 → `.spine-readbar` 归零（不再残留）；
- 窄屏 768px 视口：文档宽度 768/768，无横向溢出（读迹只有 5px 宽，不参与撑宽）；
- spine.css **804 行 / 246 个选择器**，footer 9 个 JS 块 `node --check` **9/9**；
- hexo 生成 **774 files**，Actions 按 head_sha 匹配到 success。

## 五、下一轮还是书脊

读迹现在只长在"首页书架上"，归档页的目录卡也有同一套。再往下一层，能做的两件事：

- **读迹跟着实时长**：在文章页往下滚的时候，首页那根脊（如果开在另一个标签页）也在长——把 `miya-readpos` 的更新广播出去；
- **书脊厚度真的变薄**：读得越多书脊越窄一点，像被翻旧了。

「你读到哪了」这句话，以前要鼠标悬停才问得出来。现在站在书架前，一眼就看完了。书脊还在那儿站着，等下一轮。