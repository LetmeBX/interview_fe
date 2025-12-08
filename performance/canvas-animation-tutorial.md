# Canvas 动画实现详解教程

## 📚 目录

- [一、Canvas 基础概念](#一canvas-基础概念)
- [二、动画循环：requestAnimationFrame](#二动画循环requestanimationframe)
- [三、线性插值（Lerp）：平滑移动](#三线性插值lerp平滑移动)
- [四、透明度渐变：淡出效果](#四透明度渐变淡出效果)
- [五、滚动处理：位置更新](#五滚动处理位置更新)
- [六、完整示例代码](#六完整示例代码)
- [七、常见问题](#七常见问题)

---

## 一、Canvas 基础概念

### 1.1 Canvas 是什么？

Canvas 就像一张**画布**，你可以在上面画画。但和真实画布不同，Canvas 是**像素级的**，每次绘制都会覆盖之前的内容。

```html
<!-- HTML：创建画布 -->
<canvas id="myCanvas" width="800" height="600"></canvas>
```

```javascript
// JavaScript：获取画布和画笔
const canvas = document.getElementById('myCanvas');
const ctx = canvas.getContext('2d'); // 2D 绘图上下文（画笔）

// 画一个矩形
ctx.fillStyle = 'purple';  // 设置颜色
ctx.fillRect(10, 10, 100, 50); // 填充矩形 (x, y, width, height)
```

### 1.2 Canvas 绘制的基本步骤

```javascript
// 步骤1：清空画布（重要！）
ctx.clearRect(0, 0, canvas.width, canvas.height);

// 步骤2：设置样式
ctx.fillStyle = 'purple';      // 填充颜色
ctx.strokeStyle = 'blue';      // 描边颜色
ctx.lineWidth = 2;             // 线条宽度

// 步骤3：绘制图形
ctx.fillRect(10, 10, 100, 50);   // 填充矩形
ctx.strokeRect(10, 10, 100, 50); // 描边矩形

// 步骤4：绘制文本
ctx.fillStyle = 'white';
ctx.font = '16px Arial';
ctx.fillText('Hello', 20, 40);
```

**关键理解：**
- Canvas 是**命令式的**：你告诉它画什么，它就画什么
- 每次绘制都会**覆盖**之前的内容（除非用透明度）
- 要实现动画，需要**不断清空和重绘**

---

## 二、动画循环：requestAnimationFrame

### 2.1 为什么需要动画循环？

想象你在看动画片：
- 动画片 = 很多张图片快速切换
- Canvas 动画 = 很多帧画面快速绘制

```javascript
// ❌ 错误方式：只画一次
ctx.fillRect(10, 10, 100, 50); // 只画一次，不会动

// ✅ 正确方式：不断重绘
function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height); // 清空
  ctx.fillRect(x, 10, 100, 50); // 绘制
  x += 1; // 改变位置
  requestAnimationFrame(draw); // 下一帧继续
}
draw();
```

### 2.2 requestAnimationFrame 是什么？

`requestAnimationFrame` 是浏览器提供的 API，用于**在下一帧重绘前执行函数**。

```javascript
// 基本用法
function animate() {
  // 1. 清空画布
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  
  // 2. 绘制内容
  ctx.fillRect(x, y, 100, 50);
  
  // 3. 更新状态
  x += 1;
  
  // 4. 请求下一帧
  requestAnimationFrame(animate);
}

// 开始动画
requestAnimationFrame(animate);
```

**工作原理：**
```
第1帧：浏览器准备绘制 → 调用 animate() → 绘制 → 更新 x
第2帧：浏览器准备绘制 → 调用 animate() → 绘制 → 更新 x
第3帧：浏览器准备绘制 → 调用 animate() → 绘制 → 更新 x
...
```

**优势：**
- 自动匹配屏幕刷新率（通常 60fps）
- 页面不可见时自动暂停，节省资源
- 比 `setInterval` 更流畅

### 2.3 React Scan 中的实现

```typescript
// packages/scan/src/new-outlines/index.ts
const draw = () => {
  if (!ctx || !canvas) return;
  
  // 绘制所有轮廓
  const shouldContinue = drawCanvas(ctx, canvas, dpr, activeOutlines);
  
  // 如果还有轮廓需要绘制，继续下一帧
  if (shouldContinue) {
    animationFrameId = requestAnimationFrame(draw);
  } else {
    animationFrameId = null; // 停止动画
  }
};

// 开始动画
requestAnimationFrame(draw);
```

**关键点：**
- `shouldContinue`：判断是否还有轮廓需要绘制
- 有轮廓才继续，无轮廓时停止（节省资源）

---

## 三、线性插值（Lerp）：平滑移动

### 3.1 什么是线性插值？

**线性插值（Linear Interpolation）** 就是**在两个值之间平滑过渡**。

想象你在走路：
- 起点：位置 A（x = 0）
- 终点：位置 B（x = 100）
- 线性插值：每一步走一点，慢慢接近终点

```javascript
// ❌ 直接跳转（不平滑）
x = targetX; // 瞬间跳到目标位置

// ✅ 线性插值（平滑）
x = x + (targetX - x) * 0.1; // 每次移动 10% 的距离
```

### 3.2 Lerp 公式详解

```typescript
// packages/scan/src/new-outlines/canvas.ts
const INTERPOLATION_SPEED = 0.1; // 插值速度（10%）

const lerp = (start: number, end: number) => {
  return Math.floor(start + (end - start) * INTERPOLATION_SPEED);
};
```

**公式拆解：**
```javascript
// start = 当前位置（例如：x = 0）
// end = 目标位置（例如：targetX = 100）
// INTERPOLATION_SPEED = 0.1（每次移动 10%）

// 第1帧：
x = 0 + (100 - 0) * 0.1 = 0 + 10 = 10

// 第2帧：
x = 10 + (100 - 10) * 0.1 = 10 + 9 = 19

// 第3帧：
x = 19 + (100 - 19) * 0.1 = 19 + 8.1 = 27.1

// ... 逐渐接近 100
```

**可视化：**
```
当前位置: 0 ──→ 10 ──→ 19 ──→ 27 ──→ ... ──→ 100
          ↑     ↑     ↑     ↑              ↑
        第1帧  第2帧  第3帧  第4帧          到达
```

### 3.3 React Scan 中的应用

```typescript
// packages/scan/src/new-outlines/canvas.ts
for (const outline of activeOutlines.values()) {
  const { x, y, width, height, targetX, targetY, targetWidth, targetHeight } = outline;
  
  // 位置插值（平滑移动）
  if (targetX !== x) {
    outline.x = lerp(x, targetX); // 平滑移动到目标 X
  }
  if (targetY !== y) {
    outline.y = lerp(y, targetY); // 平滑移动到目标 Y
  }
  
  // 尺寸插值（平滑缩放）
  if (targetWidth !== width) {
    outline.width = lerp(width, targetWidth);
  }
  if (targetHeight !== height) {
    outline.height = lerp(height, targetHeight);
  }
}
```

**实际场景：**
- 组件位置变化时，轮廓**平滑移动**到新位置
- 组件尺寸变化时，轮廓**平滑缩放**到新尺寸
- 避免**突然跳转**，视觉效果更流畅

### 3.4 插值速度的影响

```javascript
// 速度 = 0.1（慢，平滑）
x = x + (targetX - x) * 0.1; // 需要更多帧才能到达

// 速度 = 0.5（中，平衡）
x = x + (targetX - x) * 0.5; // 中等速度

// 速度 = 1.0（快，瞬间）
x = x + (targetX - x) * 1.0; // 瞬间到达（等于直接赋值）
```

**React Scan 选择 0.1 的原因：**
- 平滑自然，不会太快
- 不会太慢，用户能感受到变化
- 适合视觉反馈

---

## 四、透明度渐变：淡出效果

### 4.1 Canvas 中的透明度

Canvas 支持透明度（Alpha），范围是 **0.0（完全透明）到 1.0（完全不透明）**。

```javascript
// 设置颜色和透明度
ctx.fillStyle = 'rgba(115, 97, 230, 0.5)'; // 50% 透明度
//                      ↑    ↑    ↑    ↑
//                   红色  绿色  蓝色  透明度

// 或者
ctx.globalAlpha = 0.5; // 全局透明度
ctx.fillStyle = 'rgb(115, 97, 230)';
```

### 4.2 淡出效果实现

**淡出 = 透明度从 1.0 逐渐变为 0.0**

```typescript
// packages/scan/src/new-outlines/canvas.ts
const TOTAL_FRAMES = 45; // 总帧数（45 帧后完全淡出）

for (const outline of activeOutlines.values()) {
  const alpha = 1 - outline.frame / TOTAL_FRAMES; // 计算透明度
  outline.frame++; // 增加帧数
}
```

**公式详解：**
```javascript
// frame = 当前帧数（从 0 开始）
// TOTAL_FRAMES = 45（总帧数）

// 第1帧：frame = 0
alpha = 1 - 0 / 45 = 1.0  // 完全不透明

// 第15帧：frame = 15
alpha = 1 - 15 / 45 = 1 - 0.33 = 0.67  // 67% 透明度

// 第30帧：frame = 30
alpha = 1 - 30 / 45 = 1 - 0.67 = 0.33  // 33% 透明度

// 第45帧：frame = 45
alpha = 1 - 45 / 45 = 1 - 1 = 0.0  // 完全透明
```

**可视化：**
```
帧数:  0  ──→  15  ──→  30  ──→  45
透明度: 1.0  ──→  0.67  ──→  0.33  ──→  0.0
        ↑      ↑      ↑      ↑
      完全不透明  半透明  很透明  完全透明
```

### 4.3 React Scan 中的应用

```typescript
// packages/scan/src/new-outlines/canvas.ts
for (const outline of activeOutlines.values()) {
  const alpha = 1 - outline.frame / TOTAL_FRAMES;
  outline.frame++;
  
  // 使用透明度绘制轮廓
  ctx.strokeStyle = `rgba(${PRIMARY_COLOR},${alpha})`; // 边框
  ctx.fillStyle = `rgba(${PRIMARY_COLOR},${alpha * 0.1})`; // 填充（更透明）
  
  ctx.strokeRect(x, y, width, height);
  ctx.fillRect(x, y, width, height);
}
```

**效果：**
- 组件渲染时，轮廓**逐渐淡出**
- 45 帧后完全消失（约 0.75 秒，60fps）
- 给用户足够时间看清，又不会停留太久

### 4.4 为什么选择 45 帧？

```javascript
// 60fps = 每秒 60 帧
// 45 帧 = 45 / 60 = 0.75 秒

// 太短（例如 15 帧 = 0.25 秒）
// - 用户看不清就消失了

// 太长（例如 120 帧 = 2 秒）
// - 停留太久，干扰用户

// 45 帧（0.75 秒）
// - 刚好：能看清，又不会太久
```

---

## 五、滚动处理：位置更新

### 5.1 滚动时的挑战（详细解析）

#### 挑战 1：坐标系统不匹配

**问题根源：**

Canvas 使用的是**视口坐标（Viewport Coordinates）**，而 DOM 元素使用的是**文档坐标（Document Coordinates）**。

```javascript
// DOM 元素的坐标系统
// - 相对于文档顶部（document）
// - 滚动时，元素在文档中的位置不变
// - 但元素在视口中的位置会改变

// Canvas 的坐标系统
// - 相对于 Canvas 元素本身（视口）
// - 滚动时，Canvas 坐标不变
// - 但元素在视口中的位置改变了
```

**具体场景：**

```javascript
// 初始状态（未滚动）
// ┌─────────────────────────┐
// │ 视口（Viewport）         │
// │                         │
// │  ┌─────────┐            │
// │  │ 组件    │            │ ← 组件在视口 (100, 200)
// │  └─────────┘            │
// │                         │
// └─────────────────────────┘
// 文档（Document）
//
// 组件在文档中的位置: (100, 200)
// 组件在视口中的位置: (100, 200) ✅ 对齐
// Canvas 轮廓位置: (100, 200) ✅ 对齐

// 用户向下滚动 50px
// ┌─────────────────────────┐
// │ 视口（Viewport）         │
// │                         │
// │  ┌─────────┐            │ ← 组件在视口 (100, 150)
// │  │ 组件    │            │   但轮廓还在 (100, 200) ❌
// │  └─────────┘            │
// │                         │
// └─────────────────────────┘
// 文档（Document）
//
// 组件在文档中的位置: (100, 200) （不变）
// 组件在视口中的位置: (100, 150) （改变了）
// Canvas 轮廓位置: (100, 200) ❌ 不对齐！
```

#### 挑战 2：滚动事件的高频触发

**问题：**

滚动事件会**高频触发**（每秒可能触发几十次），如果每次都更新所有轮廓，会导致性能问题。

```javascript
// ❌ 性能问题
window.addEventListener('scroll', () => {
  // 每次滚动都更新所有轮廓
  for (const outline of activeOutlines.values()) {
    outline.x = outline.x - deltaX; // 直接更新，可能触发多次
    outline.y = outline.y - deltaY;
  }
});
```

**React Scan 的解决方案：**

```typescript
// packages/scan/src/new-outlines/index.ts
let isScrollScheduled = false;

window.addEventListener('scroll', () => {
  if (!isScrollScheduled) {
    isScrollScheduled = true;
    setTimeout(() => {
      // 防抖：延迟执行，合并多次滚动
      const { scrollX, scrollY } = window;
      const deltaX = scrollX - prevScrollX;
      const deltaY = scrollY - prevScrollY;
      prevScrollX = scrollX;
      prevScrollY = scrollY;
      
      // 更新轮廓
      updateScroll(activeOutlines, deltaX, deltaY);
      
      isScrollScheduled = false;
    }, 16 * 2); // 约 32ms，合并多次滚动事件
  }
});
```

**关键优化：**
- **防抖机制**：`isScrollScheduled` 标志，避免重复执行
- **延迟执行**：`setTimeout(..., 16 * 2)`，合并多次滚动
- **累积滚动量**：计算 `deltaX/deltaY`，一次性更新

#### 挑战 3：平滑移动 vs 瞬间跳转

**问题：**

如果直接更新轮廓位置，会导致**瞬间跳转**，视觉效果不流畅。

```javascript
// ❌ 瞬间跳转（不流畅）
outline.x = outline.x - deltaX;
outline.y = outline.y - deltaY;
// 轮廓瞬间跳到新位置，没有过渡
```

**React Scan 的解决方案：**

```typescript
// packages/scan/src/new-outlines/canvas.ts
export const updateScroll = (
  activeOutlines: Map<string, ActiveOutline>,
  deltaX: number,
  deltaY: number,
) => {
  for (const outline of activeOutlines.values()) {
    // ✅ 更新目标位置（不是当前位置）
    outline.targetX = outline.x - deltaX;
    outline.targetY = outline.y - deltaY;
    // 下一帧绘制时，lerp 会平滑移动到新位置
  }
};
```

**关键理解：**
- 更新 `targetX/targetY`（目标位置），不是 `x/y`（当前位置）
- 下一帧绘制时，`lerp` 会**平滑移动**到新位置
- 视觉效果更流畅

#### 挑战 4：多个轮廓同时更新

**问题：**

页面上可能有**多个组件轮廓**同时显示，滚动时需要更新所有轮廓。

```javascript
// 假设有 10 个组件轮廓
// 用户滚动时，需要更新所有 10 个轮廓的位置
// 如果处理不当，可能导致性能问题
```

**React Scan 的实现：**

```typescript
// packages/scan/src/new-outlines/canvas.ts
export const updateScroll = (
  activeOutlines: Map<string, ActiveOutline>,
  deltaX: number,
  deltaY: number,
) => {
  // 遍历所有轮廓，批量更新
  for (const outline of activeOutlines.values()) {
    outline.targetX = outline.x - deltaX;
    outline.targetY = outline.y - deltaY;
  }
};
```

**优化策略：**
- 使用 `Map` 数据结构，遍历效率高
- 批量更新，减少重绘次数
- 在 `requestAnimationFrame` 中执行，与浏览器刷新同步

#### 挑战 5：Worker 线程中的滚动处理

**问题：**

如果使用 Worker 线程绘制，滚动事件在主线程，需要**跨线程通信**。

```typescript
// 主线程
window.addEventListener('scroll', () => {
  const deltaX = scrollX - prevScrollX;
  const deltaY = scrollY - prevScrollY;
  
  // 需要发送消息到 Worker
  worker.postMessage({
    type: 'scroll',
    deltaX,
    deltaY,
  });
});

// Worker 线程
self.onmessage = (event) => {
  if (event.data.type === 'scroll') {
    const { deltaX, deltaY } = event.data;
    // 在 Worker 中更新轮廓位置
    for (const outline of activeOutlines.values()) {
      outline.targetX = outline.x - deltaX;
      outline.targetY = outline.y - deltaY;
    }
  }
};
```

**关键点：**
- 主线程监听滚动事件
- 通过 `postMessage` 发送滚动增量到 Worker
- Worker 更新轮廓位置
- 避免主线程阻塞

#### 挑战 6：滚动方向的处理

**问题：**

滚动可以是**向上、向下、向左、向右**，需要正确处理所有方向。

```javascript
// 向下滚动：deltaY > 0，轮廓需要向上移动（y 减少）
// 向上滚动：deltaY < 0，轮廓需要向下移动（y 增加）
// 向右滚动：deltaX > 0，轮廓需要向左移动（x 减少）
// 向左滚动：deltaX < 0，轮廓需要向右移动（x 增加）
```

**React Scan 的实现：**

```typescript
// 统一处理：轮廓位置 = 当前位置 - 滚动增量
outline.targetX = outline.x - deltaX;
outline.targetY = outline.y - deltaY;

// 这样无论哪个方向，都能正确处理：
// deltaY > 0（向下滚动）→ targetY 减少 → 轮廓向上移动 ✅
// deltaY < 0（向上滚动）→ targetY 增加 → 轮廓向下移动 ✅
```

#### 挑战 7：快速滚动时的性能

**问题：**

用户**快速滚动**时，可能触发大量滚动事件，需要优化性能。

```typescript
// packages/scan/src/new-outlines/index.ts
let isScrollScheduled = false;

window.addEventListener('scroll', () => {
  if (!isScrollScheduled) {
    isScrollScheduled = true;
    setTimeout(() => {
      // 延迟执行，合并多次滚动
      // 即使快速滚动，也只执行一次更新
      updateScroll(activeOutlines, deltaX, deltaY);
      isScrollScheduled = false;
    }, 16 * 2); // 约 32ms
  }
});
```

**优化效果：**
- 快速滚动时，多个滚动事件被合并
- 只执行一次更新，减少计算量
- 提升性能

### 5.2 完整的问题场景示例

让我们通过一个完整的例子来理解所有挑战：

```javascript
// ========== 初始状态 ==========
// 页面有 3 个组件：A、B、C
// 组件 A 在视口 (100, 200)
// 组件 B 在视口 (100, 400)
// 组件 C 在视口 (100, 600)

// Canvas 轮廓：
// 轮廓 A: (100, 200) ✅ 对齐
// 轮廓 B: (100, 400) ✅ 对齐
// 轮廓 C: (100, 600) ✅ 对齐

// ========== 用户向下滚动 100px ==========
// 滚动事件触发（可能触发多次）

// 第1次滚动事件：deltaY = 30
// 第2次滚动事件：deltaY = 40
// 第3次滚动事件：deltaY = 30
// 总计：deltaY = 100

// 组件新位置（在视口中）：
// 组件 A: (100, 100)  ← 向上移动了 100px
// 组件 B: (100, 300)  ← 向上移动了 100px
// 组件 C: (100, 500)  ← 向上移动了 100px

// 轮廓旧位置（未更新）：
// 轮廓 A: (100, 200) ❌ 不对齐
// 轮廓 B: (100, 400) ❌ 不对齐
// 轮廓 C: (100, 600) ❌ 不对齐

// ========== React Scan 的处理 ==========
// 1. 防抖：合并多次滚动事件
setTimeout(() => {
  const deltaY = 100; // 累积的滚动量
  
  // 2. 更新所有轮廓的目标位置
  outlineA.targetY = 200 - 100 = 100;
  outlineB.targetY = 400 - 100 = 300;
  outlineC.targetY = 600 - 100 = 500;
  
  // 3. 下一帧绘制时，lerp 平滑移动
  // 轮廓 A: 200 → 190 → 180 → ... → 100 ✅
  // 轮廓 B: 400 → 390 → 380 → ... → 300 ✅
  // 轮廓 C: 600 → 590 → 580 → ... → 500 ✅
}, 32);

// ========== 最终结果 ==========
// 轮廓平滑移动到新位置，与组件对齐 ✅
```

### 5.3 为什么这样设计？

**设计原因：**

1. **平滑移动**：更新 `targetX/targetY`，让 `lerp` 平滑移动，视觉效果更好
2. **性能优化**：防抖机制，减少更新次数
3. **批量处理**：一次性更新所有轮廓，效率高
4. **跨线程支持**：Worker 模式下也能正常工作

### 5.2 滚动位置如何确定

#### 步骤 1：获取当前滚动位置

React Scan 使用浏览器提供的 `window.scrollX` 和 `window.scrollY` 来获取当前滚动位置。

```typescript
// packages/scan/src/new-outlines/index.ts
let prevScrollX = window.scrollX;  // 上一次的 X 滚动位置
let prevScrollY = window.scrollY;  // 上一次的 Y 滚动位置

window.addEventListener('scroll', () => {
  const { scrollX, scrollY } = window;  // 获取当前滚动位置
  // ...
});
```

**`window.scrollX` 和 `window.scrollY` 是什么？**

- `window.scrollX`：页面水平滚动的像素数（相对于文档左边缘）
- `window.scrollY`：页面垂直滚动的像素数（相对于文档顶部）

```javascript
// 示例：
// 初始状态：scrollX = 0, scrollY = 0
// 用户向下滚动 100px：scrollX = 0, scrollY = 100
// 用户向右滚动 50px：scrollX = 50, scrollY = 100
```

#### 步骤 2：计算滚动增量（Delta）

通过比较当前滚动位置和上一次滚动位置，计算滚动增量。

```typescript
// packages/scan/src/new-outlines/index.ts
const { scrollX, scrollY } = window;
const deltaX = scrollX - prevScrollX;  // X 方向的滚动增量
const deltaY = scrollY - prevScrollY;  // Y 方向的滚动增量

// 更新上一次的位置
prevScrollX = scrollX;
prevScrollY = scrollY;
```

**增量计算示例：**

```javascript
// 初始状态
prevScrollX = 0
prevScrollY = 0

// 用户向下滚动 50px
scrollX = 0
scrollY = 50
deltaX = 0 - 0 = 0      // 没有水平滚动
deltaY = 50 - 0 = 50    // 向下滚动 50px

// 更新上一次位置
prevScrollX = 0
prevScrollY = 50

// 用户继续向下滚动 30px
scrollX = 0
scrollY = 80
deltaX = 0 - 0 = 0      // 没有水平滚动
deltaY = 80 - 50 = 30   // 又向下滚动 30px
```

#### 步骤 3：组件位置如何获取？

React Scan 使用 `IntersectionObserver` API 来获取组件的位置。

```typescript
// packages/scan/src/new-outlines/index.ts
export const flushOutlines = async () => {
  // 1. 收集所有需要绘制的 DOM 元素
  const elements: Element[] = [];
  for (const fiber of blueprintMapKeys) {
    const blueprint = blueprintMap.get(fiber);
    if (!blueprint) continue;
    elements.push(...blueprint.elements);
  }

  // 2. 使用 IntersectionObserver 获取元素位置
  const rectsMap = new Map<Element, DOMRect>();
  for await (const entries of getBatchedRectMap(elements)) {
    for (const entry of entries) {
      const element = entry.target;
      const rect = entry.intersectionRect;  // 获取元素在视口中的位置
      if (entry.isIntersecting && rect.width && rect.height) {
        rectsMap.set(element, rect);
      }
    }
  }

  // 3. 提取位置信息
  const { x, y, width, height } = blueprintRects[i];
  // x, y 是相对于视口的位置（Viewport Coordinates）
};
```

**`IntersectionObserver` 的作用：**

- `entry.intersectionRect`：元素在**视口中可见部分**的矩形
- 坐标是**相对于视口**的（Viewport Coordinates）
- 滚动时，这个坐标会自动更新

**位置获取示例：**

```javascript
// 组件在文档中的位置：documentTop = 200px
// 未滚动时（scrollY = 0）：
//   intersectionRect.y = 200  （相对于视口顶部）

// 向下滚动 50px（scrollY = 50）：
//   intersectionRect.y = 150  （相对于视口顶部，减少了 50px）

// 向下滚动 100px（scrollY = 100）：
//   intersectionRect.y = 100  （相对于视口顶部，减少了 100px）
```

#### 步骤 4：更新轮廓位置

根据滚动增量，更新轮廓的目标位置。

```typescript
// packages/scan/src/new-outlines/canvas.ts
export const updateScroll = (
  activeOutlines: Map<string, ActiveOutline>,
  deltaX: number,
  deltaY: number,
) => {
  for (const outline of activeOutlines.values()) {
    // 更新目标位置（不是当前位置）
    outline.targetX = outline.x - deltaX;
    outline.targetY = outline.y - deltaY;
  }
};
```

**为什么是 `outline.x - deltaX`？**

- 向下滚动时，`deltaY > 0`，组件在视口中的位置**向上移动**（y 减少）
- 轮廓需要**向上移动**相同的距离，所以 `targetY = y - deltaY`
- 同理，向右滚动时，`deltaX > 0`，轮廓需要**向左移动**，所以 `targetX = x - deltaX`

**完整流程示例：**

```javascript
// ========== 初始状态 ==========
// 组件在视口中的位置：(100, 200)
// 轮廓位置：(100, 200) ✅ 对齐
// scrollY = 0

// ========== 用户向下滚动 50px ==========
// 1. 获取滚动位置
scrollY = 50
deltaY = 50 - 0 = 50

// 2. 组件新位置（IntersectionObserver 自动更新）
// 组件在视口中的位置：(100, 150)  ← 向上移动了 50px

// 3. 更新轮廓目标位置
outline.targetY = 200 - 50 = 150

// 4. 下一帧绘制时，lerp 平滑移动
outline.y = lerp(200, 150) = 195  // 第1帧
outline.y = lerp(195, 150) = 190.5  // 第2帧
// ... 逐渐接近 150

// ========== 最终结果 ==========
// 轮廓位置：(100, 150) ✅ 与组件对齐
```

**可视化说明：**

```
┌─────────────────────────────────────────┐
│ 初始状态（scrollY = 0）                  │
│                                         │
│  ┌─────────┐                           │
│  │ 组件    │ ← 视口位置 (100, 200)     │
│  └─────────┘                           │
│     ↑                                   │
│   轮廓位置 (100, 200) ✅ 对齐           │
│                                         │
└─────────────────────────────────────────┘
文档位置：y = 200（相对于文档顶部）

用户向下滚动 50px（scrollY = 50）

┌─────────────────────────────────────────┐
│ 滚动后（scrollY = 50）                  │
│                                         │
│  ┌─────────┐                           │
│  │ 组件    │ ← 视口位置 (100, 150)     │
│  └─────────┘                           │
│     ↑                                   │
│   轮廓位置 (100, 200) ❌ 不对齐         │
│                                         │
└─────────────────────────────────────────┘
文档位置：y = 200（不变）
视口位置：y = 150（减少了 50px）

更新轮廓目标位置：targetY = 200 - 50 = 150

┌─────────────────────────────────────────┐
│ 平滑移动后                               │
│                                         │
│  ┌─────────┐                           │
│  │ 组件    │ ← 视口位置 (100, 150)     │
│  └─────────┘                           │
│     ↑                                   │
│   轮廓位置 (100, 150) ✅ 对齐           │
│                                         │
└─────────────────────────────────────────┘
```

**关键理解：**

1. **文档坐标 vs 视口坐标**
   - 文档坐标：相对于文档顶部（滚动时不变）
   - 视口坐标：相对于视口顶部（滚动时改变）

2. **滚动增量计算**
   ```javascript
   deltaY = scrollY - prevScrollY
   // 向下滚动：deltaY > 0
   // 向上滚动：deltaY < 0
   ```

3. **轮廓位置更新**
   ```javascript
   targetY = y - deltaY
   // 向下滚动（deltaY > 0）→ 轮廓向上移动（y 减少）
   // 向上滚动（deltaY < 0）→ 轮廓向下移动（y 增加）
   ```

### 5.3 React Scan 的完整实现

```typescript
// packages/scan/src/new-outlines/index.ts
let prevScrollX = window.scrollX;
let prevScrollY = window.scrollY;
let isScrollScheduled = false;

window.addEventListener('scroll', () => {
  if (!isScrollScheduled) {
    isScrollScheduled = true;
    setTimeout(() => {
      // 1. 获取当前滚动位置
      const { scrollX, scrollY } = window;
      
      // 2. 计算滚动增量
      const deltaX = scrollX - prevScrollX;
      const deltaY = scrollY - prevScrollY;
      
      // 3. 更新上一次位置
      prevScrollX = scrollX;
      prevScrollY = scrollY;
      
      // 4. 更新轮廓位置
      if (worker) {
        worker.postMessage({
          type: 'scroll',
          deltaX,
          deltaY,
        });
      } else {
        requestAnimationFrame(
          updateScroll.bind(null, activeOutlines, deltaX, deltaY),
        );
      }
      
      isScrollScheduled = false;
    }, 16 * 2); // 防抖：约 32ms
  }
});

// packages/scan/src/new-outlines/canvas.ts
export const updateScroll = (
  activeOutlines: Map<string, ActiveOutline>,
  deltaX: number,
  deltaY: number,
) => {
  for (const outline of activeOutlines.values()) {
    // 更新目标位置（不是当前位置）
    outline.targetX = outline.x - deltaX;
    outline.targetY = outline.y - deltaY;
  }
};
```

**关键理解：**
- **滚动位置**：使用 `window.scrollX/scrollY` 获取
- **滚动增量**：`delta = 当前 - 上一次`
- **组件位置**：使用 `IntersectionObserver` 获取（相对于视口）
- **轮廓更新**：`targetY = y - deltaY`（向下滚动，轮廓向上移动）
- **平滑移动**：更新目标位置，让 `lerp` 平滑移动

### 5.4 内部元素滚动的情况

#### 问题场景

如果页面中有一个可滚动的容器（比如 `div` 设置了 `overflow: auto`），用户滚动的是这个容器，而不是 `window`，会发生什么？

```html
<div style="overflow: auto; height: 500px;">
  <!-- 很多内容 -->
  <Component />  <!-- 这个组件在容器内 -->
</div>
```

#### React Scan 的处理方式

**情况 1：只监听 window 滚动**

```typescript
// packages/scan/src/new-outlines/index.ts
window.addEventListener('scroll', () => {
  // 只监听 window 的滚动
  const { scrollX, scrollY } = window;
  // ...
});
```

**问题：**
- 内部元素滚动时，`window.scrollX/scrollY` **不会改变**
- `updateScroll` **不会被调用**
- 轮廓位置可能不会立即更新

**解决方案：**

React Scan 使用了**双重机制**来处理这个问题：

#### 机制 1：定期刷新位置（flushOutlines）

```typescript
// packages/scan/src/new-outlines/index.ts
setInterval(() => {
  if (blueprintMapKeys.size) {
    requestAnimationFrame(flushOutlines);
  }
}, 16 * 2); // 每 32ms 执行一次
```

**工作原理：**

1. **定期执行**：每 32ms 执行一次 `flushOutlines`
2. **重新获取位置**：使用 `IntersectionObserver` 重新获取所有组件的位置
3. **更新轮廓**：通过 `updateOutlines` 更新轮廓位置

```typescript
// packages/scan/src/new-outlines/index.ts
export const flushOutlines = async () => {
  // 1. 收集所有需要绘制的 DOM 元素
  const elements: Element[] = [];
  
  // 2. 使用 IntersectionObserver 获取元素位置
  for await (const entries of getBatchedRectMap(elements)) {
    for (const entry of entries) {
      const rect = entry.intersectionRect; // 相对于视口的位置
      // 即使内部元素滚动，这个位置也会自动更新
      rectsMap.set(element, rect);
    }
  }
  
  // 3. 更新轮廓位置
  updateOutlines(activeOutlines, outlineData);
};
```

**关键点：**
- `IntersectionObserver` 的 `intersectionRect` 是**相对于视口**的
- 即使内部元素滚动，只要组件在视口中的位置改变了，`IntersectionObserver` 会**自动更新**
- `flushOutlines` 定期执行，确保位置同步

#### 机制 2：updateOutlines 直接更新目标位置

```typescript
// packages/scan/src/new-outlines/canvas.ts
export const updateOutlines = (
  activeOutlines: Map<string, ActiveOutline>,
  outlines: OutlineData[],
) => {
  for (const { id, x, y, width, height } of outlines) {
    const existingOutline = activeOutlines.get(String(id));
    if (existingOutline) {
      // 直接更新目标位置（不是通过滚动增量）
      existingOutline.targetX = x;
      existingOutline.targetY = y;
      existingOutline.targetWidth = width;
      existingOutline.targetHeight = height;
    }
  }
};
```

**与 updateScroll 的区别：**

| 方式 | 触发时机 | 更新方式 | 适用场景 |
|------|----------|----------|----------|
| `updateScroll` | window 滚动时 | `targetY = y - deltaY`（增量更新） | window 滚动 |
| `updateOutlines` | 定期刷新时 | `targetY = y`（直接更新） | 内部元素滚动、组件位置变化 |

#### 完整流程对比

**场景 1：window 滚动**

```javascript
// 1. 用户滚动 window
window.scrollY += 50;

// 2. 触发 scroll 事件
window.addEventListener('scroll', () => {
  deltaY = 50;
  updateScroll(activeOutlines, 0, 50); // 增量更新
});

// 3. 更新轮廓
outline.targetY = outline.y - 50; // 平滑移动
```

**场景 2：内部元素滚动**

```javascript
// 1. 用户滚动内部容器
container.scrollTop += 50;
// window.scrollY 不变！

// 2. scroll 事件不触发（因为 window 没滚动）
// updateScroll 不会被调用

// 3. 但 IntersectionObserver 会自动更新组件位置
// entry.intersectionRect.y 会改变（相对于视口）

// 4. 定期刷新（每 32ms）
setInterval(() => {
  flushOutlines(); // 重新获取位置
});

// 5. updateOutlines 直接更新目标位置
outline.targetY = newY; // 直接设置为新位置
```

#### 性能考虑

**为什么需要两种机制？**

1. **window 滚动**：高频触发，使用增量更新更高效
2. **内部元素滚动**：无法监听，需要定期刷新
3. **组件位置变化**：可能由多种原因（动画、布局变化等），需要定期刷新

**优化策略：**

- **防抖**：window 滚动使用防抖，避免过度更新
- **定期刷新**：32ms 间隔，平衡性能和准确性
- **按需更新**：只在有轮廓时才刷新

#### 潜在问题和改进

**当前实现的限制：**

1. **延迟更新**：内部元素滚动后，最多延迟 32ms 才更新
2. **性能开销**：定期刷新所有轮廓，即使没有变化

**可能的改进方案：**

```typescript
// 方案 1：监听所有可滚动元素的滚动事件
document.addEventListener('scroll', (e) => {
  // 检查是否是内部元素滚动
  if (e.target !== window) {
    // 触发位置刷新
    flushOutlines();
  }
}, true); // 使用捕获阶段

// 方案 2：使用 MutationObserver 监听 DOM 变化
const observer = new MutationObserver(() => {
  flushOutlines();
});

// 方案 3：减少刷新频率（如果性能是问题）
setInterval(() => {
  flushOutlines();
}, 100); // 改为 100ms
```

**React Scan 的选择：**

- 使用定期刷新，简单可靠
- 32ms 间隔，对大多数场景足够快
- 避免复杂的滚动监听逻辑

#### 可视化示例

**场景：内部容器滚动**

```
┌─────────────────────────────────────────┐
│ window（未滚动，scrollY = 0）            │
│                                         │
│  ┌─────────────────────────┐           │
│  │ 容器（overflow: auto）    │           │
│  │ scrollTop = 0            │           │
│  │                         │           │
│  │  ┌─────────┐            │           │
│  │  │ 组件    │ ← 视口位置 (100, 200) │
│  │  └─────────┘            │           │
│  │     ↑                   │           │
│  │   轮廓位置 (100, 200) ✅│           │
│  │                         │           │
│  └─────────────────────────┘           │
│                                         │
└─────────────────────────────────────────┘

用户滚动容器 50px（容器 scrollTop = 50）

┌─────────────────────────────────────────┐
│ window（未滚动，scrollY = 0）            │
│                                         │
│  ┌─────────────────────────┐           │
│  │ 容器（overflow: auto）    │           │
│  │ scrollTop = 50           │           │
│  │                         │           │
│  │  ┌─────────┐            │           │
│  │  │ 组件    │ ← 视口位置 (100, 150) │
│  │  └─────────┘            │           │
│  │     ↑                   │           │
│  │   轮廓位置 (100, 200) ❌│           │
│  │                         │           │
│  └─────────────────────────┘           │
│                                         │
└─────────────────────────────────────────┘

window.scrollY 不变 → updateScroll 不触发
但 IntersectionObserver 会自动更新位置

定期刷新（32ms 后）

┌─────────────────────────────────────────┐
│ window（未滚动，scrollY = 0）            │
│                                         │
│  ┌─────────────────────────┐           │
│  │ 容器（overflow: auto）    │           │
│  │ scrollTop = 50           │           │
│  │                         │           │
│  │  ┌─────────┐            │           │
│  │  │ 组件    │ ← 视口位置 (100, 150) │
│  │  └─────────┘            │           │
│  │     ↑                   │           │
│  │   轮廓位置 (100, 150) ✅│           │
│  │                         │           │
│  └─────────────────────────┘           │
│                                         │
└─────────────────────────────────────────┘

flushOutlines() → updateOutlines() → 轮廓位置更新
```

**关键理解：**

1. **window 滚动**：`updateScroll` 立即响应，使用增量更新
2. **内部元素滚动**：`flushOutlines` 定期刷新，直接更新位置
3. **IntersectionObserver**：自动处理所有情况，位置始终准确
4. **延迟**：内部元素滚动最多延迟 32ms 更新（通常不明显）

### 5.3 完整流程

```javascript
// 1. 用户滚动
window.scrollY += 50; // 向下滚动 50px

// 2. 更新目标位置
outline.targetX = outline.x - 0;      // X 不变
outline.targetY = outline.y - 50;    // Y 减少 50px

// 3. 下一帧绘制时
outline.y = lerp(outline.y, outline.targetY);
// outline.y = lerp(200, 150)
// outline.y = 200 + (150 - 200) * 0.1 = 200 - 5 = 195

// 4. 继续动画，逐渐接近 150
// 第1帧：195
// 第2帧：190.5
// 第3帧：186.45
// ...
// 最终到达：150
```

**可视化：**
```
滚动前：
组件位置: (100, 200)
轮廓位置: (100, 200) ✅ 对齐

用户向下滚动 50px：
组件位置: (100, 150)
轮廓位置: (100, 200) ❌ 不对齐

更新目标位置：
轮廓目标: (100, 150)

平滑移动：
轮廓位置: (100, 200) → (100, 195) → (100, 190) → ... → (100, 150) ✅
```

---

## 六、完整示例代码

### 6.1 简单动画示例

```html
<!DOCTYPE html>
<html>
<head>
  <title>Canvas 动画示例</title>
</head>
<body>
  <canvas id="myCanvas" width="800" height="600"></canvas>
  
  <script>
    const canvas = document.getElementById('myCanvas');
    const ctx = canvas.getContext('2d');
    
    // 初始状态
    let x = 0;
    let y = 100;
    let targetX = 700;
    let targetY = 100;
    let frame = 0;
    const TOTAL_FRAMES = 45;
    
    // 线性插值函数
    const lerp = (start, end) => {
      return Math.floor(start + (end - start) * 0.1);
    };
    
    // 动画循环
    function animate() {
      // 1. 清空画布
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      
      // 2. 更新位置（线性插值）
      if (Math.abs(targetX - x) > 1) {
        x = lerp(x, targetX);
      }
      if (Math.abs(targetY - y) > 1) {
        y = lerp(y, targetY);
      }
      
      // 3. 计算透明度（淡出）
      const alpha = 1 - frame / TOTAL_FRAMES;
      frame++;
      
      // 4. 绘制矩形
      ctx.fillStyle = `rgba(115, 97, 230, ${alpha})`;
      ctx.fillRect(x, y, 100, 50);
      
      // 5. 绘制文本
      ctx.fillStyle = `rgba(255, 255, 255, ${alpha})`;
      ctx.font = '16px Arial';
      ctx.fillText('Moving', x + 10, y + 30);
      
      // 6. 继续动画
      if (frame < TOTAL_FRAMES) {
        requestAnimationFrame(animate);
      }
    }
    
    // 开始动画
    animate();
  </script>
</body>
</html>
```

### 6.2 React Scan 风格的示例

```typescript
// 模拟 React Scan 的轮廓绘制
interface ActiveOutline {
  id: number;
  x: number;
  y: number;
  width: number;
  height: number;
  targetX: number;
  targetY: number;
  frame: number;
}

const activeOutlines = new Map<string, ActiveOutline>();
const INTERPOLATION_SPEED = 0.1;
const TOTAL_FRAMES = 45;

// 线性插值
const lerp = (start: number, end: number) => {
  return Math.floor(start + (end - start) * INTERPOLATION_SPEED);
};

// 绘制函数
function drawCanvas(
  ctx: CanvasRenderingContext2D,
  canvas: HTMLCanvasElement,
  activeOutlines: Map<string, ActiveOutline>
): boolean {
  // 1. 清空画布
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  
  // 2. 处理每个轮廓
  for (const outline of activeOutlines.values()) {
    // 2.1 位置插值
    if (Math.abs(outline.targetX - outline.x) > 1) {
      outline.x = lerp(outline.x, outline.targetX);
    }
    if (Math.abs(outline.targetY - outline.y) > 1) {
      outline.y = lerp(outline.y, outline.targetY);
    }
    
    // 2.2 计算透明度
    const alpha = 1 - outline.frame / TOTAL_FRAMES;
    outline.frame++;
    
    // 2.3 绘制轮廓
    ctx.strokeStyle = `rgba(115, 97, 230, ${alpha})`;
    ctx.lineWidth = 2;
    ctx.strokeRect(outline.x, outline.y, outline.width, outline.height);
    
    // 2.4 填充半透明背景
    ctx.fillStyle = `rgba(115, 97, 230, ${alpha * 0.1})`;
    ctx.fillRect(outline.x, outline.y, outline.width, outline.height);
    
    // 2.5 清理完成的轮廓
    if (outline.frame > TOTAL_FRAMES) {
      activeOutlines.delete(String(outline.id));
    }
  }
  
  // 3. 返回是否还有轮廓
  return activeOutlines.size > 0;
}

// 动画循环
function animate() {
  const shouldContinue = drawCanvas(ctx, canvas, activeOutlines);
  if (shouldContinue) {
    requestAnimationFrame(animate);
  }
}

// 开始动画
requestAnimationFrame(animate);
```

---

## 七、常见问题

### Q1: 为什么用 `Math.floor`？

```typescript
const lerp = (start: number, end: number) => {
  return Math.floor(start + (end - start) * INTERPOLATION_SPEED);
};
```

**回答：**
- Canvas 坐标必须是整数（像素位置）
- `Math.floor` 向下取整，避免小数坐标
- 提升性能（整数运算更快）

### Q2: 为什么更新 `targetX` 而不是直接更新 `x`？

```typescript
// ✅ 正确：更新目标位置
outline.targetX = outline.x - deltaX;

// ❌ 错误：直接更新位置
outline.x = outline.x - deltaX;
```

**回答：**
- 更新 `targetX`：下一帧会**平滑移动**到新位置
- 直接更新 `x`：**瞬间跳转**，不流畅
- 平滑移动视觉效果更好

### Q3: 如何判断动画是否完成？

```typescript
// 方法1：检查是否接近目标
if (Math.abs(targetX - x) < 1) {
  // 到达目标
}

// 方法2：检查帧数
if (frame > TOTAL_FRAMES) {
  // 动画完成
}
```

### Q4: 如何控制动画速度？

```typescript
// 慢速（平滑）
const INTERPOLATION_SPEED = 0.05; // 每次移动 5%

// 中速（平衡）
const INTERPOLATION_SPEED = 0.1;  // 每次移动 10%

// 快速（响应快）
const INTERPOLATION_SPEED = 0.2;  // 每次移动 20%
```

### Q5: 如何暂停/恢复动画？

```typescript
let isPaused = false;

function animate() {
  if (isPaused) return; // 暂停时直接返回
  
  drawCanvas(ctx, canvas, activeOutlines);
  requestAnimationFrame(animate);
}

// 暂停
isPaused = true;

// 恢复
isPaused = false;
requestAnimationFrame(animate);
```

---

## 八、总结

### 核心概念

1. **Canvas 动画** = 不断清空和重绘
2. **requestAnimationFrame** = 动画循环引擎
3. **线性插值（Lerp）** = 平滑移动
4. **透明度渐变** = 淡出效果
5. **滚动处理** = 更新目标位置

### 关键公式

```typescript
// 线性插值
x = x + (targetX - x) * 0.1;

// 透明度渐变
alpha = 1 - frame / TOTAL_FRAMES;

// 动画循环
requestAnimationFrame(animate);
```

### 记忆要点

- **清空 → 更新 → 绘制 → 循环**
- **平滑移动**：用 lerp，不要直接赋值
- **淡出效果**：透明度从 1.0 到 0.0
- **滚动处理**：更新目标位置，让 lerp 平滑移动

---

**文档版本：** 1.0  
**最后更新：** 2025-01-XX  
**适用场景：** Canvas 动画学习、React Scan 原理理解

