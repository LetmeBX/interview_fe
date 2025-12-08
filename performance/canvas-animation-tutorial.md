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

### 5.1 滚动时的挑战

当用户滚动页面时：
- DOM 元素的位置改变了
- 但 Canvas 上的轮廓位置**不会自动改变**
- 需要**手动更新**轮廓位置

```javascript
// ❌ 问题：滚动后轮廓位置不对
// 组件在 (100, 200)
// 用户向下滚动 50px
// 轮廓还在 (100, 200)，但组件实际在 (100, 150)

// ✅ 解决：更新轮廓位置
// 轮廓从 (100, 200) 移动到 (100, 150)
```

### 5.2 React Scan 的实现

```typescript
// packages/scan/src/new-outlines/index.ts
// 监听滚动事件
window.addEventListener('scroll', () => {
  const deltaX = window.scrollX - lastScrollX;
  const deltaY = window.scrollY - lastScrollY;
  
  // 更新所有轮廓的目标位置
  updateScroll(activeOutlines, deltaX, deltaY);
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
- `deltaX/deltaY`：滚动的距离
- 更新 `targetX/targetY`（目标位置），不是 `x/y`（当前位置）
- 下一帧绘制时，`lerp` 会**平滑移动**到新位置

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

