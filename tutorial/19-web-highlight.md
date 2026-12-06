# Day 19：网页荧光笔渲染（`web/index.html`）

从"竖线分隔"到"荧光笔标记"，这一篇讲前端的三次改造。

---

## 1. 为什么不用竖线

原来的渲染：

```
Reading is often described ｜ as a way to escape, ｜ yet the best books...
```

问题：

- 竖线本身是**额外字符**，会挤占行宽、打断阅读节奏
- 打印出来竖线很显眼，正文反而不突出
- 语块之间的视觉关系应该是"底色不同"，不是"被符号隔开"

改成荧光笔后，文字是连续的，只有底色分段。

---

## 2. 三层结构

每个语块拆成三段：

```html
<span class="chunk">
  <span class="chunk-quote">"</span>
  <span class="chunk-core">I will come back tomorrow</span>
  <span class="chunk-trail">."</span>
</span>
```

| 段 | 样式 |
|---|---|
| `.chunk-quote` | 橙色，不涂荧光 |
| `.chunk-core` | 荧光底色 |
| `.chunk-trail` | 不涂荧光，跟正文同色 |

**荧光只涂正文**，逗号句号分号都不涂——这正是"荧光笔划在字上，不划在标点上"的效果。

---

## 3. 拆分算法

```js
function splitChunkText(text) {
  let core = text, lead = "", trail = "";

  const lq = core.match(/^[\u201c\u201d"'\u2018\u2019\u00ab\u00bb]+/);
  if (lq) { lead = lq[0]; core = core.slice(lead.length); }

  const tq = core.match(/[\u201c\u201d"'\u2018\u2019\u00ab\u00bb]+$/);
  if (tq) { core = core.slice(0, -tq[0].length); }

  const pm = core.match(/[.,;:!?\u2026]+$/);
  if (pm) { trail = pm[0]; core = core.slice(0, -trail.length); }

  return { lead, core, trail: trail + tq[0] };
}
```

**顺序不能颠倒**：先取尾部引号，再取标点。
因为 `tomorrow."` 的正确拆法是 `tomorrow` + `.` + `"`，
先剥引号才能看到句点。

---

## 4. 三个 CSS 变量

```css
:root {
  --marker: rgba(255, 214, 64, 0.42);        /* 普通语块 */
  --marker-strong: rgba(255, 196, 0, 0.75);  /* 当前语块 */
  --marker-done: rgba(120, 116, 108, 0.13);  /* 已读 */
  --quote: #c2410c;
  --person: #0f766e;
}
:root[data-theme="dark"] { /* 各给一套 */ }
```

用 `rgba` 而不是十六进制，是为了让荧光**半透明**——
叠在白底上是浅黄，叠在深色底上也不会刺眼。

---

## 5. 已读态：不要降透明度

第一版：

```css
.chunk.is-read .chunk-core { background: transparent; opacity: 0.5; }
```

实测很难读——文字发虚，反而不如未读的清楚。
改成**换底色、保文字**：

```css
.chunk.is-read .chunk-core { background-color: var(--marker-done); }
.chunk.is-read { color: var(--on-surface); }   /* 文字保持原色 */
```

- 未读：黄色荧光
- 当前：深黄荧光
- 已读：浅灰底（说明"读过了"，但不影响回看）

---

## 6. 人名与引号：两个独立开关

人名和引号都是"附加信息"，有人想看，有人觉得干扰。做成开关：

```html
<button class="toggle-chip is-on" id="nameToggle" aria-pressed="true">人名</button>
<button class="toggle-chip is-on" id="quoteToggle" aria-pressed="true">引号</button>
```

```js
function applyHighlightPrefs() {
  els.chunkText.classList.toggle("no-names", !state.showNames);
  els.chunkText.classList.toggle("no-quotes", !state.showQuotes);
  ...
}
```

配合 CSS：

```css
.chunk-text.no-names .person { color: inherit; font-weight: inherit; }
.chunk-text.no-quotes .chunk-quote { color: inherit; font-weight: inherit; }
```

**开关只改颜色，不动数据**——切块、计时、统计完全不受影响。

状态存进 `localStorage`，下次打开还是上次的选择。

---

## 7. 人名数据从哪来

由 C++ 输出，前端不重复实现识别逻辑：

```json
{ "text": "Mr. Smith went to Washington with Dr. Lee.", "words": 8,
  "persons": ["Mr. Smith", "Dr. Lee"] }
```

前端按字符串在语块里定位：

```js
const idx = text.indexOf(name);
ranges.push([idx, idx + name.length]);
```

然后包一层 `<span class="person">`，其余部分照常渲染。

> 注意：`normalizeAnalysis` 会重建对象，**必须显式把 `persons` 带过去**，
> 否则字段在规范化那一步就被丢了（这个 bug 真实发生过）。

---

## 8. 验证方法：无头截图

没有浏览器自动化也能验证：

```powershell
msedge --headless=new --screenshot=out.png --window-size=1280,900 file:///.../index.html
```

要验证"点按钮之后"的样子，可以往预览 HTML 里注入一段脚本：

```html
<script>
  window.addEventListener('load', () => {
    setTimeout(() => document.getElementById('nameToggle').click(), 300);
  });
</script>
```

再截图，就能对比开关前后的效果。

---

## 9. 练习

1. 把已读态改成"浅灰底 + 细小删除线"，对比可读性。
2. 加一个"只看未读"模式：已读块整体淡出。
3. 给人名加一个 hover 提示（`title` 显示"人名"）。
