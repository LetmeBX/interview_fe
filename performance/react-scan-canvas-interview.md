# React Scan Canvas 绘制系统 - 面试版

## 📋 目录

- [一、30秒概述](#一30秒概述)
- [二、核心实现（2分钟）](#二核心实现2分钟)
- [三、技术亮点](#三技术亮点)
- [四、常见面试问题](#四常见面试问题)
- [五、一句话总结](#五一句话总结)

---

## 一、30秒概述

### 功能定位

React Scan 的 Canvas 绘制系统负责**实时绘制组件轮廓和标签**，让开发者直观看到哪些组件正在渲染。

### 核心能力

- ✅ 实时绘制组件轮廓（紫色边框 + 半透明填充）
- ✅ 显示组件名称和渲染次数标签
- ✅ 平滑动画效果（淡入淡出、位置插值）
- ✅ 性能优化（Worker 线程绘制）

### 技术选型

**为什么用 Canvas？**
- 性能好：GPU 加速，适合频繁更新
- 不影响页面：覆盖层，不干扰布局和事件
- 支持 Worker：可以在后台线程绘制

---

## 二、核心实现（2分钟）

### 2.1 架构设计

**双模式支持：**

```typescript
// 模式1：Worker 线程（优先）
const offscreenCanvas = canvas.transferControlToOffscreen();
worker.postMessage({ canvas: offscreenCanvas });

// 模式2：主线程（降级）
const ctx = canvas.getContext('2d');
drawCanvas(ctx, canvas, dpr, activeOutlines);
```

**设计思路：**
- 优先使用 Worker，避免阻塞主线程
- 降级到主线程，保证兼容性

### 2.2 绘制流程

```typescript
const drawCanvas = (ctx, canvas, dpr, activeOutlines) => {
  // 1. 清空画布
  ctx.clearRect(0, 0, canvas.width / dpr, canvas.height / dpr);
  
  // 2. 处理动画插值
  for (const outline of activeOutlines.values()) {
    outline.x = lerp(outline.x, outline.targetX); // 平滑移动
    const alpha = 1 - outline.frame / 45; // 淡出效果
    outline.frame++;
  }
  
  // 3. 绘制轮廓
  ctx.strokeStyle = `rgba(115,97,230,${alpha})`;
  ctx.strokeRect(x, y, width, height);
  
  // 4. 绘制标签
  ctx.fillText('Button ×3', x, y);
  
  // 5. 返回是否继续
  return activeOutlines.size > 0;
};
```

### 2.3 动画循环

```typescript
const draw = () => {
  const shouldContinue = drawCanvas(ctx, canvas, dpr, activeOutlines);
  if (shouldContinue) {
    requestAnimationFrame(draw); // 继续下一帧
  } else {
    animationFrameId = null; // 停止动画
  }
};
```

**关键点：**
- 使用 `requestAnimationFrame` 实现 60fps
- 按需绘制：有轮廓才继续

---

## 三、技术亮点

### 1. Worker 线程绘制

```typescript
const offscreenCanvas = canvas.transferControlToOffscreen();
worker.postMessage({ canvas: offscreenCanvas });
```

**优势：**
- 不阻塞主线程
- 主线程专注于应用逻辑
- 提升整体性能

### 2. 动画系统

**线性插值（平滑移动）：**
```typescript
const lerp = (start, end) => {
  return Math.floor(start + (end - start) * 0.1);
};
```

**透明度渐变（淡出）：**
```typescript
const alpha = 1 - frame / 45; // 45 帧后完全淡出
```

### 3. 性能优化

- **轮廓合并**：减少重复绘制
- **标签合并**：避免重叠标签
- **按需绘制**：无轮廓时停止动画

---

## 四、常见面试问题

### Q1: 为什么用 Canvas 而不是 DOM？

**回答模板：**

> "React Scan 需要实时绘制组件轮廓，性能要求很高。Canvas 相比 DOM 有几个优势：
>
> 1. **性能更好**：Canvas 绘制在 GPU 上执行，速度快。如果用 DOM，需要创建大量元素，触发重排重绘，性能差。
>
> 2. **不影响页面**：Canvas 是覆盖层，不干扰页面布局和事件。
>
> 3. **支持 Worker**：Canvas 可以在 Worker 线程中绘制，不阻塞主线程。DOM 无法在 Worker 中使用。
>
> 4. **适合动画**：Canvas 适合频繁更新的动画场景，React Scan 需要 60fps 的动画效果。
>
> 当然，Canvas 也有局限性（无法直接绑定事件、SEO 不友好），但在这个场景下，性能优势更重要。"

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

### Q6: Canvas vs DOM 性能对比？

**回答：**

| 方式 | 1000 次绘制耗时 | 内存占用 | 是否阻塞主线程 |
|------|----------------|----------|----------------|
| DOM | ~50-100ms | 高（每个元素） | 是 |
| Canvas | ~5-10ms | 低（单个元素） | 否（可用 Worker） |

**场景对比：**
- DOM：需要创建 100 个元素 = 100 次 DOM 操作 = 触发 100 次重排重绘
- Canvas：只需要一个元素，批量绘制，性能好

### Q7: Canvas 的适用场景？

**回答：**

**✅ 适合：**
- 实时动画（React Scan、游戏）
- 数据可视化（图表）
- 大量图形绘制

**❌ 不适合：**
- 需要交互的 UI 元素（用 DOM）
- 简单静态图形（用 CSS）
- 需要 SEO 的内容（用 DOM）

---

## 五、一句话总结

> "React Scan 的 Canvas 绘制系统通过 Worker 线程绘制组件轮廓，使用线性插值和透明度渐变实现平滑动画，并通过轮廓合并和按需绘制优化性能，让开发者直观看到组件渲染情况。"

---

## 六、记忆要点

### 核心概念

1. **Canvas**：HTML5 绘图 API，性能好，适合动画
2. **Worker**：后台线程，不阻塞主线程
3. **动画**：线性插值 + 透明度渐变 + requestAnimationFrame
4. **优化**：轮廓合并、按需绘制

### 技术栈

- Canvas API：`getContext('2d')`
- OffscreenCanvas：`transferControlToOffscreen()`
- Web Worker：`new Worker()`
- requestAnimationFrame：60fps 动画循环

### 关键数据

- 45 帧淡出（约 0.75 秒）
- 60fps 动画
- 16ms 防抖（约 60fps）

---

## 七、加分项

如果面试官深入问，可以补充：

### 1. 为什么选择 45 帧淡出？

> "45 帧约等于 0.75 秒（60fps），这个时长既能让人看清组件轮廓，又不会停留太久影响体验。"

### 2. 如何处理高 DPR 屏幕？

```typescript
const dpr = Math.min(window.devicePixelRatio || 1, 2);
ctx.scale(dpr, dpr);
```

> "限制最大 DPR 为 2，平衡清晰度和性能。"

### 3. 标签文本如何优化？

> "通过以下方式优化：
> 1. 限制最大长度：40 字符
> 2. 超出部分用 `…` 省略
> 3. 按渲染次数排序，优先显示高频组件
> 4. 合并重叠标签，减少绘制次数"

---

## 八、实战演练

### 准备一个完整案例

**问题：** 页面在某个操作下卡顿

**使用 React Scan：** 发现某个组件频繁渲染

**分析原因：** Props 引用变化 / State 变化 / Context 变化

**优化方案：** useCallback / useMemo / 拆分 Context

**效果验证：** 性能提升 X%，用户体验改善

---

## 九、面试策略

### 1. 开场强调实际应用
- 先讲遇到的问题和使用场景
- 再讲工具原理

### 2. 展示问题解决能力
- 准备 2-3 个实际优化案例
- 说明问题 → 发现 → 解决 → 效果

### 3. 展示技术深度
- 理解 Canvas vs DOM 的区别
- 理解 Worker 的作用
- 能解释为什么这样设计

### 4. 保持谦虚
- 强调是学习和实践的过程
- 承认还有更多需要学习的地方

---

**文档版本：** 1.0（面试版）  
**最后更新：** 2025-01-XX  
**适用场景：** 技术面试、技术分享

