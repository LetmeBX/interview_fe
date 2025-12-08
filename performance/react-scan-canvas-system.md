# React Scan Canvas 绘制系统技术文档

## 目录

- [一、概述](#一概述)
- [二、为什么选择 Canvas](#二为什么选择-canvas)
- [三、技术架构](#三技术架构)
- [四、核心实现](#四核心实现)
- [五、性能优化](#五性能优化)
- [六、Canvas vs DOM 对比](#六canvas-vs-dom-对比)
- [七、面试要点](#七面试要点)
- [八、常见问题](#八常见问题)

---

## 一、概述

React Scan 的 Canvas 绘制系统负责在页面上实时绘制组件轮廓和标签，让开发者直观看到哪些组件正在渲染。

### 核心功能

- ✅ 实时绘制组件轮廓（紫色边框 + 半透明填充）
- ✅ 显示组件名称和渲染次数标签
- ✅ 平滑动画效果（淡入淡出、位置插值）
- ✅ 性能优化（Worker 线程绘制、轮廓合并）

### 文件结构

```
packages/scan/src/new-outlines/
├── canvas.ts                    # 核心绘制逻辑
├── index.ts                     # 主线程入口
└── offscreen-canvas.worker.ts   # Worker 线程入口
```

---

## 二、为什么选择 Canvas

### 2.1 Canvas 是什么？

Canvas 是 HTML5 提供的绘图 API，可以理解为"画布"。

```html
<canvas id="myCanvas" width="800" height="600"></canvas>
```

```javascript
const canvas = document.getElementById('myCanvas');
const ctx = canvas.getContext('2d');
ctx.fillRect(10, 10, 100, 100); // 画一个矩形
```

### 2.2 性能对比

| 方式 | 1000 次绘制耗时 | 内存占用 | 是否阻塞主线程 |
|------|----------------|----------|----------------|
| DOM | ~50-100ms | 高（每个元素） | 是 |
| Canvas | ~5-10ms | 低（单个元素） | 否（可用 Worker） |

### 2.3 React Scan 选择 Canvas 的原因

#### 1. 性能要求高

```typescript
// React Scan 需要实时绘制组件轮廓
// 组件渲染时立即绘制，频率很高
onRender: (fiber, renders) => {
  outlineFiber(fiber); // 立即绘制轮廓
}
```

- 需要 60fps 动画
- 频繁更新（每次组件渲染）
- Canvas 性能更好

#### 2. 不影响页面布局

```typescript
canvas.style.position = 'fixed';
canvas.style.pointerEvents = 'none'; // 不拦截点击事件
canvas.style.zIndex = '2147483646'; // 在最上层
```

- Canvas 是覆盖层，不影响页面
- 不拦截用户交互
- 不触发页面重排

#### 3. 支持 Worker 线程

```typescript
// Canvas 可以在 Worker 中绘制
const offscreenCanvas = canvas.transferControlToOffscreen();
worker.postMessage({ canvas: offscreenCanvas });
```

- 绘制在 Worker 中执行
- 不阻塞主线程
- DOM 无法在 Worker 中使用

---

## 三、技术架构

### 3.1 双模式支持

React Scan 支持两种绘制模式：

#### 模式1：主线程绘制（兼容性）

```typescript
// packages/scan/src/new-outlines/index.ts
const draw = () => {
  if (!ctx || !canvas) return;
  const shouldContinue = drawCanvas(ctx, canvas, dpr, activeOutlines);
  if (shouldContinue) {
    animationFrameId = requestAnimationFrame(draw);
  }
};
```

#### 模式2：Worker 线程绘制（性能优化）

```typescript
// packages/scan/src/new-outlines/offscreen-canvas.worker.ts
const draw = () => {
  if (!ctx || !canvas) return;
  const shouldContinue = drawCanvas(ctx, canvas, dpr, activeOutlines);
  if (shouldContinue) {
    animationFrameId = requestAnimationFrame(draw);
  }
};
```

**设计思路：**
- 优先使用 OffscreenCanvas + Worker，避免阻塞主线程
- 降级到主线程绘制，保证兼容性

### 3.2 动画循环机制

```typescript
const draw = () => {
  const shouldContinue = drawCanvas(ctx, canvas, dpr, activeOutlines);
  if (shouldContinue) {
    requestAnimationFrame(draw); // 继续下一帧
  } else {
    animationFrameId = null; // 没有轮廓时停止
  }
};
```

**关键点：**
- 使用 `requestAnimationFrame` 实现 60fps 动画
- 按需绘制：有轮廓才继续，无轮廓时停止

### 3.3 数据流

```
组件渲染
    ↓
outlineFiber() 创建 BlueprintOutline
    ↓
flushOutlines() 转换为 OutlineData
    ↓
updateOutlines() 更新 activeOutlines Map
    ↓
drawCanvas() 绘制轮廓和标签
    ↓
requestAnimationFrame() 下一帧继续
```

---

## 四、核心实现

### 4.1 drawCanvas 函数签名

```typescript
export const drawCanvas = (
  ctx: CanvasRenderingContext2D | OffscreenCanvasRenderingContext2D,
  canvas: HTMLCanvasElement | OffscreenCanvas,
  dpr: number,
  activeOutlines: Map<string, ActiveOutline>,
) => boolean; // 返回是否还有需要绘制的轮廓
```

### 4.2 绘制流程

#### 阶段 1：清空画布

```typescript
ctx.clearRect(0, 0, canvas.width / dpr, canvas.height / dpr);
```

清空上一帧内容，准备绘制新帧。

#### 阶段 2：处理轮廓动画和位置插值

```typescript
for (const outline of activeOutlines.values()) {
  const { x, y, width, height, targetX, targetY, targetWidth, targetHeight, frame } = outline;
  
  // 位置插值（平滑移动）
  if (targetX !== x) {
    outline.x = lerp(x, targetX); // 线性插值
  }
  if (targetY !== y) {
    outline.y = lerp(y, targetY);
  }
  
  // 尺寸插值（平滑缩放）
  if (targetWidth !== width) {
    outline.width = lerp(width, targetWidth);
  }
  if (targetHeight !== height) {
    outline.height = lerp(height, targetHeight);
  }
  
  // 计算透明度（淡出效果）
  const alpha = 1 - frame / TOTAL_FRAMES; // TOTAL_FRAMES = 45
  outline.frame++; // 增加帧数
}
```

**关键点：**
- **线性插值（lerp）**：实现平滑移动
  ```typescript
  const lerp = (start: number, end: number) => {
    return Math.floor(start + (end - start) * INTERPOLATION_SPEED);
  };
  ```
- **透明度渐变**：`alpha = 1 - frame / 45`，45 帧后完全淡出
- **分组处理**：按位置 `(x, y)` 分组，用于合并重叠轮廓

#### 阶段 3：绘制轮廓矩形

```typescript
for (const { x, y, width, height, alpha } of rectMap.values()) {
  ctx.strokeStyle = `rgba(${PRIMARY_COLOR},${alpha})`; // PRIMARY_COLOR = '115,97,230'
  ctx.lineWidth = 1;
  
  ctx.beginPath();
  ctx.rect(x, y, width, height);
  ctx.stroke(); // 绘制边框
  
  ctx.fillStyle = `rgba(${PRIMARY_COLOR},${alpha * 0.1})`;
  ctx.fill(); // 填充半透明背景
}
```

**视觉效果：**
- 紫色边框：`rgba(115,97,230,alpha)`
- 半透明填充：`alpha * 0.1`

#### 阶段 4：生成和合并标签

```typescript
// 1. 生成标签文本
const labelMap = new Map<string, { text: string; ... }>();

for (const outlines of groupedOutlinesMap.values()) {
  const text = getLabelText(outlines); // 例如："Button ×3, Input ×2"
  const { width } = ctx.measureText(text);
  // ...
}

// 2. 合并重叠的标签
for (const [labelKey, label] of sortedLabels) {
  for (const [otherKey, otherLabel] of labelMap.entries()) {
    // 检测标签是否重叠
    if (x + width > otherX && otherX + otherWidth > x && ...) {
      // 合并标签文本
      label.text = getLabelText(label.outlines.concat(otherLabel.outlines));
      labelMap.delete(otherKey);
    }
  }
}
```

**标签生成逻辑：**
```typescript
export const getLabelText = (outlines: ActiveOutline[]): string => {
  // 1. 统计每个组件名称的渲染次数
  const nameByCount = new Map<string, number>();
  for (const { name, count } of outlines) {
    nameByCount.set(name, (nameByCount.get(name) || 0) + count);
  }
  
  // 2. 按渲染次数分组
  const countByNames = new Map<number, string[]>();
  // ...
  
  // 3. 生成文本："Button ×3, Input ×2"
  let labelText = getLabelTextPart(partsEntries[0]);
  // ...
  
  return labelText;
};
```

#### 阶段 5：绘制标签

```typescript
for (const label of labelMap.values()) {
  const { x, y, alpha, width, height, text } = label;
  
  let labelY = y - height - 4; // 标签在组件上方
  if (labelY < 0) {
    labelY = 0; // 防止超出屏幕顶部
  }
  
  // 绘制标签背景
  ctx.fillStyle = `rgba(${PRIMARY_COLOR},${alpha})`;
  ctx.fillRect(x, labelY, width + 4, height + 4);
  
  // 绘制标签文字
  ctx.fillStyle = `rgba(255,255,255,${alpha})`;
  ctx.fillText(text, x + 2, labelY + height);
}
```

#### 阶段 6：清理和返回

```typescript
if (frame > TOTAL_FRAMES) {
  for (const outline of outlines) {
    activeOutlines.delete(String(outline.id)); // 删除已完成的轮廓
  }
}

return activeOutlines.size > 0; // 返回是否还有需要绘制的轮廓
```

**返回值：**
- `true`：继续动画循环
- `false`：停止动画循环

---

## 五、性能优化

### 5.1 OffscreenCanvas + Worker

```typescript
if (IS_OFFSCREEN_CANVAS_WORKER_SUPPORTED) {
  const offscreenCanvas = canvasEl.transferControlToOffscreen();
  worker?.postMessage({
    type: 'init',
    canvas: offscreenCanvas,
    // ...
  }, [offscreenCanvas]);
}
```

**优势：**
- 绘制在 Worker 中执行，不阻塞主线程
- 主线程专注于应用逻辑
- 提升整体性能

### 5.2 轮廓合并优化

```typescript
// 合并重叠的轮廓，减少绘制次数
const rectMap = new Map<string, Rect>();
for (const outline of outlines) {
  const key = `${x},${y},${width},${height}`;
  if (rectMap.has(key)) {
    // 合并到已有轮廓
  } else {
    rectMap.set(key, outline);
  }
}
```

**效果：**
- 减少重复绘制
- 提升性能

### 5.3 按需绘制

```typescript
return activeOutlines.size > 0; // 返回是否还有轮廓

if (!shouldContinue) {
  animationFrameId = null; // 停止动画循环
}
```

**效果：**
- 无轮廓时停止动画，节省资源
- 避免不必要的绘制

### 5.4 标签合并优化

```typescript
// 合并重叠的标签，避免重复绘制
for (const label of labels) {
  if (isOverlapping(label, otherLabel)) {
    label.text = mergeLabels(label, otherLabel);
    delete otherLabel;
  }
}
```

**效果：**
- 减少标签绘制次数
- 提升性能

---

## 六、Canvas vs DOM 对比

### 6.1 性能对比

#### DOM 方式（不推荐）

```javascript
// 如果用 DOM 实现组件轮廓
function drawOutlineWithDOM(x, y, width, height) {
  const div = document.createElement('div');
  div.style.position = 'fixed';
  div.style.left = x + 'px';
  div.style.top = y + 'px';
  div.style.width = width + 'px';
  div.style.height = height + 'px';
  div.style.border = '2px solid purple';
  document.body.appendChild(div);
  
  // 问题：
  // 1. 频繁创建/删除 DOM 元素，性能差
  // 2. 触发浏览器重排重绘，卡顿
  // 3. 影响页面布局和事件
}
```

#### Canvas 方式（推荐）

```javascript
// 用 Canvas 绘制
function drawOutlineWithCanvas(ctx, x, y, width, height) {
  ctx.strokeStyle = 'purple';
  ctx.strokeRect(x, y, width, height);
  
  // 优势：
  // 1. 只操作一个 Canvas 元素，性能好
  // 2. 绘制在 GPU 上执行，速度快
  // 3. 不影响页面布局
}
```

### 6.2 场景对比

#### 场景：绘制 100 个组件轮廓

**DOM 方式：**
```javascript
// 需要创建 100 个 DOM 元素
for (let i = 0; i < 100; i++) {
  const div = document.createElement('div');
  div.style.border = '2px solid purple';
  document.body.appendChild(div);
  
  // 问题：
  // - 100 个元素 = 100 次 DOM 操作
  // - 触发 100 次重排重绘
  // - 影响页面性能
}
```

**Canvas 方式：**
```javascript
// 只需要一个 Canvas 元素
const canvas = document.createElement('canvas');
const ctx = canvas.getContext('2d');

for (let i = 0; i < 100; i++) {
  ctx.strokeRect(x, y, width, height);
  
  // 优势：
  // - 只操作一个元素
  // - 批量绘制，性能好
  // - 不影响页面布局
}
```

### 6.3 Canvas 的适用场景

#### ✅ 适合用 Canvas 的场景

1. **实时动画和可视化**
   - React Scan（组件轮廓动画）
   - 图表库（ECharts、Chart.js）
   - 游戏（2D 游戏）

2. **大量图形绘制**
   - 数据可视化
   - 图像编辑
   - 地图绘制

3. **需要精确控制绘制**
   - 自定义图形
   - 复杂动画
   - 像素级操作

#### ❌ 不适合用 Canvas 的场景

1. **需要交互的元素**
   ```javascript
   // Canvas 上无法直接绑定事件
   // 需要手动计算坐标，复杂
   canvas.onclick = (e) => {
     const x = e.clientX;
     const y = e.clientY;
     // 需要判断点击了哪个图形，复杂！
   };
   
   // DOM 可以直接绑定事件
   button.onclick = () => {
     // 简单直接
   };
   ```

2. **需要 SEO 和可访问性**
   - Canvas 内容是"图片"，搜索引擎无法读取
   - 屏幕阅读器无法识别

3. **简单的 UI 元素**
   - 按钮、输入框等用 DOM 更合适

### 6.4 其他画布实现方式

#### SVG（矢量图形）

```html
<svg width="800" height="600">
  <rect x="10" y="10" width="100" height="100" stroke="purple"/>
</svg>
```

**特点：**
- 矢量图，缩放不失真
- DOM 结构，可绑定事件
- 适合图标、简单图形

**对比：**
- Canvas：位图，适合复杂绘制和动画
- SVG：矢量图，适合简单图形和交互

#### WebGL（3D 图形）

```javascript
const gl = canvas.getContext('webgl');
// 用于 3D 图形、游戏引擎
```

**特点：**
- 3D 渲染
- 性能高（GPU 加速）
- 学习成本高

#### CSS（简单图形）

```css
.box {
  width: 100px;
  height: 100px;
  border: 2px solid purple;
}
```

**特点：**
- 简单直接
- 适合静态图形
- 不适合复杂绘制

---

## 七、面试要点

### 7.1 核心功能总结

React Scan 的 Canvas 绘制系统负责：
1. 绘制组件轮廓（紫色边框 + 半透明填充）
2. 绘制组件名称标签（带渲染次数）
3. 处理动画效果（平滑移动 + 淡出）
4. 优化性能（合并重叠、Worker 绘制）

### 7.2 技术亮点

1. **双模式架构**：Worker 优先，主线程降级
2. **动画系统**：线性插值 + 透明度渐变
3. **性能优化**：轮廓合并、按需绘制
4. **数据结构设计**：分离当前位置和目标位置
5. **兼容性处理**：支持 OffscreenCanvas 和传统 Canvas

### 7.3 一句话总结

> "React Scan 的 Canvas 绘制系统通过 Worker 线程绘制组件轮廓，使用线性插值和透明度渐变实现平滑动画，并通过轮廓合并和按需绘制优化性能，让开发者直观看到组件渲染情况。"

---

## 八、常见问题

### Q1: 为什么用 Canvas 而不是 DOM？

**回答：**

> "React Scan 需要实时绘制组件轮廓，性能要求很高。Canvas 相比 DOM 有几个优势：
>
> 1. **性能更好**：Canvas 绘制在 GPU 上执行，速度快。如果用 DOM，需要创建大量元素，触发重排重绘，性能差。
>
> 2. **不影响页面**：Canvas 是覆盖层，不干扰页面布局和事件。如果用 DOM，会影响页面结构。
>
> 3. **支持 Worker**：Canvas 可以在 Worker 线程中绘制，不阻塞主线程。DOM 无法在 Worker 中使用。
>
> 4. **适合动画**：Canvas 适合频繁更新的动画场景，React Scan 需要 60fps 的动画效果。
>
> 当然，Canvas 也有局限性，比如无法直接绑定事件、SEO 不友好等，但在这个场景下，性能优势更重要。"

### Q2: 为什么用 Worker？

**回答：**

> "使用 Worker 可以将绘制操作放到后台线程执行，不阻塞主线程。这样主线程可以专注于应用逻辑，提升整体性能。Canvas 支持 OffscreenCanvas，可以在 Worker 中使用，而 DOM 无法在 Worker 中使用。"

### Q3: 动画如何实现？

**回答：**

> "动画通过三个机制实现：
>
> 1. **线性插值（lerp）**：平滑移动，`outline.x = lerp(x, targetX)`
> 2. **透明度渐变**：淡出效果，`alpha = 1 - frame / 45`
> 3. **requestAnimationFrame**：60fps 动画循环"

**详细教程：** 如果不熟悉 Canvas 动画，可以参考 [Canvas 动画实现详解教程](./canvas-animation-tutorial.md)

### Q4: 如何处理滚动？

**回答：**

```typescript
// 滚动时更新目标位置
for (const outline of activeOutlines.values()) {
  outline.targetX = outline.x - deltaX;
  outline.targetY = outline.y - deltaY;
}
// 下一帧绘制时会平滑移动到新位置
```

### Q5: 如何避免内存泄漏？

**回答：**

> "通过以下方式避免内存泄漏：
>
> 1. 使用 `Map` 管理轮廓，便于清理
> 2. 轮廓完成后自动删除：`activeOutlines.delete(id)`
> 3. Worker 中使用 `transferControlToOffscreen` 转移所有权"

### Q6: 为什么选择 45 帧淡出？

**回答：**

> "45 帧约等于 0.75 秒（60fps），这个时长既能让人看清组件轮廓，又不会停留太久影响体验。如果太短看不清，太长会干扰用户。"

### Q7: 如何处理高 DPR 屏幕？

**回答：**

```typescript
const dpr = Math.min(window.devicePixelRatio || 1, 2);
ctx.scale(dpr, dpr);
```

> "限制最大 DPR 为 2，平衡清晰度和性能。过高的 DPR 会导致绘制性能下降。"

### Q8: 标签文本如何优化？

**回答：**

> "通过以下方式优化标签：
>
> 1. 限制最大长度：`MAX_LABEL_LENGTH = 40`
> 2. 超出部分用 `…` 省略
> 3. 按渲染次数排序，优先显示高频组件
> 4. 合并重叠标签，减少绘制次数"

---

## 九、数据结构

### 9.1 ActiveOutline

```typescript
export interface ActiveOutline {
  id: number;              // 唯一标识
  name: string;            // 组件名称
  count: number;           // 渲染次数
  x, y, width, height: number;  // 当前位置和尺寸
  targetX, targetY, targetWidth, targetHeight: number; // 目标位置和尺寸
  frame: number;           // 当前帧数（用于淡出动画）
  didCommit: 0 | 1;       // 是否提交到 DOM
}
```

**设计思路：**
- 分离当前位置和目标位置，支持平滑动画
- 使用 `frame` 控制淡出时长
- `didCommit` 区分是否实际更新了 DOM

### 9.2 OutlineData

```typescript
export interface OutlineData {
  id: number;
  name: string;
  count: number;
  x: number;
  y: number;
  width: number;
  height: number;
  didCommit: 0 | 1;
}
```

---

## 十、关键常量

```typescript
const OUTLINE_ARRAY_SIZE = 7;           // 轮廓数据数组大小
const INTERPOLATION_SPEED = 0.1;        // 插值速度
const TOTAL_FRAMES = 45;                // 总帧数（淡出时长）
const PRIMARY_COLOR = '115,97,230';     // 主色调（紫色）
const MAX_PARTS_LENGTH = 4;             // 标签最大部分数
const MAX_LABEL_LENGTH = 40;            // 标签最大长度
const RENDER_DEBOUNCE_MS = 16;          // 防抖时间（约 60fps）
```

---

## 十一、学习资源

### Canvas 基础

- [MDN Canvas 教程](https://developer.mozilla.org/zh-CN/docs/Web/API/Canvas_API/Tutorial)
- [Canvas API 参考](https://developer.mozilla.org/zh-CN/docs/Web/API/CanvasRenderingContext2D)

### OffscreenCanvas

- [MDN OffscreenCanvas](https://developer.mozilla.org/zh-CN/docs/Web/API/OffscreenCanvas)
- [Web Workers API](https://developer.mozilla.org/zh-CN/docs/Web/API/Web_Workers_API)

### 性能优化

- [Canvas 性能优化最佳实践](https://developer.mozilla.org/zh-CN/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas)
- [requestAnimationFrame](https://developer.mozilla.org/zh-CN/docs/Web/API/window/requestAnimationFrame)

---

## 十二、总结

React Scan 的 Canvas 绘制系统是一个高性能、实时可视化的解决方案，通过以下技术实现：

1. **Canvas API**：高性能图形绘制
2. **Worker 线程**：不阻塞主线程
3. **动画系统**：平滑的视觉效果
4. **性能优化**：合并、按需绘制

这个系统让开发者能够直观地看到组件渲染情况，是 React Scan 的核心功能之一。

---

**文档版本：** 1.0  
**最后更新：** 2025-01-XX  
**作者：** React Scan Team

