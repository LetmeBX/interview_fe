# Jotai 依赖追踪逻辑 - 复述版

> 用通俗语言解释，便于记忆和复述

---

## 📋 整体架构

Jotai 的依赖追踪系统就像一个**智能的依赖关系管理器**，它需要：

1. **存储数据**：atom 的值
2. **记录依赖关系**：谁依赖谁
3. **追踪计算过程**：当前正在计算哪个 atom
4. **通知更新**：当依赖变化时，通知所有相关的 atom

---

## 🏗️ 第一部分：数据结构（构造函数）

```typescript
class AtomStore {
  constructor() {
    // 1. atomStateMap：存储每个 atom 的值
    // 就像一个大仓库，存放每个 atom 的实际数据
    this.atomStateMap = new WeakMap();
    
    // 2. dependencies：记录每个 atom 依赖哪些其他 atom
    // 就像"依赖清单"：userAtom 依赖 [userIdAtom]
    this.dependencies = new WeakMap();
    
    // 3. dependents：记录哪些 atom 依赖当前 atom
    // 就像"被依赖清单"：userIdAtom 被 [userAtom, postsAtom] 依赖
    this.dependents = new WeakMap();
    
    // 4. computingAtom：当前正在计算的 atom
    // 就像"正在工作的标记"，用来知道当前在计算哪个 atom
    this.computingAtom = null;
  }
}
```

**记忆要点：**
- `atomStateMap` = 仓库（存值）
- `dependencies` = 我的依赖清单（我依赖谁）
- `dependents` = 被依赖清单（谁依赖我）
- `computingAtom` = 工作标记（当前在算哪个）

---

## 📖 第二部分：读取 Atom（readAtom）

这是最核心的部分！让我用生活化的方式解释：

### 场景：读取 userAtom

```typescript
const userIdAtom = atom(1);
const userAtom = atom(async (get) => {
  const id = get(userIdAtom);  // 需要读取 userIdAtom
  return await api.getUser(id);
});
```

### 执行流程（用通俗语言）：

**步骤1：判断 atom 类型**

```typescript
readAtom(atom) {
  // 如果是原始 atom（有 init 属性），直接返回值
  if ('init' in atom) {
    return this.atomStateMap.get(atom)?.value ?? atom.init;
  }
  // 如果是派生 atom，继续下面的步骤
}
```

**理解：**
- 原始 atom = 有初始值的 atom，直接返回就行
- 派生 atom = 需要计算的 atom，要执行 read 函数

---

**步骤2：设置计算上下文**

```typescript
// 保存之前的计算上下文（如果有的话）
const prevComputing = this.computingAtom;

// ⭐ 关键：标记当前正在计算的是这个 atom
this.computingAtom = atom;
```

**理解：**
- 就像在桌子上放一个"正在工作"的牌子
- 告诉系统："我现在正在计算 userAtom，如果它读取其他 atom，记得记录依赖关系"

---

**步骤3：创建 get 函数（核心！）**

```typescript
const get = (a) => {
  // ⭐ 关键：如果当前有正在计算的 atom，记录依赖关系
  if (this.computingAtom) {
    // 情况：userAtom 正在计算，调用 get(userIdAtom)
    
    // 步骤3.1：记录"当前 atom 依赖 a"
    // 建立 dependencies[userAtom] = Set { userIdAtom }
    if (!this.dependencies.has(this.computingAtom)) {
      this.dependencies.set(this.computingAtom, new Set());
    }
    this.dependencies.get(this.computingAtom).add(a);
    // 结果：dependencies[userAtom] 现在包含 userIdAtom
    
    // 步骤3.2：记录"a 被当前 atom 依赖"（反向依赖）
    // 建立 dependents[userIdAtom] = Set { userAtom }
    if (!this.dependents.has(a)) {
      this.dependents.set(a, new Set());
    }
    this.dependents.get(a).add(this.computingAtom);
    // 结果：dependents[userIdAtom] 现在包含 userAtom
  }
  
  // 步骤3.3：递归读取依赖的 atom
  return this.readAtom(a);
  // 如果 a 是原始 atom，直接返回值
  // 如果 a 也是派生 atom，会递归执行这个过程
};
```

**理解：**
- `get` 函数就像一个"智能读取器"
- 每次调用 `get(某个atom)` 时：
  1. 检查当前是否有正在计算的 atom（`computingAtom`）
  2. 如果有，就记录依赖关系：
     - `dependencies[当前atom].add(被读取的atom)` = "我依赖它"
     - `dependents[被读取的atom].add(当前atom)` = "它被我依赖"
  3. 然后递归读取那个 atom 的值

**实际例子：**

```
读取 userAtom 时：
├─ computingAtom = userAtom（标记：正在计算 userAtom）
├─ 调用 userAtom.read(get)
│  └─ 在 read 函数中调用 get(userIdAtom)
│     ├─ 检查：computingAtom 存在（是 userAtom）
│     ├─ 记录：dependencies[userAtom].add(userIdAtom)
│     ├─ 记录：dependents[userIdAtom].add(userAtom)
│     └─ 递归：readAtom(userIdAtom) → 返回 1
└─ 返回用户数据
```

---

**步骤4：调用 atom 的 read 函数**

```typescript
// 调用 atom 的 read 函数，传入 get 函数
const value = atom.read(get);
// userAtom.read(get) 会执行：
//   const id = get(userIdAtom);
//   return await api.getUser(id);
```

**理解：**
- 执行用户定义的 read 函数
- read 函数中调用 `get()` 时，会自动记录依赖关系

---

**步骤5：缓存结果**

```typescript
// 把计算结果缓存起来，下次直接返回
const atomState = this.atomStateMap.get(atom) || {};
atomState.value = value;
this.atomStateMap.set(atom, atomState);

return value;
```

**理解：**
- 把计算结果存起来，避免重复计算
- 下次读取时，如果缓存还在，直接返回

---

**步骤6：恢复计算上下文**

```typescript
finally {
  // 恢复之前的计算上下文
  this.computingAtom = prevComputing;
}
```

**理解：**
- 就像工作完成后，把"正在工作"的牌子拿下来
- 恢复之前的状态（如果有嵌套计算的话）

---

## ✍️ 第三部分：更新 Atom（writeAtom）

当 atom 的值更新时，需要通知所有依赖它的 atom。

### 场景：更新 userIdAtom

```typescript
set(userIdAtom, 2);  // 更新 userIdAtom
```

### 执行流程：

**步骤1：更新 atom 的值**

```typescript
writeAtom(atom, value) {
  // 更新 atomStateMap 中的值
  const atomState = this.atomStateMap.get(atom) || {};
  atomState.value = value;
  this.atomStateMap.set(atom, atomState);
  // userIdAtom 的值从 1 变成 2
}
```

**理解：**
- 直接更新值，很简单

---

**步骤2：查找所有依赖这个 atom 的派生 atom**

```typescript
// ⭐ 关键：查找 dependents[userIdAtom]
// 之前记录过：dependents[userIdAtom] = Set { userAtom }
const dependents = this.dependents.get(atom);

if (dependents) {
  // 遍历所有依赖 userIdAtom 的 atom
  dependents.forEach((dependentAtom) => {
    // dependentAtom = userAtom
    
    // 步骤2.1：清除派生 atom 的缓存
    const dependentState = this.atomStateMap.get(dependentAtom);
    if (dependentState) {
      dependentState.value = undefined;  // 清除缓存
    }
    // 因为 userIdAtom 变了，userAtom 需要重新计算
    
    // 步骤2.2：通知订阅者更新
    this.notify(dependentAtom);
    // 通知所有订阅 userAtom 的组件："userAtom 需要重新计算了！"
  });
}
```

**理解：**
- 查找"谁依赖我"（dependents）
- 清除它们的缓存（因为依赖变了，需要重新计算）
- 通知它们更新

---

**步骤3：通知直接订阅这个 atom 的组件**

```typescript
// 通知直接订阅 userIdAtom 的组件
this.notify(atom);
// 如果有组件直接使用 userIdAtom，也要通知它们
```

**理解：**
- 有些组件可能直接订阅 userIdAtom，也要通知它们

---

## 📢 第四部分：通知机制（notify）

```typescript
notify(atom) {
  // 获取所有订阅这个 atom 的组件（监听者）
  const listeners = this.listeners.get(atom);
  if (listeners) {
    // 调用每个监听者的回调函数
    listeners.forEach((listener) => listener());
    // 这个回调函数会触发 React 重新渲染
  }
}
```

**理解：**
- `listeners` 是组件的回调函数列表
- 调用回调函数 → React 重新执行快照函数 → 触发重新渲染

---

## 🔄 完整流程示例

让我用一个完整的例子演示整个过程：

```typescript
// 定义 atoms
const userIdAtom = atom(1);
const userAtom = atom(async (get) => {
  const id = get(userIdAtom);
  return await api.getUser(id);
});
const postsAtom = atom(async (get) => {
  const user = await get(userAtom);
  return await api.getPosts(user.id);
});
```

### 时刻1：组件读取 postsAtom

```
1. 调用 readAtom(postsAtom)
   │
   ├─ 步骤1：判断是派生 atom，继续
   │
   ├─ 步骤2：设置 computingAtom = postsAtom
   │
   ├─ 步骤3：创建 get 函数
   │
   ├─ 步骤4：调用 postsAtom.read(get)
   │  └─ 在 read 中调用 get(userAtom)
   │     ├─ 记录依赖：dependencies[postsAtom].add(userAtom)
   │     ├─ 记录反向：dependents[userAtom].add(postsAtom)
   │     └─ 递归 readAtom(userAtom)
   │        ├─ 设置 computingAtom = userAtom
   │        ├─ 调用 userAtom.read(get)
   │        │  └─ 在 read 中调用 get(userIdAtom)
   │        │     ├─ 记录依赖：dependencies[userAtom].add(userIdAtom)
   │        │     ├─ 记录反向：dependents[userIdAtom].add(userAtom)
   │        │     └─ 递归 readAtom(userIdAtom) → 返回 1
   │        └─ 返回用户数据
   │
   └─ 步骤5：缓存结果，返回帖子数据

最终依赖图：
dependencies[postsAtom] = { userAtom }
dependencies[userAtom] = { userIdAtom }
dependents[userIdAtom] = { userAtom }
dependents[userAtom] = { postsAtom }
```

### 时刻2：更新 userIdAtom

```
1. 调用 writeAtom(userIdAtom, 2)
   │
   ├─ 步骤1：更新值 atomStateMap[userIdAtom] = 2
   │
   ├─ 步骤2：查找 dependents[userIdAtom] = { userAtom }
   │  └─ 遍历每个依赖的 atom（userAtom）
   │     ├─ 清除缓存：atomStateMap[userAtom].value = undefined
   │     └─ 通知：notify(userAtom)
   │        └─ 调用 listeners[userAtom] 中的回调函数
   │           └─ React 重新执行快照函数
   │              └─ 重新计算 userAtom（因为缓存被清除）
   │                 └─ 触发组件重新渲染
   │
   └─ 步骤3：通知直接订阅 userIdAtom 的组件
      └─ notify(userIdAtom)
```

### 时刻3：userAtom 重新计算时

```
因为 userAtom 的缓存被清除了，当组件重新读取时：
├─ readAtom(userAtom)
├─ 发现缓存是 undefined，需要重新计算
├─ 调用 get(userIdAtom) → 得到新值 2
├─ 重新计算用户数据
└─ 因为 userAtom 变了，postsAtom 也会被通知更新
```

---

## 🎯 复述要点总结

### 核心数据结构（4个）

1. **atomStateMap**：存储每个 atom 的值（仓库）
2. **dependencies**：记录每个 atom 依赖哪些 atom（我的依赖清单）
3. **dependents**：记录哪些 atom 依赖当前 atom（被依赖清单）
4. **computingAtom**：当前正在计算的 atom（工作标记）

### readAtom 的核心逻辑（6步）

1. **判断类型**：原始 atom 直接返回，派生 atom 继续
2. **设置上下文**：标记 `computingAtom = 当前atom`
3. **创建 get 函数**：
   - 检查是否有 `computingAtom`
   - 如果有，记录双向依赖关系
   - 递归读取依赖的 atom
4. **调用 read**：执行用户定义的 read 函数
5. **缓存结果**：把计算结果存起来
6. **恢复上下文**：恢复之前的 `computingAtom`

### writeAtom 的核心逻辑（3步）

1. **更新值**：直接更新 atomStateMap
2. **查找依赖**：通过 `dependents` 找到所有依赖这个 atom 的派生 atom
   - 清除它们的缓存
   - 通知它们更新
3. **通知组件**：通知直接订阅这个 atom 的组件

### 关键记忆点

- **依赖追踪**：通过 `computingAtom` 标记当前计算的 atom，在 `get()` 函数中记录依赖
- **双向记录**：同时记录 `dependencies`（我依赖谁）和 `dependents`（谁依赖我）
- **缓存机制**：计算结果会被缓存，依赖变化时清除缓存
- **通知机制**：通过 `dependents` 找到所有需要更新的 atom，通知它们的订阅者

---

## 💡 面试复述模板

**当被问到"Jotai 的依赖追踪是如何实现的"时：**

1. **先说整体**：Jotai 使用依赖图来追踪 atom 之间的依赖关系

2. **数据结构**：
   - `atomStateMap` 存储值
   - `dependencies` 记录"我依赖谁"
   - `dependents` 记录"谁依赖我"
   - `computingAtom` 标记当前正在计算的 atom

3. **读取过程**：
   - 设置 `computingAtom` 标记当前 atom
   - 创建 `get` 函数，调用时自动记录依赖关系
   - 执行 read 函数，缓存结果

4. **更新过程**：
   - 更新值
   - 通过 `dependents` 找到所有依赖的 atom
   - 清除缓存，通知更新

5. **关键点**：依赖关系是在运行时动态建立的，通过 `computingAtom` 和 `get` 函数实现

---

*祝面试顺利！* 🎉


