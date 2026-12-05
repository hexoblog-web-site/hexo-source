---
title: 给文章页加一条阅读进度条
date: 2026-12-05 09:20:00
comments: false
---

文章页越写越长之后，读者需要一个「还剩多少」的提示。这篇记录一次很窄的改造：**只加一条 2px 的线**，不引入任何库，不改模板结构，全部逻辑压在一个不到 40 行的脚本里。顺便，这一页本身也是排版样本 —— 下面所有元素都只用 Markdown 写成，没有一个插件标签。

## 一、先把需求收窄

「阅读进度」听起来简单，真动手会有三个岔路：

- 按**滚动距离**算：`scrollY / (scrollHeight - innerHeight)`，最直观，但页面里有图片懒加载时会跳。
- 按**元素可见比例**算：用 `IntersectionObserver` 盯住正文，精度高，但要处理多个观察目标。
- 按**阅读位置**算：以正文容器自身的偏移为准，滚动条在侧栏、目录里的滚动不算数。

第三条最贴近「读文章」这件事，代价是要多读一个 `offsetTop`。我选它。

> 判断标准只有一条：读者滚到文末时，进度必须正好是 100%。用整页高度算，页脚、版权、评论区都会被算进去，滚到底也只有八十几个百分点 —— 那种「永远差一点」的进度条比没有更让人难受。

## 二、写最小可用版本

先不管样式，把计算跑通。核心只有两个数：**文章总高**和**已经滚过多少**。

```js
// 进度条：只读一次 scrollHeight，滚动时只做减法
const bar = document.querySelector('.reading-bar');
const article = document.querySelector('#article-container');

let total = 0;

function measure() {
  total = article.scrollHeight - window.innerHeight;
}

function onScroll() {
  const top = window.scrollY - article.offsetTop;
  const percent = total > 0 ? Math.min(Math.max(top / total, 0), 1) : 0;
  bar.style.transform = `scaleX(${percent})`;
}

measure();
window.addEventListener('scroll', onScroll, { passive: true });
window.addEventListener('resize', measure);
```

有三处是刻意的：

1. `measure()` 只在加载和窗口尺寸变化时跑，滚动回调里**一次布局读取都没有**；
2. 进度值夹在 `0` 和 `1` 之间，`Math.min` 与 `Math.max` 一起用，避免橡皮筋滚动把线拉过头；
3. 动画交给 `transform`，不是 `width` —— 后者每一帧都要重排。

`passive: true` 这一项<mark>一定要加</mark>。少了它，浏览器会认为回调可能调用 `preventDefault()`，于是要等脚本跑完才敢滚动，手机上立刻能感觉出黏。

## 三、样式只有三行是必要的

```css
.reading-bar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 2px;
  transform: scaleX(0);
  transform-origin: 0 50%;   /* 从左边长出来，不是从中间涨开 */
  background: var(--brand);
  z-index: 999;
  will-change: transform;
}
```

`transform-origin` 那一行最容易漏。默认原点是元素中心，`scaleX` 会让线从中间向两头涨，看起来像一条被拉开的橡皮筋。改成 `0 50%` 才是「从左往右读」。

颜色用主题变量 `--brand`，暗色模式会自动切成暖黄，不用维护第二套色值。改样式的时候记得按 <kbd>Ctrl</kbd> + <kbd>F5</kbd> 强刷，主题把 CSS 合并成了一个文件，普通刷新拿到的常常还是旧的那份。

## 四、挂载时机：别在 DOMContentLoaded 里量

第一次实现时我把 `measure()` 放在 `DOMContentLoaded` 里，结果**总高永远偏小**。原因是图片还没解码，`scrollHeight` 只算到了占位高度。

正确的做法是等 `load`，或者给图片补上 `width` / `height` 让浏览器预留位置：

```bash
# 改完先清缓存再生成，增量构建偶尔会留下旧的 CSS
hexo clean && hexo generate
```

再稳一点，可以在 `measure()` 外面包一层 `requestAnimationFrame`，等布局稳定后再读：

```js
requestAnimationFrame(() => {
  measure();
  onScroll();
});
```

## 五、三种方案的实际差别

| 方案 | 读到 100% 的时机 | 图片懒加载影响 | 代码量 |
| --- | --- | --- | --- |
| 整页高度 | 滚到页脚才满 | 会跳 | 最少 |
| 正文容器高度 | 正文末尾正好满 | 小，需重算 | 中 |
| IntersectionObserver | 最后一段进入视口 | 无 | 最多 |

第二列是唯一值得较真的指标。进度条不是装饰，它承诺「你还有多少」，失约一次读者就不再看它了。

## 六、上线前自查

- [x] 首屏加载时进度为 0，不是一条突然弹出来的满格线
- [x] 缩放到 375px 宽仍然贴顶，不被刘海遮住
- [x] 暗色模式下颜色跟着主题变
- [ ] 文章不足一屏时隐藏进度条

最后一项还没做。不足一屏的文章本来就没有「进度」可言，留着一条永远是 0 的线只是噪音。判断条件很简单：`total <= 0` 时给容器加个类，CSS 里 `display: none`。

## 七、看看效果

![](/images/category-banner.jpg)

上图是加上进度条之后的文章页。线细到几乎注意不到，但滚动时眼角能捕捉到它在走 —— 这就够了。它不该抢标题和封面的位置，只负责回答「还剩多少」。

<details>
  <summary>为什么不用现成的库？</summary>

  <p>这类库通常带三样东西：自动注入样式、可配置高度与颜色、以及一套滚动监听管理。前两样这里各三行就够，第三样我只有一个监听器。</p>
  <p>为省三行代码引入一个需要长期跟版本的依赖，不划算。</p>

</details>

---

整个改造没有动模板，没有加钩子，只往主题的 `source/js/` 里放了一个文件、往样式表里加了十行。**主题该做的就是把普通 Markdown 渲染好，功能只是叠加在上面。** 这篇本身也是这么写的：代码块、表格、清单、引用、图片，全部是原生语法。
