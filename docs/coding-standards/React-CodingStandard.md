# React 编码规范

> 适用范围：管理后台前端（备选方案）、H5页面、小程序（Taro）
> 技术栈：React 18+ + TypeScript + Vite + Zustand/Redux Toolkit + React Router

---

## 1. 项目目录结构

```
src/
├── api/                    # API请求模块
│   ├── modules/
│   │   ├── order.ts
│   │   └── product.ts
│   └── request.ts          # Axios封装
├── assets/                 # 静态资源
├── components/             # 公共组件
│   ├── base/               # 基础UI组件
│   │   ├── Button/
│   │   │   ├── index.tsx
│   │   │   ├── Button.module.scss
│   │   │   └── Button.test.tsx
│   │   └── Modal/
│   └── business/           # 业务通用组件
├── hooks/                  # 自定义Hooks
│   ├── useAuth.ts
│   ├── usePagination.ts
│   └── useDebounce.ts
├── layouts/                # 布局组件
├── pages/                  # 页面组件
│   ├── Order/
│   │   ├── OrderList/
│   │   │   ├── index.tsx
│   │   │   ├── OrderList.module.scss
│   │   │   └── components/
│   │   └── OrderDetail/
│   └── Product/
├── router/                 # 路由配置
├── stores/                 # 状态管理
├── types/                  # TypeScript类型
├── utils/                  # 工具函数
├── constants/              # 常量
├── App.tsx
└── main.tsx
```

---

## 2. 命名规范

```
组件文件/目录    → PascalCase              如 OrderList/, Button/
Hook文件        → useCamelCase.ts         如 useAuth.ts
工具/API文件    → camelCase.ts            如 format.ts, order.ts
样式文件        → ComponentName.module.scss 如 OrderList.module.scss

组件名          → PascalCase               如 OrderCard, ProductList
Hook名          → useCamelCase             如 useAuth, usePagination
普通函数/变量   → camelCase                如 formatPrice, orderList
常量            → UPPER_SNAKE_CASE         如 MAX_PAGE_SIZE
类型/接口       → PascalCase               如 OrderVO, OrderCreateDTO
枚举            → PascalCase               如 OrderStatus
事件处理        → handle前缀              如 handleSubmit, handleClick
Props类型       → 组件名 + Props           如 OrderCardProps
```

---

## 3. 组件规范

### 3.1 函数组件（唯一推荐形式）
```tsx
import { useState, useCallback, useMemo, useEffect } from 'react'
import type { FC } from 'react'
import styles from './OrderList.module.scss'
import type { OrderVO, OrderQuery } from '@/types/order'
import { getOrderPage, cancelOrder } from '@/api/modules/order'
import { usePagination } from '@/hooks/usePagination'
import OrderCard from './components/OrderCard'
import Empty from '@/components/base/Empty'

interface OrderListProps {
  userId: number
  status?: number
  showFilter?: boolean
  onOrderSelect?: (order: OrderVO) => void
}

const OrderList: FC<OrderListProps> = ({
  userId,
  status,
  showFilter = true,
  onOrderSelect,
}) => {
  // State
  const [activeTab, setActiveTab] = useState(0)
  const { list, total, isLoading, pagination, fetchData } = usePagination<OrderVO>(
    (params) => getOrderPage({ ...params, userId }),
  )

  // Derived State (useMemo)
  const filteredOrders = useMemo(() => {
    if (activeTab === 0) return list
    return list.filter((o) => o.status === activeTab)
  }, [list, activeTab])

  // Callbacks
  const handleTabChange = useCallback((tab: number) => {
    setActiveTab(tab)
  }, [])

  const handleCancel = useCallback(async (orderId: number) => {
    await cancelOrder(orderId)
    await fetchData()
  }, [fetchData])

  // Effects
  useEffect(() => {
    if (status !== undefined) {
      setActiveTab(status)
    }
  }, [status])

  // Render
  if (isLoading) {
    return <div className={styles.loading}>加载中...</div>
  }

  if (filteredOrders.length === 0) {
    return <Empty description="暂无订单" />
  }

  return (
    <div className={styles.orderList}>
      {showFilter && (
        <div className={styles.tabs}>
          {['全部', '待支付', '进行中', '已完成'].map((label, index) => (
            <button
              key={index}
              className={activeTab === index ? styles.active : ''}
              onClick={() => handleTabChange(index)}
            >
              {label}
            </button>
          ))}
        </div>
      )}

      <div className={styles.list}>
        {filteredOrders.map((order) => (
          <OrderCard
            key={order.id}
            order={order}
            onCancel={handleCancel}
            onClick={() => onOrderSelect?.(order)}
          />
        ))}
      </div>
    </div>
  )
}

export default OrderList
```

### 3.2 组件规则
```
1. 只使用函数组件，不使用 class 组件
2. 使用 TypeScript 定义 Props 接口
3. Props 接口命名：组件名 + Props
4. 使用解构获取 props，可直接设默认值
5. 组件内部代码顺序：
   - Props解构
   - State（useState）
   - Derived State（useMemo）
   - Callbacks（useCallback）
   - Effects（useEffect）
   - Early returns（loading/error/empty）
   - JSX return
6. 每个组件文件只导出一个组件
7. 组件不超过 300 行，过长需拆分
8. 避免在 JSX 中定义匿名函数（使用 useCallback 提取）
```

---

## 4. Hooks 规范

### 4.1 自定义 Hook 示例
```tsx
// hooks/usePagination.ts
import { useState, useCallback, useEffect } from 'react'

interface PaginationOptions {
  defaultPageSize?: number
  immediate?: boolean
}

interface PaginationResult<T> {
  list: T[]
  total: number
  isLoading: boolean
  page: number
  pageSize: number
  fetchData: () => Promise<void>
  handlePageChange: (page: number) => void
  handleSizeChange: (size: number) => void
  refresh: () => Promise<void>
}

export function usePagination<T>(
  apiFn: (params: Record<string, any>) => Promise<{ list: T[]; total: number }>,
  extraParams?: Record<string, any>,
  options: PaginationOptions = {},
): PaginationResult<T> {
  const { defaultPageSize = 20, immediate = true } = options

  const [list, setList] = useState<T[]>([])
  const [total, setTotal] = useState(0)
  const [isLoading, setIsLoading] = useState(false)
  const [page, setPage] = useState(1)
  const [pageSize, setPageSize] = useState(defaultPageSize)

  const fetchData = useCallback(async () => {
    setIsLoading(true)
    try {
      const result = await apiFn({ page, pageSize, ...extraParams })
      setList(result.list)
      setTotal(result.total)
    } finally {
      setIsLoading(false)
    }
  }, [apiFn, page, pageSize, extraParams])

  const handlePageChange = useCallback((newPage: number) => {
    setPage(newPage)
  }, [])

  const handleSizeChange = useCallback((newSize: number) => {
    setPageSize(newSize)
    setPage(1)
  }, [])

  const refresh = useCallback(async () => {
    setPage(1)
    await fetchData()
  }, [fetchData])

  useEffect(() => {
    if (immediate) {
      fetchData()
    }
  }, [page, pageSize])

  return { list, total, isLoading, page, pageSize, fetchData, handlePageChange, handleSizeChange, refresh }
}
```

### 4.2 Hooks 规则
```
1. Hook 名以 use 开头
2. 只在函数组件或其他 Hook 中调用
3. 不在条件语句/循环/嵌套函数中调用 Hook
4. useEffect 必须正确声明依赖数组
5. useEffect 中有异步操作需处理组件卸载时的清理
6. 使用 useCallback 包裹传给子组件的回调函数
7. 使用 useMemo 缓存计算开销大的派生数据
8. 避免过度优化（简单计算不需要 useMemo）
```

---

## 5. 状态管理（Zustand）

```tsx
// stores/cartStore.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface CartItem {
  id: number
  skuId: number
  name: string
  image: string
  price: number
  quantity: number
}

interface CartState {
  items: CartItem[]
  selectedIds: Set<number>

  // Actions
  addItem: (item: CartItem) => void
  removeItem: (itemId: number) => void
  updateQuantity: (itemId: number, quantity: number) => void
  clearCart: () => void
  toggleSelect: (itemId: number) => void
  selectAll: () => void

  // Getters
  getTotalCount: () => number
  getTotalPrice: () => number
  getSelectedItems: () => CartItem[]
}

export const useCartStore = create<CartState>()(
  persist(
    (set, get) => ({
      items: [],
      selectedIds: new Set(),

      addItem: (item) =>
        set((state) => {
          const existing = state.items.find((i) => i.skuId === item.skuId)
          if (existing) {
            return {
              items: state.items.map((i) =>
                i.skuId === item.skuId
                  ? { ...i, quantity: i.quantity + item.quantity }
                  : i,
              ),
            }
          }
          return { items: [...state.items, item] }
        }),

      removeItem: (itemId) =>
        set((state) => {
          const newSelected = new Set(state.selectedIds)
          newSelected.delete(itemId)
          return {
            items: state.items.filter((i) => i.id !== itemId),
            selectedIds: newSelected,
          }
        }),

      updateQuantity: (itemId, quantity) =>
        set((state) => ({
          items: state.items.map((i) =>
            i.id === itemId ? { ...i, quantity: Math.max(1, quantity) } : i,
          ),
        })),

      clearCart: () => set({ items: [], selectedIds: new Set() }),

      toggleSelect: (itemId) =>
        set((state) => {
          const newSelected = new Set(state.selectedIds)
          if (newSelected.has(itemId)) {
            newSelected.delete(itemId)
          } else {
            newSelected.add(itemId)
          }
          return { selectedIds: newSelected }
        }),

      selectAll: () =>
        set((state) => ({
          selectedIds: new Set(state.items.map((i) => i.id)),
        })),

      getTotalCount: () =>
        get().items.reduce((sum, item) => sum + item.quantity, 0),

      getTotalPrice: () => {
        const { items, selectedIds } = get()
        return items
          .filter((item) => selectedIds.has(item.id))
          .reduce((sum, item) => sum + item.price * item.quantity, 0)
      },

      getSelectedItems: () => {
        const { items, selectedIds } = get()
        return items.filter((item) => selectedIds.has(item.id))
      },
    }),
    { name: 'cart-storage' },
  ),
)
```

### 5.1 状态管理规则
```
1. 优先使用 Zustand（轻量），大型项目可选 Redux Toolkit
2. Store 按业务模块拆分
3. 组件内局部状态用 useState，跨组件共享状态用 Store
4. Store 中不包含 UI 状态（如弹窗开关），除非多组件共享
5. 异步操作在 Store actions 中处理
6. 需要持久化的状态使用 persist 中间件
7. 避免在 Store 中存储可以从其他状态派生的数据
```

---

## 6. JSX 规范

```tsx
// 属性换行（超过3个属性时）
<OrderCard
  key={order.id}
  order={order}
  showActions={true}
  onCancel={handleCancel}
  onClick={handleClick}
/>

// 条件渲染
{isLoading && <Spinner />}
{!isLoading && orders.length > 0 && <OrderList orders={orders} />}
{!isLoading && orders.length === 0 && <Empty />}

// 或使用三元表达式（二选一时）
{isLoading ? <Spinner /> : <OrderList orders={orders} />}

// 列表渲染
{orders.map((order) => (
  <OrderCard key={order.id} order={order} />
))}

// 事件处理（避免内联箭头函数）
// Bad
<button onClick={() => handleDelete(item.id)}>删除</button>
// Good（简单场景可以接受内联，复杂逻辑提取）
const handleDeleteItem = useCallback((id: number) => {
  handleDelete(id)
}, [handleDelete])

// Fragment
<>
  <Header />
  <Main />
  <Footer />
</>
```

### 6.1 JSX 规则
```
1. 使用 .tsx 文件扩展名
2. 组件标签自闭合（无子元素时）：<Input />
3. 布尔属性简写：showHeader 等同于 showHeader={true}
4. 避免在 JSX 中编写复杂逻辑，提取为变量或函数
5. 列表渲染的 key 使用唯一且稳定的值，禁止使用 index
6. 多个条件渲染时提取为子组件或使用 early return
7. className 使用 CSS Modules：styles.className
8. 内联样式仅用于动态样式，静态样式写在样式文件中
```

---

## 7. 路由规范

```tsx
// router/index.tsx
import { createBrowserRouter, Navigate } from 'react-router-dom'
import { lazy, Suspense } from 'react'
import MainLayout from '@/layouts/MainLayout'
import AuthGuard from '@/components/business/AuthGuard'
import Loading from '@/components/base/Loading'

const OrderList = lazy(() => import('@/pages/Order/OrderList'))
const OrderDetail = lazy(() => import('@/pages/Order/OrderDetail'))
const Login = lazy(() => import('@/pages/Auth/Login'))

function LazyPage({ children }: { children: React.ReactNode }) {
  return <Suspense fallback={<Loading />}>{children}</Suspense>
}

export const router = createBrowserRouter([
  {
    path: '/',
    element: <MainLayout />,
    children: [
      { index: true, element: <Navigate to="/home" replace /> },
      {
        path: 'orders',
        element: (
          <AuthGuard>
            <LazyPage><OrderList /></LazyPage>
          </AuthGuard>
        ),
      },
      {
        path: 'orders/:id',
        element: (
          <AuthGuard>
            <LazyPage><OrderDetail /></LazyPage>
          </AuthGuard>
        ),
      },
    ],
  },
  {
    path: '/login',
    element: <LazyPage><Login /></LazyPage>,
  },
])
```

---

## 8. 错误边界

```tsx
// components/base/ErrorBoundary.tsx
import { Component } from 'react'
import type { ReactNode, ErrorInfo } from 'react'

interface ErrorBoundaryProps {
  children: ReactNode
  fallback?: ReactNode
}

interface ErrorBoundaryState {
  hasError: boolean
  error?: Error
}

class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  state: ErrorBoundaryState = { hasError: false }

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error }
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('[ErrorBoundary]', error, errorInfo)
    // 上报错误监控平台
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div style={{ padding: 20, textAlign: 'center' }}>
          <h3>页面出了点问题</h3>
          <button onClick={() => this.setState({ hasError: false })}>重试</button>
        </div>
      )
    }
    return this.props.children
  }
}

export default ErrorBoundary
```

---

## 9. 性能优化

```
1. React.memo：对纯展示组件包裹，避免父组件更新时不必要的重渲染
2. useMemo / useCallback：缓存计算结果和回调引用
3. lazy + Suspense：路由级别代码分割
4. 虚拟列表：长列表使用 react-window 或 @tanstack/react-virtual
5. 避免在渲染函数中创建新对象/数组作为 props
6. 使用 key 重置组件状态（而非 useEffect 清理）
7. 图片懒加载：使用 Intersection Observer
8. 避免 prop drilling，合理使用 Context 或 Zustand
```

---

## 10. 测试规范

```tsx
// OrderCard.test.tsx
import { render, screen, fireEvent } from '@testing-library/react'
import { describe, it, expect, vi } from 'vitest'
import OrderCard from './OrderCard'

describe('OrderCard', () => {
  const mockOrder = {
    id: 1,
    orderNo: '202603310001',
    statusName: '待支付',
    payAmount: 99.9,
    items: [{ id: 1, productName: '测试商品', quantity: 2, price: 49.95 }],
  }

  it('renders order info correctly', () => {
    render(<OrderCard order={mockOrder} />)
    expect(screen.getByText('202603310001')).toBeInTheDocument()
    expect(screen.getByText('¥99.90')).toBeInTheDocument()
    expect(screen.getByText('待支付')).toBeInTheDocument()
  })

  it('calls onCancel when cancel button is clicked', async () => {
    const handleCancel = vi.fn()
    render(<OrderCard order={mockOrder} onCancel={handleCancel} />)

    fireEvent.click(screen.getByText('取消订单'))
    expect(handleCancel).toHaveBeenCalledWith(1)
  })
})
```
