---
name: training-ppt-generator
description: |
  生财有术培训PPT生成器。上传培训逐字稿，自动生成深色科技风HTML幻灯片。
  支持领队培训、志愿者培训、教练培训、开船仪式等场景。
  输出单文件HTML，无外部依赖，可直接浏览器打开或部署到GitHub Pages。

  触发场景：
  - "帮我做培训PPT"、"生成幻灯片"
  - "把这个逐字稿做成PPT"
  - "做一个培训用的演示文稿"
  - 用户上传 .txt/.md 培训逐字稿文件
---

# 培训PPT生成器

将培训逐字稿自动转化为深色科技风HTML幻灯片，一键生成，浏览器直接打开。

## 工作流

### Step 1 — 读取逐字稿

用户提供培训逐字稿（txt/md文件或直接粘贴文本）。读取完整内容后，提炼：
1. 培训主题和标题
2. 主要章节划分（通常3-5个大模块）
3. 每个章节的核心要点
4. 关键数据、规则、时间线等结构化信息

### Step 2 — 规划幻灯片结构

根据逐字稿内容，规划每一页slide的类型和内容。先列出大纲让用户确认：

```
第1页：封面（标题 + 副标题 + 日期）
第2页：破冰互动（问题或暖场）
第3页：议程总览（2x2或3列卡片）
第4-6页：章节一（内容页，根据信息类型选组件）
第7-9页：章节二（...）
...
倒数第2页：总结/Q&A
最后一页：结尾（感谢 + 联系方式）
```

**页数建议：** 10-20页为宜，每页信息量不要太密

### Step 3 — 生成HTML文件

用户确认大纲后，生成完整的单文件HTML。遵循以下设计规范。

---

## 设计规范

### 配色方案（CSS变量）

```css
:root {
  --bg-0: #020817;       /* 最深背景 */
  --bg-1: #07162f;       /* 中层背景 */
  --bg-2: #0d2a4f;       /* 浅层背景 */
  --ink: #ecf6ff;        /* 主文字色 */
  --muted: #9cb6cb;      /* 辅助文字 */
  --soft: #6b879f;       /* 最浅文字 */
  --line: rgba(120, 190, 230, 0.16);  /* 边框 */
  --panel: rgba(8, 20, 38, 0.62);     /* 面板背景 */
  --accent: #59d2f4;     /* 主强调色（青蓝） */
  --accent-2: #f1bd67;   /* 次强调色（金色） */
  --accent-3: #2ad4b3;   /* 第三强调色（青绿） */
  --danger: #f26b6b;     /* 警告色 */
  --shadow: 0 24px 60px rgba(0, 0, 0, 0.28);
}
```

### 字体

```css
font-family: 'PingFang SC', 'Noto Sans CJK SC', 'Microsoft YaHei', -apple-system, sans-serif;
```
- h1: 78px, font-weight 900
- h2: 54px, font-weight 900
- 正文: 22px
- 辅助文字: 17px
- 标签: 13px, letter-spacing 0.24em

### 背景效果

每页slide使用多层渐变叠加 + ::before/::after伪元素制造光晕和网格纹理：
- 主背景: `linear-gradient(145deg, rgba(2,8,23,0.96), rgba(7,22,47,0.94), rgba(10,33,64,0.96))`
- ::before: 底部左侧蓝色椭圆光晕 + 右上角青色光晕 + 细线网格
- ::after: 左上角和右下角的微弱光点

### 入场动画

所有内容元素使用CSS animation，在slide变为active时触发：
- `fadeUp`: 从下方30px淡入
- `fadeLeft`: 从左侧40px淡入
- `fadeRight`: 从右侧40px淡入
- `scaleIn`: 从0.9缩放淡入
- `glowPulse`: 发光脉冲（用于时间线圆点）
- 延迟递增：每个子元素递增0.1s

---

## 组件库（11种）

根据内容类型选择合适的组件：

### 1. tag — 章节标签
```html
<div class="tag">CHAPTER 01</div>
```
pill形状，青蓝色描边，用于slide顶部标注当前章节。

### 2. cards + cards-N — N列卡片网格
```html
<div class="cards cards-3">
  <div class="card">
    <div class="card-title">标题</div>
    <div class="card-body">内容描述</div>
  </div>
  <!-- 重复N个 -->
</div>
```
支持 cards-3 / cards-4 / cards-5。毛玻璃卡片，hover上浮效果。
**适用于：** 议程总览、角色介绍、功能列表、阶段概述

### 3. items + item — 列表项
```html
<div class="items">
  <div class="item"><span class="num">1</span><span>列表内容，<strong>加粗关键词</strong></span></div>
  <div class="item"><span class="dot"></span><span>列表内容</span></div>
  <div class="item"><span class="dot gold"></span><span>金色圆点的条目</span></div>
</div>
```
支持编号(.num)和圆点(.dot)两种标记。圆点支持颜色变体：默认青蓝、.gold金色、.red红色、.green绿色。
**适用于：** 注意事项、规则列表、要点罗列

### 4. highlight-box — 高亮引用框
```html
<div class="highlight-box">
  核心金句或重要提醒文字
</div>
```
青蓝色渐变背景 + 描边，居中大字。
**适用于：** 核心观点、金句、重要提醒

### 5. two-col — 双栏布局
```html
<div class="two-col">
  <div>左侧内容</div>
  <div>右侧内容</div>
</div>
```
左右各50%，左侧fadeLeft、右侧fadeRight入场。
**适用于：** 对比展示、图文混排

### 6. feature-grid + feature-card — 编号特征卡片
```html
<div class="feature-grid">
  <div class="feature-card">
    <div class="feature-num">01</div>
    <div class="feature-title">特征标题</div>
    <div class="feature-desc">特征描述</div>
  </div>
</div>
```
**适用于：** 能力模型、核心特征、编号要点

### 7. event-strip + event-card — 时间事件条
```html
<div class="event-strip">
  <div class="event-card">
    <div class="event-date">5/7</div>
    <div class="event-label">启航日</div>
  </div>
</div>
```
横向排列，每个事件一个时间标签。
**适用于：** 关键时间节点、里程碑

### 8. flow + flow-step + flow-arrow — 流程步骤图
```html
<div class="flow">
  <div class="flow-step">
    <div class="step-title">步骤一</div>
    <div class="step-who">负责人/说明</div>
  </div>
  <div class="flow-arrow">→</div>
  <div class="flow-step">
    <div class="step-title">步骤二</div>
    <div class="step-who">负责人/说明</div>
  </div>
</div>
```
横向流程图，步骤间用箭头连接。
**适用于：** 工作流程、审批流程、操作步骤

### 9. calendar — 日历组件
```html
<div class="calendar">
  <div class="calendar-month">
    <span class="month-cn">五月</span>
    <span class="month-en">MAY 2026</span>
  </div>
  <div class="calendar-head">
    <div class="calendar-weekday">一</div>
    <!-- 周二到周日 -->
  </div>
  <div class="calendar-grid">
    <div class="calendar-day empty"></div>
    <div class="calendar-day is-event">
      <div class="calendar-date">7</div>
      <div class="calendar-event">启航日</div>
    </div>
    <div class="calendar-day is-key">
      <div class="calendar-date">22</div>
      <div class="calendar-event">靠岸日</div>
    </div>
  </div>
</div>
```
完整月历视图。.is-event标记活动日（青蓝色），.is-key标记关键日（金色）。
**适用于：** 航海日程、培训计划、时间安排

### 10. staircase + stair-step — 阶梯递进图
用CSS实现的阶梯状布局，每级台阶从左到右递增高度。
**适用于：** 能力进阶、等级递进、成长路径

### 11. panel (.gold/.danger) — 强调面板
```html
<div class="panel gold">
  <div class="panel-title">重要提醒</div>
  <div class="panel-body">面板内容</div>
</div>
```
带边框的强调面板。.gold金色边框用于重要信息，.danger红色边框用于警告。
**适用于：** 红线规则、特别注意事项

---

## 页面结构模板

### HTML骨架
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{培训主题}</title>
<style>
  /* 完整CSS（配色变量 + 通用样式 + 组件样式 + 动画 + 导航） */
</style>
</head>
<body>

<!-- 每一页slide -->
<div class="slide center cover active" aria-hidden="false">
  <div class="content">
    <div class="tag">{标签，如 TRAINING / CEREMONY}</div>
    <h1>{主标题} <span class="accent">{强调词}</span></h1>
    <div class="subtitle">{副标题/日期/描述}</div>
  </div>
</div>

<div class="slide" aria-hidden="true">
  <div class="content">
    <div class="tag">CHAPTER 01</div>
    <h2>{章节标题}</h2>
    <!-- 选择合适的组件 -->
  </div>
</div>

<!-- 更多slide... -->

<!-- 导航控件 -->
<div class="page-ind">1 / N</div>
<div class="nav-controls">
  <button class="nav-btn" data-nav="prev" disabled>‹</button>
  <span class="nav-hint">← →</span>
  <button class="nav-btn" data-nav="next">›</button>
</div>
<div style="position:fixed;bottom:0;left:0;width:0;height:3px;background:linear-gradient(90deg,var(--accent),var(--accent-2));z-index:120;transition:width .4s ease" id="progress-bar"></div>

<script>
// 导航JS（见下方）
</script>
</body>
</html>
```

### 导航JS（固定代码，直接复制）
```javascript
const slides = document.querySelectorAll('.slide');
const pageInd = document.querySelector('.page-ind');
const progressBar = document.getElementById('progress-bar');
const prevBtn = document.querySelector('[data-nav="prev"]');
const nextBtn = document.querySelector('[data-nav="next"]');
let cur = 0;
let transitioning = false;

function setSlideState(i) {
  slides.forEach((slide, idx) => {
    slide.classList.toggle('active', idx === i);
    slide.setAttribute('aria-hidden', String(idx !== i));
  });
  pageInd.textContent = (i + 1) + ' / ' + slides.length;
  progressBar.style.width = ((i) / (slides.length - 1)) * 100 + '%';
  prevBtn.disabled = i === 0;
  nextBtn.disabled = i === slides.length - 1;
}

function resetAnimations(slide) {
  slide.querySelectorAll('.tag, h1, h2, .subtitle, .highlight-box, .item, .card, .cards, .timeline, .flow, .flow-step, .flow-arrow, .two-col > *').forEach(el => {
    el.style.animation = 'none';
    el.offsetHeight;
    el.style.animation = '';
  });
}

function go(i, updateHash = true) {
  const next = Math.max(0, Math.min(i, slides.length - 1));
  if (next === cur || transitioning) return;
  transitioning = true;
  const oldSlide = slides[cur];
  const newSlide = slides[next];
  resetAnimations(newSlide);
  oldSlide.style.opacity = '0';
  setTimeout(() => {
    oldSlide.classList.remove('active');
    oldSlide.style.opacity = '';
    cur = next;
    newSlide.classList.add('active');
    setSlideState(cur);
    if (updateHash) history.replaceState(null, '', '#s' + (cur + 1));
    transitioning = false;
  }, 350);
}

function goFromHash() {
  const match = window.location.hash.match(/^#s(\d+)$/);
  if (!match) return;
  const target = Number(match[1]) - 1;
  if (Number.isInteger(target) && target >= 0 && target < slides.length) {
    cur = target;
    setSlideState(cur);
  }
}

document.addEventListener('keydown', e => {
  if (e.key === 'ArrowRight' || e.key === 'ArrowDown' || e.key === ' ') { e.preventDefault(); go(cur+1); }
  if (e.key === 'ArrowLeft' || e.key === 'ArrowUp') { e.preventDefault(); go(cur-1); }
  if (e.key === 'Home') { e.preventDefault(); go(0); }
  if (e.key === 'End') { e.preventDefault(); go(slides.length - 1); }
});

document.addEventListener('click', e => {
  if (e.target.closest('.nav-controls')) return;
  if (e.clientX > window.innerWidth / 2) go(cur+1); else go(cur-1);
});

prevBtn.addEventListener('click', () => go(cur - 1));
nextBtn.addEventListener('click', () => go(cur + 1));
window.addEventListener('hashchange', goFromHash);

let touchStartX = 0, touchStartY = 0;
document.addEventListener('touchstart', e => {
  if (!e.changedTouches.length) return;
  touchStartX = e.changedTouches[0].clientX;
  touchStartY = e.changedTouches[0].clientY;
}, { passive: true });

document.addEventListener('touchend', e => {
  if (!e.changedTouches.length) return;
  const dx = e.changedTouches[0].clientX - touchStartX;
  const dy = e.changedTouches[0].clientY - touchStartY;
  if (Math.abs(dx) < 48 || Math.abs(dx) < Math.abs(dy) * 1.25) return;
  if (dx < 0) go(cur + 1); else go(cur - 1);
}, { passive: true });

goFromHash();
setSlideState(cur);
```

---

## 内容→组件映射规则

| 逐字稿内容类型 | 推荐组件 |
|---------------|---------|
| 培训主题/标题 | 封面slide（h1 + subtitle） |
| "今天讲3个部分" | 议程页（cards-3） |
| 规则/注意事项列表 | items（带num或dot） |
| 核心金句/一句话总结 | highlight-box |
| 时间安排/日程 | calendar 或 event-strip |
| 工作流程/步骤 | flow + flow-step |
| 能力模型/特征列表 | feature-grid 或 cards |
| 对比/两种情况 | two-col |
| 阶段递进/成长路径 | staircase |
| 重要警告/红线 | panel.danger |
| 重点提醒/高亮信息 | panel.gold |

---

## 协作约定

1. 读完逐字稿后，先输出slide大纲（每页标题+组件类型），用户确认后再生成HTML
2. 每页slide信息量适中，不要把逐字稿的内容全塞进去——PPT是提纲挈领，不是逐字稿的复制粘贴
3. 标题用短句（10字以内），正文用关键词而非完整句子
4. 善用 .accent 类给关键词加青蓝色高亮
5. 输出的HTML文件保存到用户指定路径，默认保存到桌面
6. 生成后用 `open` 命令打开浏览器预览
7. 不要在PPT中使用emoji，用CSS样式和颜色来区分信息层级

## 常见培训PPT页面结构参考

一个典型的15页培训PPT：
1. 封面（标题+日期+团队名）
2. 破冰互动（一个问题或暖场活动）
3. 议程总览（3-4个大模块，cards展示）
4-6. 模块一（2-3页，混用items/cards/highlight-box）
7-9. 模块二（2-3页）
10-12. 模块三（2-3页）
13. 时间安排（calendar或event-strip）
14. 注意事项/红线规则（items + panel.danger）
15. 结尾（感谢+联系方式）
