# Relyt Console 前端状态管理完整方案

> 文档版本：1.0  
> 更新日期：2025-12-04  
> 作者：AI Assistant

---

## 目录

1. [方案概述](#一方案概述)
2. [核心概念解释](#二核心概念解释)
3. [文件结构](#三文件结构)
4. [完整代码实现](#四完整代码实现)
5. [数据流详解](#五数据流详解)
6. [组件使用示例](#六组件使用示例)
7. [迁移指南](#七迁移指南)
8. [FAQ](#八faq)

---

## 一、方案概述

### 1.1 当前问题

```
问题：同一份 compute usage 数据被多个页面重复请求

页面 A (项目详情页)  ──→ GET /api/projects/xxx ──→ 返回 usage ──→ 后端调用 getUsage()
页面 B (分支详情页)  ──→ GET /api/branches/xxx ──→ 返回 usage ──→ 后端调用 getUsage()  
页面 C (使用量页面)  ──→ GET /api/usage/xxx    ──→ 返回 usage ──→ 后端调用 getUsage()

结果：同一个 compute 的 usage 被查询了 3 次！
```

### 1.2 解决方案

```
解决：将 compute 数据存入统一的 Store，所有页面从 Store 读取

页面 A 首次访问 ──→ API 请求 ──→ 数据存入 Store
                                       ↓
页面 B 访问 ──→ 检查 Store 有数据 ──→ 直接使用，不请求
                                       ↓
页面 C 访问 ──→ 检查 Store 有数据 ──→ 直接使用，不请求
```

### 1.3 技术选型

| 职责 | 技术 | 说明 |
|------|------|------|
| API 数据获取 | TanStack Query | 已有，负责发请求、缓存响应 |
| 规范化存储 | Zustand | 新增，负责跨组件共享 compute 状态 |
| 派生数据计算 | 自定义 Hooks | 从 Store 计算汇总数据 |

---

## 二、核心概念解释

### 2.1 什么是"规范化存储"？

**非规范化（当前）**：
```typescript
// 每个 API 返回嵌套的数据结构
const branchA = {
  id: 'branch-1',
  computes: [
    { id: 'compute-1', usage: { cpu: 100 } },
    { id: 'compute-2', usage: { cpu: 200 } }
  ]
}

const branchB = {
  id: 'branch-2', 
  computes: [
    { id: 'compute-1', usage: { cpu: 100 } },  // 重复！
    { id: 'compute-3', usage: { cpu: 300 } }
  ]
}
// 问题：compute-1 的数据存了两份，如果更新一处，另一处不会同步
```

**规范化（目标）**：
```typescript
// Store 中以 ID 为 key 扁平存储
const computeStore = {
  'compute-1': { id: 'compute-1', usage: { cpu: 100 } },
  'compute-2': { id: 'compute-2', usage: { cpu: 200 } },
  'compute-3': { id: 'compute-3', usage: { cpu: 300 } }
}
// 优点：每个 compute 只存一份，更新一处全局同步
```

### 2.2 TanStack Query vs Zustand 分工

```
┌─────────────────────────────────────────────────────────────┐
│                    TanStack Query                            │
│  职责：                                                      │
│  - 发送 API 请求                                             │
│  - 缓存 API 响应（按 queryKey）                              │
│  - 处理 loading/error 状态                                   │
│  - 自动重新获取（staleTime 过期后）                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ API 响应中的 computes 数据
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Zustand Store                           │
│  职责：                                                      │
│  - 规范化存储 compute 数据                                   │
│  - 跨组件共享状态                                            │
│  - 提供快速查询接口                                          │
│  - 派生数据计算（汇总 usage）                                │
└─────────────────────────────────────────────────────────────┘
```

---

## 三、文件结构

```
relyt-console/
├── stores/                              # 【新建目录】状态存储
│   ├── index.ts                         # 导出所有 stores
│   └── compute-store.ts                 # Compute 状态存储
│
├── lib/
│   ├── react-query.ts                   # 【修改】添加新的 queryKeys
│   └── query-keys.ts                    # 【新建】统一的 queryKey 工厂
│
├── hooks/
│   ├── api/
│   │   ├── useBranches.ts               # 【修改】集成 store 同步
│   │   ├── useProjects.ts               # 【修改】集成 store 同步
│   │   ├── useUsage.ts                  # 【可删除】功能合并到 store
│   │   └── useComputes.ts               # 【修改】集成 store
│   │
│   └── useComputeSelectors.ts           # 【新建】从 store 读取数据
│
├── components/
│   └── providers.tsx                    # 【修改】无需改动，Zustand 自动工作
│
└── types/
    └── compute.ts                       # 【新建】Compute 相关类型定义
```

---

## 四、完整代码实现

### 4.1 类型定义

```typescript
// types/compute.ts - 【新建文件】

/**
 * Compute 使用量数据
 */
export interface ComputeUsage {
  /** CPU 使用秒数 */
  total_cpu_secs: number;
  /** 存储使用字节数 */
  total_storage_bytes: number;
  /** 总时间跨度秒数 */
  total_time_span_secs: number;
  /** 统计月份 */
  month?: string;
  /** 业务 ID */
  biz_id?: string;
}

/**
 * Compute 状态枚举
 */
export type ComputeStatus = 
  | 'CREATING'   // 创建中
  | 'ACTIVE'     // 运行中
  | 'STOPPED'    // 已停止
  | 'ERROR'      // 错误
  | 'DELETED'    // 已删除
  | 'active'     // 兼容小写
  | 'creating'
  | 'stopped'
  | 'error'
  | 'deleted';

/**
 * Store 中存储的 Compute 状态
 */
export interface ComputeState {
  /** Compute ID (数据库主键) */
  id: string;
  /** Compute slug (URL 友好标识) */
  slug: string;
  /** 业务 ID (用于调用远程 API) */
  bizId: number;
  /** Compute 类型 */
  computeType: 'primary' | 'replica' | string;
  /** 当前状态 */
  status: ComputeStatus;
  /** 使用量数据 */
  usage: ComputeUsage | null;
  /** 主机地址 */
  host?: string;
  /** Pooler 主机地址 */
  poolerHost?: string;
  /** 所属 Branch ID */
  branchId?: string;
  /** 所属 Branch Slug */
  branchSlug?: string;
  /** 所属 Project Slug */
  projectSlug?: string;
  /** 数据最后更新时间戳 */
  lastUpdated: number;
  /** 创建时间 */
  createdAt?: string;
}

/**
 * 汇总的使用量数据
 */
export interface AggregatedUsage {
  total_cpu_secs: number;
  total_storage_bytes: number;
  total_time_span_secs: number;
  /** 汇总的 compute 数量 */
  computeCount: number;
}
```

---

### 4.2 Zustand Store

```typescript
// stores/compute-store.ts - 【新建文件】

import { create } from 'zustand';
import { devtools } from 'zustand/middleware';
import type { ComputeState, ComputeUsage, AggregatedUsage } from '@/types/compute';

// ============================================================================
// Store 接口定义
// ============================================================================

interface ComputeStoreState {
  /**
   * 规范化存储：以 computeId 为 key
   * 例如：{ 'compute-123': { id: 'compute-123', status: 'ACTIVE', ... } }
   */
  computes: Record<string, ComputeState>;
  
  /**
   * 记录哪些数据正在加载中
   * 用于避免重复请求
   */
  loadingIds: Set<string>;
}

interface ComputeStoreActions {
  // ========== 写入操作 ==========
  
  /**
   * 设置单个 compute 数据
   * @param compute - Compute 状态对象
   */
  setCompute: (compute: ComputeState) => void;
  
  /**
   * 批量设置 compute 数据
   * @param computes - Compute 状态对象数组
   */
  setComputes: (computes: ComputeState[]) => void;
  
  /**
   * 仅更新 compute 的 usage 数据
   * @param computeId - Compute ID
   * @param usage - 新的 usage 数据
   */
  updateUsage: (computeId: string, usage: ComputeUsage) => void;
  
  /**
   * 仅更新 compute 的 status
   * @param computeId - Compute ID
   * @param status - 新的状态
   */
  updateStatus: (computeId: string, status: ComputeState['status']) => void;
  
  /**
   * 删除 compute 数据
   * @param computeId - Compute ID
   */
  removeCompute: (computeId: string) => void;
  
  /**
   * 清空所有数据
   */
  clearAll: () => void;
  
  /**
   * 标记某个 compute 正在加载
   */
  setLoading: (computeId: string, loading: boolean) => void;
}

// 组合类型
type ComputeStore = ComputeStoreState & ComputeStoreActions;

// ============================================================================
// Store 实现
// ============================================================================

export const useComputeStore = create<ComputeStore>()(
  devtools(
    (set, get) => ({
      // ========== 初始状态 ==========
      computes: {},
      loadingIds: new Set(),

      // ========== Actions ==========
      
      setCompute: (compute) => {
        set(
          (state) => ({
            computes: {
              ...state.computes,
              [compute.id]: {
                ...compute,
                lastUpdated: Date.now(),
              },
            },
          }),
          false, // 不替换整个 state
          'setCompute' // action 名称（用于 devtools）
        );
      },

      setComputes: (computes) => {
        set(
          (state) => {
            const newComputes = { ...state.computes };
            const now = Date.now();
            
            computes.forEach((compute) => {
              // 只更新有变化的数据，保留已有的完整数据
              const existing = newComputes[compute.id];
              newComputes[compute.id] = {
                ...existing,
                ...compute,
                // 如果新数据没有 usage 但旧数据有，保留旧的
                usage: compute.usage ?? existing?.usage ?? null,
                lastUpdated: now,
              };
            });
            
            return { computes: newComputes };
          },
          false,
          'setComputes'
        );
      },

      updateUsage: (computeId, usage) => {
        set(
          (state) => {
            const existing = state.computes[computeId];
            if (!existing) {
              console.warn(`[ComputeStore] Cannot update usage: compute ${computeId} not found`);
              return state;
            }
            
            return {
              computes: {
                ...state.computes,
                [computeId]: {
                  ...existing,
                  usage,
                  lastUpdated: Date.now(),
                },
              },
            };
          },
          false,
          'updateUsage'
        );
      },

      updateStatus: (computeId, status) => {
        set(
          (state) => {
            const existing = state.computes[computeId];
            if (!existing) {
              console.warn(`[ComputeStore] Cannot update status: compute ${computeId} not found`);
              return state;
            }
            
            return {
              computes: {
                ...state.computes,
                [computeId]: {
                  ...existing,
                  status,
                  lastUpdated: Date.now(),
                },
              },
            };
          },
          false,
          'updateStatus'
        );
      },

      removeCompute: (computeId) => {
        set(
          (state) => {
            const { [computeId]: removed, ...rest } = state.computes;
            return { computes: rest };
          },
          false,
          'removeCompute'
        );
      },

      clearAll: () => {
        set({ computes: {}, loadingIds: new Set() }, false, 'clearAll');
      },

      setLoading: (computeId, loading) => {
        set(
          (state) => {
            const newLoadingIds = new Set(state.loadingIds);
            if (loading) {
              newLoadingIds.add(computeId);
            } else {
              newLoadingIds.delete(computeId);
            }
            return { loadingIds: newLoadingIds };
          },
          false,
          'setLoading'
        );
      },
    }),
    {
      name: 'compute-store', // DevTools 中显示的名称
      enabled: process.env.NODE_ENV === 'development',
    }
  )
);

// ============================================================================
// Selector 函数（用于优化渲染性能）
// ============================================================================

/**
 * 获取单个 compute
 */
export const selectCompute = (state: ComputeStore, computeId: string) => 
  state.computes[computeId];

/**
 * 获取多个 compute
 */
export const selectComputes = (state: ComputeStore, computeIds: string[]) => 
  computeIds.map(id => state.computes[id]).filter(Boolean);

/**
 * 获取某个 branch 下的所有 computes
 */
export const selectComputesByBranch = (state: ComputeStore, branchSlug: string) =>
  Object.values(state.computes).filter(c => c.branchSlug === branchSlug);

/**
 * 获取某个 project 下的所有 computes
 */
export const selectComputesByProject = (state: ComputeStore, projectSlug: string) =>
  Object.values(state.computes).filter(c => c.projectSlug === projectSlug);

/**
 * 检查 compute 是否正在加载
 */
export const selectIsLoading = (state: ComputeStore, computeId: string) =>
  state.loadingIds.has(computeId);
```

---

### 4.3 Store 导出文件

```typescript
// stores/index.ts - 【新建文件】

export { 
  useComputeStore,
  selectCompute,
  selectComputes,
  selectComputesByBranch,
  selectComputesByProject,
  selectIsLoading,
} from './compute-store';

export type { ComputeState, ComputeUsage, AggregatedUsage } from '@/types/compute';
```

---

### 4.4 统一的 QueryKeys

```typescript
// lib/query-keys.ts - 【新建文件】

/**
 * 统一的 Query Key 工厂
 * 
 * 设计原则：
 * 1. 层级结构：从大到小 [实体类型, 操作类型, ...参数]
 * 2. 可预测性：相同参数生成相同的 key
 * 3. 可失效性：可以按层级失效缓存
 * 
 * 使用示例：
 * - queryKeys.projects.detail('my-project') => ['projects', 'detail', 'my-project']
 * - queryKeys.branches.detail('my-project', 'main') => ['branches', 'detail', 'my-project', 'main']
 */
export const queryKeys = {
  // ========== 组织 ==========
  organizations: {
    all: ['organizations'] as const,
    lists: () => [...queryKeys.organizations.all, 'list'] as const,
    list: (filters?: Record<string, any>) => 
      [...queryKeys.organizations.lists(), filters] as const,
    details: () => [...queryKeys.organizations.all, 'detail'] as const,
    detail: (slug: string) => 
      [...queryKeys.organizations.details(), slug] as const,
    usage: (slug: string) => 
      [...queryKeys.organizations.all, 'usage', slug] as const,
  },

  // ========== 项目 ==========
  projects: {
    all: ['projects'] as const,
    lists: () => [...queryKeys.projects.all, 'list'] as const,
    list: (filters?: { orgSlug?: string }) => 
      [...queryKeys.projects.lists(), filters] as const,
    details: () => [...queryKeys.projects.all, 'detail'] as const,
    detail: (slug: string) => 
      [...queryKeys.projects.details(), slug] as const,
    // 项目级别的 usage（聚合数据）
    usage: (slug: string) => 
      [...queryKeys.projects.all, 'usage', slug] as const,
  },

  // ========== 分支 ==========
  branches: {
    all: ['branches'] as const,
    lists: () => [...queryKeys.branches.all, 'list'] as const,
    list: (projectSlug: string) => 
      [...queryKeys.branches.lists(), projectSlug] as const,
    details: () => [...queryKeys.branches.all, 'detail'] as const,
    detail: (projectSlug: string, branchSlug: string) => 
      [...queryKeys.branches.details(), projectSlug, branchSlug] as const,
    // 分支级别的 usage（聚合数据）
    usage: (projectSlug: string, branchSlug: string) => 
      [...queryKeys.branches.all, 'usage', projectSlug, branchSlug] as const,
  },

  // ========== Compute（核心改动）==========
  computes: {
    all: ['computes'] as const,
    
    // 单个 compute 详情
    details: () => [...queryKeys.computes.all, 'detail'] as const,
    detail: (computeId: string) => 
      [...queryKeys.computes.details(), computeId] as const,
    
    // 单个 compute 的 usage（独立缓存，可单独刷新）
    usages: () => [...queryKeys.computes.all, 'usage'] as const,
    usage: (computeId: string) => 
      [...queryKeys.computes.usages(), computeId] as const,
    
    // 单个 compute 的 status（独立缓存，可单独刷新）
    statuses: () => [...queryKeys.computes.all, 'status'] as const,
    status: (computeId: string) => 
      [...queryKeys.computes.statuses(), computeId] as const,
    
    // 按 branch 查询 computes 列表
    listByBranch: (projectSlug: string, branchSlug: string) => 
      [...queryKeys.computes.all, 'list', 'branch', projectSlug, branchSlug] as const,
    
    // 按 project 查询 computes 列表
    listByProject: (projectSlug: string) => 
      [...queryKeys.computes.all, 'list', 'project', projectSlug] as const,
  },

  // ========== 用户 ==========
  users: {
    all: ['users'] as const,
    profile: () => [...queryKeys.users.all, 'profile'] as const,
    apiKeys: () => [...queryKeys.users.all, 'api-keys'] as const,
  },

  // ========== 查询 ==========
  queries: {
    all: ['queries'] as const,
    active: (branchSlug: string) => 
      [...queryKeys.queries.all, 'active', branchSlug] as const,
    history: (branchSlug: string) => 
      [...queryKeys.queries.all, 'history', branchSlug] as const,
  },

  // ========== 指标 ==========
  metrics: {
    all: ['metrics'] as const,
    byCompute: (computeId: string, timeRange: string) => 
      [...queryKeys.metrics.all, computeId, timeRange] as const,
  },
} as const;

// 类型导出（用于 TypeScript 类型推断）
export type QueryKeys = typeof queryKeys;
```

---

### 4.5 Compute 数据选择器 Hooks

```typescript
// hooks/useComputeSelectors.ts - 【新建文件】

import { useMemo } from 'react';
import { useComputeStore, selectCompute, selectComputes } from '@/stores/compute-store';
import type { ComputeState, ComputeUsage, AggregatedUsage } from '@/types/compute';

// ============================================================================
// 基础选择器
// ============================================================================

/**
 * 获取单个 compute 的完整状态
 * 
 * @example
 * const compute = useCompute('compute-123');
 * console.log(compute?.status); // 'ACTIVE'
 */
export function useCompute(computeId: string | undefined): ComputeState | undefined {
  return useComputeStore((state) => 
    computeId ? selectCompute(state, computeId) : undefined
  );
}

/**
 * 获取单个 compute 的状态
 * 
 * @example
 * const status = useComputeStatus('compute-123');
 * console.log(status); // 'ACTIVE'
 */
export function useComputeStatus(computeId: string | undefined): ComputeState['status'] | undefined {
  return useComputeStore((state) => 
    computeId ? state.computes[computeId]?.status : undefined
  );
}

/**
 * 获取单个 compute 的 usage
 * 
 * @example
 * const usage = useComputeUsage('compute-123');
 * console.log(usage?.total_cpu_secs); // 3600
 */
export function useComputeUsageFromStore(computeId: string | undefined): ComputeUsage | null | undefined {
  return useComputeStore((state) => 
    computeId ? state.computes[computeId]?.usage : undefined
  );
}

/**
 * 批量获取多个 computes
 * 
 * @example
 * const computes = useComputesByIds(['compute-1', 'compute-2']);
 */
export function useComputesByIds(computeIds: string[]): ComputeState[] {
  return useComputeStore((state) => selectComputes(state, computeIds));
}

// ============================================================================
// 聚合选择器
// ============================================================================

/**
 * 汇总多个 computes 的 usage
 * 
 * @example
 * const aggregated = useAggregatedUsage(['compute-1', 'compute-2']);
 * console.log(aggregated.total_cpu_secs); // 7200
 */
export function useAggregatedUsage(computeIds: string[]): AggregatedUsage {
  const computes = useComputeStore((state) => selectComputes(state, computeIds));

  return useMemo(() => {
    const initial: AggregatedUsage = {
      total_cpu_secs: 0,
      total_storage_bytes: 0,
      total_time_span_secs: 0,
      computeCount: 0,
    };

    return computes.reduce((acc, compute) => {
      if (compute?.usage) {
        acc.total_cpu_secs += compute.usage.total_cpu_secs || 0;
        acc.total_storage_bytes += compute.usage.total_storage_bytes || 0;
        acc.total_time_span_secs += compute.usage.total_time_span_secs || 0;
        acc.computeCount += 1;
      }
      return acc;
    }, initial);
  }, [computes]);
}

/**
 * 从 branches 数据中提取所有 compute IDs 并汇总 usage
 * 
 * @example
 * // 在项目详情页使用
 * const { data: project } = useProject('my-project');
 * const aggregated = useBranchesAggregatedUsage(project?.branches);
 */
export function useBranchesAggregatedUsage(
  branches: Array<{ computes?: Array<{ id: string }> }> | undefined
): AggregatedUsage {
  const computeIds = useMemo(() => {
    if (!branches) return [];
    return branches.flatMap((b) => b.computes?.map((c) => c.id) || []);
  }, [branches]);

  return useAggregatedUsage(computeIds);
}

/**
 * 检查是否所有 computes 都有 usage 数据
 * 用于判断是否需要加载数据
 * 
 * @example
 * const { hasAllUsage, missingIds } = useComputesUsageStatus(['compute-1', 'compute-2']);
 * if (!hasAllUsage) {
 *   // 触发加载缺失的 usage
 * }
 */
export function useComputesUsageStatus(computeIds: string[]): {
  hasAllUsage: boolean;
  missingIds: string[];
  loadedCount: number;
  totalCount: number;
} {
  const computes = useComputeStore((state) => state.computes);

  return useMemo(() => {
    const missingIds: string[] = [];
    let loadedCount = 0;

    computeIds.forEach((id) => {
      const compute = computes[id];
      if (!compute || compute.usage === null || compute.usage === undefined) {
        missingIds.push(id);
      } else {
        loadedCount++;
      }
    });

    return {
      hasAllUsage: missingIds.length === 0,
      missingIds,
      loadedCount,
      totalCount: computeIds.length,
    };
  }, [computeIds, computes]);
}

// ============================================================================
// 格式化工具函数
// ============================================================================

/**
 * 格式化存储大小
 */
export function formatStorageSize(bytes: number | undefined | null): string {
  if (!bytes || bytes === 0) return '0 B';
  
  const units = ['B', 'KB', 'MB', 'GB', 'TB'];
  let unitIndex = 0;
  let size = bytes;

  while (size >= 1024 && unitIndex < units.length - 1) {
    size /= 1024;
    unitIndex++;
  }

  return `${size.toFixed(2)} ${units[unitIndex]}`;
}

/**
 * 格式化 CPU 时间
 */
export function formatCpuTime(seconds: number | undefined | null): string {
  if (!seconds || seconds === 0) return '0 sec';
  
  if (seconds < 60) {
    return `${seconds.toFixed(1)} sec`;
  }
  
  if (seconds < 3600) {
    return `${(seconds / 60).toFixed(1)} min`;
  }
  
  return `${(seconds / 3600).toFixed(2)} hrs`;
}

/**
 * 带格式化的汇总 usage hook
 * 
 * @example
 * const { raw, formatted } = useFormattedAggregatedUsage(['compute-1']);
 * console.log(formatted.storage); // "1.5 GB"
 * console.log(formatted.cpu);     // "2.5 hrs"
 */
export function useFormattedAggregatedUsage(computeIds: string[]) {
  const raw = useAggregatedUsage(computeIds);

  const formatted = useMemo(() => ({
    storage: formatStorageSize(raw.total_storage_bytes),
    cpu: formatCpuTime(raw.total_cpu_secs),
    timeSpan: formatCpuTime(raw.total_time_span_secs),
  }), [raw]);

  return { raw, formatted };
}
```

---

### 4.6 修改后的 useBranches Hook

```typescript
// hooks/api/useBranches.ts - 【修改文件】

import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { useEffect } from 'react';
import { ApiClient } from '@/lib/react-query';
import { queryKeys } from '@/lib/query-keys';
import { useComputeStore } from '@/stores/compute-store';
import type { ComputeState } from '@/types/compute';

// ============================================================================
// 类型定义
// ============================================================================

export interface Branch {
  id: string;
  name: string;
  slug: string;
  projectId: string;
  isPrimary: boolean;
  status: string;
  createdAt: string;
  updatedAt: string;
  parentBranchId?: string | null;
  parentBranch?: {
    id: string;
    name: string;
    slug: string;
  } | null;
  computes: Compute[];
  usage?: {
    total_cpu_secs?: number;
    total_time_span_secs?: number;
    total_storage_bytes?: number;
    [key: string]: any;
  };
  createUser?: {
    id: string;
    name: string;
    email: string;
  };
}

export interface Compute {
  id: string;
  slug: string;
  computeType: string;
  status: string;
  createdAt: string;
  name?: string;
  bizId?: number;
  host?: string;
  poolerHost?: string;
  usage?: {
    biz_id?: string;
    total_cpu_secs?: number;
    total_time_span_secs?: number;
    total_storage_bytes?: number;
    month?: string;
    [key: string]: any;
  };
  createUser?: {
    id: string;
    name: string;
    email: string;
  };
}

export interface BranchDetail extends Branch {
  createUser?: {
    id: string;
    name: string;
    email: string;
  };
  userRole: Array<{
    id: string;
    username: string;
    createTime: string;
  }>;
  database: Array<{
    id: string;
    name: string;
    owner: string;
    createdAt: string;
  }>;
  project: {
    id: string;
    name: string;
    region: string;
    bizId: number;
    slug: string;
    organization: {
      id: string;
      name: string;
      slug: string;
    };
  };
}

// ============================================================================
// 辅助函数：将 API 返回的 compute 转换为 store 格式
// ============================================================================

function convertToComputeState(
  compute: Compute,
  branchSlug: string,
  projectSlug: string
): ComputeState {
  return {
    id: compute.id,
    slug: compute.slug,
    bizId: compute.bizId || 0,
    computeType: compute.computeType,
    status: compute.status as ComputeState['status'],
    usage: compute.usage ? {
      total_cpu_secs: compute.usage.total_cpu_secs || 0,
      total_storage_bytes: compute.usage.total_storage_bytes || 0,
      total_time_span_secs: compute.usage.total_time_span_secs || 0,
      month: compute.usage.month,
      biz_id: compute.usage.biz_id,
    } : null,
    host: compute.host,
    poolerHost: compute.poolerHost,
    branchSlug,
    projectSlug,
    createdAt: compute.createdAt,
    lastUpdated: Date.now(),
  };
}

// ============================================================================
// Hooks
// ============================================================================

/**
 * 获取项目下的分支列表
 */
export function useBranches(projectSlug: string) {
  const setComputes = useComputeStore((state) => state.setComputes);

  const query = useQuery({
    queryKey: queryKeys.branches.list(projectSlug),
    queryFn: async (): Promise<Branch[]> => {
      const response = await ApiClient.get<Branch[]>(`/projects/${projectSlug}/branches`);
      
      if (response.status === 'failed' || response.error) {
        throw new Error(response.error || '获取分支列表失败');
      }
      
      return response.data || [];
    },
    retry: false,
    enabled: !!projectSlug,
  });

  // 【关键】当数据返回时，同步 computes 到 store
  useEffect(() => {
    if (query.data) {
      const allComputes: ComputeState[] = [];
      
      query.data.forEach((branch) => {
        if (branch.computes) {
          branch.computes.forEach((compute) => {
            allComputes.push(convertToComputeState(compute, branch.slug, projectSlug));
          });
        }
      });

      if (allComputes.length > 0) {
        setComputes(allComputes);
      }
    }
  }, [query.data, projectSlug, setComputes]);

  return query;
}

/**
 * 获取单个分支详情
 */
export function useBranch(projectSlug: string, branchSlug: string) {
  const setComputes = useComputeStore((state) => state.setComputes);

  const query = useQuery({
    queryKey: queryKeys.branches.detail(projectSlug, branchSlug),
    queryFn: async (): Promise<Branch> => {
      const response = await ApiClient.get<Branch>(
        `/projects/${projectSlug}/branches/${branchSlug}`
      );
      
      if (response.status === 'failed' || response.error) {
        throw new Error(response.error || '获取分支详情失败');
      }
      
      return response.data!;
    },
    retry: false,
    enabled: !!projectSlug && !!branchSlug,
  });

  // 【关键】同步 computes 到 store
  useEffect(() => {
    if (query.data?.computes) {
      const computeStates = query.data.computes.map((compute) =>
        convertToComputeState(compute, branchSlug, projectSlug)
      );
      setComputes(computeStates);
    }
  }, [query.data, projectSlug, branchSlug, setComputes]);

  return query;
}

/**
 * 获取分支详细信息（包含用户角色和数据库信息）
 * 这是最常用的 hook，会返回完整的分支信息
 */
export function useBranchDetail(projectSlug: string, branchSlug: string) {
  const setComputes = useComputeStore((state) => state.setComputes);

  const query = useQuery({
    queryKey: ['branch-detail', projectSlug, branchSlug],
    queryFn: async (): Promise<BranchDetail> => {
      const response = await ApiClient.get<BranchDetail>(
        `/projects/${projectSlug}/branches/${branchSlug}`
      );
      
      if (response.status === 'failed' || response.error) {
        throw new Error(response.error || '获取分支详情失败');
      }
      
      return response.data!;
    },
    retry: false,
    enabled: !!projectSlug && !!branchSlug,
    // 2 分钟内认为数据是新鲜的
    staleTime: 2 * 60 * 1000,
  });

  // 【关键】同步 computes 到 store
  useEffect(() => {
    if (query.data?.computes) {
      const computeStates = query.data.computes.map((compute) =>
        convertToComputeState(compute, branchSlug, projectSlug)
      );
      setComputes(computeStates);
    }
  }, [query.data, projectSlug, branchSlug, setComputes]);

  return query;
}

// ============================================================================
// Mutations
// ============================================================================

export function useCreateBranch() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async ({ 
      projectSlug, 
      data 
    }: { 
      projectSlug: string; 
      data: { name: string; parentBranchSlug?: string; pointInTime?: string }
    }) => {
      const response = await ApiClient.post(
        `/projects/${projectSlug}/branches`, 
        data
      );
      
      if (response.status === 'processing') {
        throw new Error('请求正在处理中，请稍候...');
      }
      
      if (response.status === 'failed' || response.error) {
        throw new Error(response.error || '创建分支失败');
      }
      
      return response.data!;
    },
    onSuccess: (_, variables) => {
      queryClient.invalidateQueries({
        queryKey: queryKeys.branches.list(variables.projectSlug),
      });
    },
  });
}

export function useDeleteBranch() {
  const queryClient = useQueryClient();
  const removeCompute = useComputeStore((state) => state.removeCompute);

  return useMutation({
    mutationFn: async ({ 
      projectSlug, 
      branchSlug 
    }: { 
      projectSlug: string; 
      branchSlug: string 
    }) => {
      const response = await ApiClient.delete(
        `/projects/${projectSlug}/branches/${branchSlug}`
      );
      
      if (response.status === 'failed' || response.error) {
        throw new Error(response.error || '删除分支失败');
      }
    },
    onSuccess: (_, variables) => {
      // 从 store 中移除该分支的 computes
      const computes = useComputeStore.getState().computes;
      Object.values(computes)
        .filter(c => c.branchSlug === variables.branchSlug)
        .forEach(c => removeCompute(c.id));

      // 失效相关缓存
      queryClient.removeQueries({
        queryKey: queryKeys.branches.detail(variables.projectSlug, variables.branchSlug),
      });
      queryClient.invalidateQueries({
        queryKey: queryKeys.branches.list(variables.projectSlug),
      });
    },
  });
}

export function useRenameBranch() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async ({ 
      projectSlug, 
      branchSlug,
      name
    }: { 
      projectSlug: string; 
      branchSlug: string;
      name: string;
    }) => {
      const response = await ApiClient.patch(
        `/projects/${projectSlug}/branches/${branchSlug}`,
        { name }
      );
      
      if (response.status === 'failed' || response.error) {
        throw new Error(response.error || '重命名分支失败');
      }
      
      return response.data!;
    },
    onSuccess: (_, variables) => {
      queryClient.invalidateQueries({
        queryKey: queryKeys.branches.list(variables.projectSlug),
      });
      queryClient.invalidateQueries({
        queryKey: queryKeys.branches.detail(variables.projectSlug, variables.branchSlug),
      });
    },
  });
}
```

---

### 4.7 修改后的 useProjects Hook

```typescript
// hooks/api/useProjects.ts - 【修改文件】
// 只展示需要修改的部分

import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { useEffect } from 'react';
import { ApiClient } from '@/lib/react-query';
import { queryKeys } from '@/lib/query-keys';
import { useComputeStore } from '@/stores/compute-store';
import type { ComputeState } from '@/types/compute';
import type { Branch, Compute } from './useBranches';

// ... 其他类型定义保持不变 ...

export interface Project {
  id: string;
  name: string;
  slug: string;
  region: string;
  status: string;
  bizId: number;
  cloudProvider: string;
  createdAt: string;
  updatedAt: string;
  pgVersion: number;
  organizationId?: string;
  organization?: {
    id: string;
    name: string;
    slug: string;
    avatarUrl?: string | null;
    createdAt: string;
    updatedAt: string;
  };
  branches: Branch[];
}

// 辅助函数
function convertToComputeState(
  compute: Compute,
  branchSlug: string,
  projectSlug: string
): ComputeState {
  return {
    id: compute.id,
    slug: compute.slug,
    bizId: compute.bizId || 0,
    computeType: compute.computeType,
    status: compute.status as ComputeState['status'],
    usage: compute.usage ? {
      total_cpu_secs: compute.usage.total_cpu_secs || 0,
      total_storage_bytes: compute.usage.total_storage_bytes || 0,
      total_time_span_secs: compute.usage.total_time_span_secs || 0,
      month: compute.usage.month,
      biz_id: compute.usage.biz_id,
    } : null,
    host: compute.host,
    poolerHost: compute.poolerHost,
    branchSlug,
    projectSlug,
    createdAt: compute.createdAt,
    lastUpdated: Date.now(),
  };
}

/**
 * 获取单个项目详情
 */
export function useProject(slug: string) {
  const setComputes = useComputeStore((state) => state.setComputes);

  const query = useQuery({
    queryKey: queryKeys.projects.detail(slug),
    queryFn: async (): Promise<Project> => {
      const response = await ApiClient.get<Project>(`/projects/${slug}`);
      
      if (response.status === 'failed' || response.error) {
        throw new Error(response.error || '获取项目详情失败');
      }
      
      return response.data!;
    },
    retry: false,
    enabled: !!slug,
    staleTime: 2 * 60 * 1000,
  });

  // 【关键】同步所有 branches 下的 computes 到 store
  useEffect(() => {
    if (query.data?.branches) {
      const allComputes: ComputeState[] = [];
      
      query.data.branches.forEach((branch) => {
        if (branch.computes) {
          branch.computes.forEach((compute) => {
            allComputes.push(convertToComputeState(compute, branch.slug, slug));
          });
        }
      });

      if (allComputes.length > 0) {
        setComputes(allComputes);
      }
    }
  }, [query.data, slug, setComputes]);

  return query;
}

// ... 其他函数保持原有实现 ...
```

---

## 五、数据流详解

### 5.1 完整数据流图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                用户操作                                       │
│                                   │                                          │
│                     ┌─────────────┼─────────────┐                           │
│                     ▼             ▼             ▼                           │
│            ┌────────────┐ ┌────────────┐ ┌────────────┐                     │
│            │ 项目详情页  │ │ 分支详情页  │ │ 使用量页面  │                     │
│            └─────┬──────┘ └─────┬──────┘ └─────┬──────┘                     │
│                  │              │              │                             │
└──────────────────┼──────────────┼──────────────┼────────────────────────────┘
                   │              │              │
                   ▼              ▼              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          TanStack Query Layer                                │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐             │
│  │  useProject()   │  │ useBranchDetail()│  │useOrgUsage()   │             │
│  │                 │  │                 │  │                 │             │
│  │ queryKey:       │  │ queryKey:       │  │ queryKey:       │             │
│  │ ['projects',    │  │ ['branch-detail'│  │ ['organizations'│             │
│  │  'detail',      │  │  'proj-1',      │  │  'usage',       │             │
│  │  'proj-1']      │  │  'main']        │  │  'org-1']       │             │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘             │
│           │                    │                    │                       │
│           │    API Response    │                    │                       │
│           │    包含 computes   │                    │                       │
│           └────────────────────┼────────────────────┘                       │
│                                │                                            │
└────────────────────────────────┼────────────────────────────────────────────┘
                                 │
                                 │ useEffect 中调用
                                 │ setComputes(computeStates)
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Zustand Compute Store                               │
│                                                                              │
│  computes: {                                                                 │
│    'compute-1': {                                                            │
│      id: 'compute-1',                                                        │
│      slug: 'primary-compute',                                                │
│      status: 'ACTIVE',                                                       │
│      usage: { total_cpu_secs: 3600, total_storage_bytes: 1073741824, ... },  │
│      branchSlug: 'main',                                                     │
│      projectSlug: 'proj-1',                                                  │
│      lastUpdated: 1701234567890                                              │
│    },                                                                        │
│    'compute-2': { ... },                                                     │
│    'compute-3': { ... }                                                      │
│  }                                                                           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                 │
                                 │ 组件通过 selectors 读取
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            UI Components                                     │
│                                                                              │
│  // 读取单个 compute 状态                                                     │
│  const status = useComputeStatus('compute-1');                               │
│                                                                              │
│  // 读取 usage 并格式化                                                       │
│  const usage = useComputeUsageFromStore('compute-1');                        │
│                                                                              │
│  // 汇总多个 compute 的 usage                                                 │
│  const aggregated = useAggregatedUsage(['compute-1', 'compute-2']);          │
│                                                                              │
│  // 从 branches 汇总                                                          │
│  const projectUsage = useBranchesAggregatedUsage(project?.branches);         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.2 场景示例：用户浏览流程

```
场景：用户先访问项目详情页，再访问分支详情页

步骤 1: 用户访问 /projects/my-project
┌─────────────────────────────────────────────────────────────────┐
│ ProjectDetailPage                                                │
│                                                                  │
│ const { data: project } = useProject('my-project');              │
│                                                                  │
│ // API 请求: GET /api/projects/my-project                        │
│ // 响应包含 branches[].computes[] 数据（含 usage）                │
│                                                                  │
│ // useEffect 触发，将 computes 存入 Store:                        │
│ // Store: { 'compute-1': {..., usage: {...}}, 'compute-2': {...} }│
│                                                                  │
│ // 页面显示汇总的 usage（从 Store 读取）                           │
│ const aggregated = useBranchesAggregatedUsage(project?.branches);│
└─────────────────────────────────────────────────────────────────┘

步骤 2: 用户点击进入 /projects/my-project/branches/main
┌─────────────────────────────────────────────────────────────────┐
│ BranchDetailPage                                                 │
│                                                                  │
│ const { data: branch } = useBranchDetail('my-project', 'main');  │
│                                                                  │
│ // API 请求: GET /api/projects/my-project/branches/main          │
│ // 响应包含 computes[] 数据                                       │
│                                                                  │
│ // useEffect 触发，更新 Store 中的 computes                       │
│ // 如果数据相同，不会触发重渲染                                    │
│                                                                  │
│ // 【关键】获取 compute 状态时直接从 Store 读取，无需等待 API       │
│ const status = useComputeStatus('compute-1');  // 立即可用！       │
│ const usage = useComputeUsageFromStore('compute-1');  // 立即可用！│
└─────────────────────────────────────────────────────────────────┘

结果：
- API 请求：2 次（项目详情 + 分支详情）
- 后端 getUsage() 调用：1 次（只在项目详情 API 中调用）
- 用户体验：分支页面的 usage 数据瞬间显示（来自 Store 缓存）
```

---

## 六、组件使用示例

### 6.1 项目详情页（完整示例）

```typescript
// app/projects/[objSlug]/page.tsx

'use client';

import { useParams } from 'next/navigation';
import { useProject } from '@/hooks/api/useProjects';
import { 
  useBranchesAggregatedUsage,
  useFormattedAggregatedUsage,
  useComputesUsageStatus 
} from '@/hooks/useComputeSelectors';
import { useMemo } from 'react';

export default function ProjectDetailPage() {
  const params = useParams();
  const projectSlug = params.objSlug as string;

  // 1. 获取项目数据（会自动同步 computes 到 Store）
  const { 
    data: project, 
    isLoading: projectLoading,
    error: projectError 
  } = useProject(projectSlug);

  // 2. 提取所有 compute IDs
  const computeIds = useMemo(() => {
    if (!project?.branches) return [];
    return project.branches.flatMap(b => b.computes?.map(c => c.id) || []);
  }, [project?.branches]);

  // 3. 从 Store 获取汇总的 usage（无需额外请求！）
  const { raw: aggregatedUsage, formatted } = useFormattedAggregatedUsage(computeIds);

  // 4. 检查 usage 数据是否完整（用于显示加载状态）
  const { hasAllUsage, loadedCount, totalCount } = useComputesUsageStatus(computeIds);

  // 5. 计算展示指标
  const metrics = useMemo(() => ({
    branchCount: project?.branches?.length || 0,
    computeCount: computeIds.length,
    computeHours: (aggregatedUsage.total_cpu_secs / 3600).toFixed(2),
    storageGB: (aggregatedUsage.total_storage_bytes / (1024 * 1024 * 1024)).toFixed(2),
  }), [project?.branches, computeIds, aggregatedUsage]);

  if (projectLoading) {
    return <div>Loading project...</div>;
  }

  if (projectError) {
    return <div>Error: {projectError.message}</div>;
  }

  return (
    <div className="p-6">
      <h1 className="text-2xl font-bold">{project?.name}</h1>
      
      {/* 使用量卡片 */}
      <div className="grid grid-cols-4 gap-4 mt-6">
        <UsageCard 
          title="Branches" 
          value={metrics.branchCount} 
          max={10} 
        />
        <UsageCard 
          title="Computes" 
          value={metrics.computeCount}
          subtext={hasAllUsage ? 'All data loaded' : `${loadedCount}/${totalCount} loaded`}
        />
        <UsageCard 
          title="Compute Hours" 
          value={metrics.computeHours} 
          unit="hrs"
          max={100} 
        />
        <UsageCard 
          title="Storage" 
          value={formatted.storage}
        />
      </div>

      {/* 分支列表 */}
      <div className="mt-8">
        <h2 className="text-xl font-semibold mb-4">Branches</h2>
        {project?.branches?.map(branch => (
          <BranchCard key={branch.id} branch={branch} projectSlug={projectSlug} />
        ))}
      </div>
    </div>
  );
}

// 分支卡片组件
function BranchCard({ branch, projectSlug }: { branch: Branch; projectSlug: string }) {
  // 从 Store 直接获取该分支下 computes 的 usage
  const computeIds = branch.computes?.map(c => c.id) || [];
  const { formatted } = useFormattedAggregatedUsage(computeIds);
  
  // 获取主 compute 的状态
  const primaryCompute = branch.computes?.find(c => c.computeType === 'primary');
  const status = useComputeStatus(primaryCompute?.id);

  return (
    <div className="border rounded-lg p-4 mb-4">
      <div className="flex justify-between items-center">
        <div>
          <h3 className="font-medium">{branch.name}</h3>
          <p className="text-sm text-gray-500">
            {branch.computes?.length || 0} compute(s)
          </p>
        </div>
        <div className="text-right">
          <StatusBadge status={status || branch.status} />
          <p className="text-sm mt-1">
            CPU: {formatted.cpu} | Storage: {formatted.storage}
          </p>
        </div>
      </div>
    </div>
  );
}
```

### 6.2 分支详情页示例

```typescript
// app/projects/[objSlug]/branches/[brSlug]/page.tsx

'use client';

import { useParams } from 'next/navigation';
import { useBranchDetail } from '@/hooks/api/useBranches';
import { 
  useCompute,
  useComputeStatus,
  useComputeUsageFromStore,
  formatStorageSize,
  formatCpuTime
} from '@/hooks/useComputeSelectors';

export default function BranchDetailPage() {
  const params = useParams();
  const projectSlug = params.objSlug as string;
  const branchSlug = params.brSlug as string;

  // 获取分支详情（会自动同步 computes 到 Store）
  const { data: branch, isLoading } = useBranchDetail(projectSlug, branchSlug);

  if (isLoading) {
    return <div>Loading...</div>;
  }

  return (
    <div className="p-6">
      <h1 className="text-2xl font-bold">{branch?.name}</h1>
      
      {/* Compute 列表 */}
      <div className="mt-6">
        <h2 className="text-xl font-semibold mb-4">Computes</h2>
        {branch?.computes?.map(compute => (
          <ComputeCard key={compute.id} computeId={compute.id} />
        ))}
      </div>
    </div>
  );
}

// Compute 卡片组件 - 从 Store 读取数据
function ComputeCard({ computeId }: { computeId: string }) {
  // 直接从 Store 读取，无需传递 props
  const compute = useCompute(computeId);
  const status = useComputeStatus(computeId);
  const usage = useComputeUsageFromStore(computeId);

  if (!compute) {
    return <div>Loading compute...</div>;
  }

  return (
    <div className="border rounded-lg p-4 mb-4">
      <div className="flex justify-between items-center">
        <div>
          <h3 className="font-medium">{compute.slug}</h3>
          <p className="text-sm text-gray-500">
            Type: {compute.computeType}
          </p>
        </div>
        <div className="text-right">
          <StatusBadge status={status} />
          {usage && (
            <div className="text-sm mt-2">
              <p>CPU: {formatCpuTime(usage.total_cpu_secs)}</p>
              <p>Storage: {formatStorageSize(usage.total_storage_bytes)}</p>
            </div>
          )}
        </div>
      </div>
    </div>
  );
}
```

### 6.3 手动刷新 Usage 数据

```typescript
// 如果需要强制刷新某个 compute 的 usage
import { useQueryClient } from '@tanstack/react-query';
import { queryKeys } from '@/lib/query-keys';
import { useComputeStore } from '@/stores/compute-store';

function RefreshButton({ computeId, projectSlug, branchSlug }: Props) {
  const queryClient = useQueryClient();
  const updateUsage = useComputeStore((state) => state.updateUsage);

  const handleRefresh = async () => {
    // 方法 1: 重新获取整个分支数据（推荐）
    await queryClient.invalidateQueries({
      queryKey: queryKeys.branches.detail(projectSlug, branchSlug),
    });

    // 方法 2: 单独获取 usage 并更新 Store
    // const response = await fetch(`/api/computes/${computeId}/usage`);
    // const usage = await response.json();
    // updateUsage(computeId, usage);
  };

  return (
    <button onClick={handleRefresh}>
      Refresh Usage
    </button>
  );
}
```

---

## 七、迁移指南

### 7.1 迁移步骤

```
Phase 1: 基础设施 (Day 1)
├── 1. 安装 zustand: pnpm add zustand
├── 2. 创建 types/compute.ts
├── 3. 创建 stores/compute-store.ts
├── 4. 创建 lib/query-keys.ts
└── 5. 创建 hooks/useComputeSelectors.ts

Phase 2: Hook 改造 (Day 2)
├── 1. 修改 hooks/api/useBranches.ts
├── 2. 修改 hooks/api/useProjects.ts
└── 3. 测试数据同步是否正常

Phase 3: 组件迁移 (Day 3-4)
├── 1. 迁移 app/projects/[objSlug]/page.tsx
├── 2. 迁移 app/projects/[objSlug]/branches/page.tsx
├── 3. 迁移 app/projects/[objSlug]/branches/[brSlug]/page.tsx
└── 4. 迁移 app/console/[orgSlug]/usage/page.tsx

Phase 4: 清理 (Day 5)
├── 1. 删除或简化 hooks/api/useUsage.ts
├── 2. 更新 lib/react-query.ts 中的 queryKeys
└── 3. 全面测试
```

### 7.2 渐进式迁移策略

```typescript
// 旧代码和新代码可以共存

// 旧方式：从 API 响应中直接使用 usage
const { data: branch } = useBranchDetail(projectSlug, branchSlug);
const usage = branch?.computes?.[0]?.usage; // 从 API 响应

// 新方式：从 Store 读取 usage（推荐）
const { data: branch } = useBranchDetail(projectSlug, branchSlug);
const computeId = branch?.computes?.[0]?.id;
const usage = useComputeUsageFromStore(computeId); // 从 Store

// 两种方式在迁移期间都能工作
// 新方式的优势：跨组件共享、自动同步更新
```

---

## 八、FAQ

### Q1: 为什么选择 Zustand 而不是 Redux 或 Jotai？

**答：** 
- **Zustand** 足够轻量（<1KB），API 简洁，与 React 集成自然
- **Redux** 过于重量级，boilerplate 太多
- **Jotai** 适合原子化状态，但我们需要的是规范化存储
- **TanStack Query 自带缓存** 已经处理了服务端状态，Zustand 只需补充规范化存储

### Q2: Store 中的数据什么时候会过期？

**答：** 
- Store 中的数据**不会自动过期**
- 数据更新时机：
  1. 任何包含 computes 的 API 响应都会更新 Store
  2. 用户手动刷新时
  3. TanStack Query 的 `staleTime` 过期后重新请求时

### Q3: 如果两个 API 返回同一个 compute 的不同数据，如何处理？

**答：** 
- `setComputes` 函数使用合并策略，保留已有数据
- 只有明确提供的字段才会被覆盖
- `lastUpdated` 时间戳记录最后更新时间

```typescript
// 合并逻辑示例
setComputes: (computes) => {
  const newComputes = { ...state.computes };
  computes.forEach((compute) => {
    const existing = newComputes[compute.id];
    newComputes[compute.id] = {
      ...existing,          // 保留已有数据
      ...compute,           // 新数据覆盖
      usage: compute.usage ?? existing?.usage ?? null,  // usage 特殊处理
    };
  });
}
```

### Q4: 如何在 DevTools 中调试 Store？

**答：** 
1. 安装 [Redux DevTools 浏览器扩展](https://chrome.google.com/webstore/detail/redux-devtools)
2. Zustand 已配置 `devtools` 中间件
3. 打开 DevTools → Redux → 查看 `compute-store`

### Q5: SSR/Next.js 中如何处理？

**答：** 
- Zustand Store 默认在客户端创建
- 服务端渲染时 Store 为空，客户端 hydration 后填充数据
- 这是预期行为，因为 compute 数据需要认证后才能获取

---

## 九、总结

### 核心改动

| 改动项 | 文件 | 作用 |
|--------|------|------|
| 新增 Store | `stores/compute-store.ts` | 规范化存储 compute 数据 |
| 新增类型 | `types/compute.ts` | 统一类型定义 |
| 新增 QueryKeys | `lib/query-keys.ts` | 统一查询键管理 |
| 新增 Selectors | `hooks/useComputeSelectors.ts` | 从 Store 读取数据 |
| 修改 Hooks | `hooks/api/useBranches.ts` | 同步数据到 Store |
| 修改 Hooks | `hooks/api/useProjects.ts` | 同步数据到 Store |

### 收益

1. **减少重复请求**：compute usage 数据只在首次获取后存入 Store，后续访问直接使用
2. **数据一致性**：所有组件从同一个 Store 读取，状态始终同步
3. **更好的用户体验**：页面切换时 usage 数据瞬间显示（来自缓存）
4. **代码可维护性**：数据获取和数据读取分离，职责清晰

---

## 十、附录：安装命令

```bash
# 安装 Zustand
pnpm add zustand
```

