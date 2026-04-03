# Vue 3 编码规范

> 适用范围：前端用户端APP、商户端APP、管理后台前端
> 技术栈：Vue 3 + Composition API + TypeScript + Vite + Pinia + Vue Router

---

## 1. 项目目录结构

```
src/
├── api/                    # API请求模块
│   ├── modules/            # 按业务模块拆分
│   │   ├── order.ts
│   │   ├── product.ts
│   │   └── user.ts
│   ├── request.ts          # Axios封装
│   └── types.ts            # API通用类型
├── assets/                 # 静态资源
│   ├── images/
│   ├── icons/
│   └── styles/
│       ├── variables.scss  # 全局变量
│       ├── mixins.scss     # Mixin
│       └── global.scss     # 全局样式
├── components/             # 公共组件
│   ├── base/               # 基础UI组件
│   ├── business/           # 业务通用组件
│   └── layout/             # 布局组件
├── composables/            # 组合式函数（Hooks）
│   ├── useAuth.ts
│   ├── useCart.ts
│   └── usePagination.ts
├── constants/              # 常量定义
├── directives/             # 自定义指令
├── enums/                  # 枚举定义
├── layouts/                # 页面布局
├── pages/ (或 views/)      # 页面组件
│   ├── order/
│   │   ├── OrderList.vue
│   │   ├── OrderDetail.vue
│   │   └── components/     # 页面私有组件
│   │       └── OrderStatusTag.vue
│   ├── product/
│   └── user/
├── router/                 # 路由配置
│   ├── index.ts
│   └── modules/
├── stores/                 # Pinia状态管理
│   ├── modules/
│   │   ├── user.ts
│   │   ├── cart.ts
│   │   └── app.ts
│   └── index.ts
├── types/                  # TypeScript类型定义
│   ├── api.d.ts
│   ├── global.d.ts
│   └── env.d.ts
├── utils/                  # 工具函数
│   ├── format.ts
│   ├── validate.ts
│   └── storage.ts
├── App.vue
└── main.ts
```

---

## 2. 命名规范

### 2.1 文件命名
```
组件文件        → PascalCase.vue          如 OrderList.vue, ProductCard.vue
组合式函数      → useCamelCase.ts         如 useAuth.ts, useCart.ts
工具函数        → camelCase.ts            如 format.ts, validate.ts
API模块         → camelCase.ts            如 order.ts, product.ts
Store模块       → camelCase.ts            如 user.ts, cart.ts
常量文件        → camelCase.ts            如 orderStatus.ts
类型文件        → camelCase.d.ts          如 api.d.ts
```

### 2.2 组件命名
```
组件名          → PascalCase（多单词）     如 OrderStatusTag, ProductCard
                  禁止单个单词命名（避免与HTML标签冲突）

基础组件        → Base前缀               如 BaseButton, BaseInput, BaseModal
业务组件        → 业务名前缀             如 OrderCard, ProductFilter
布局组件        → Layout前缀             如 LayoutHeader, LayoutSidebar
页面组件        → 名词+动作              如 OrderList, OrderDetail, OrderCreate
```

### 2.3 变量/函数命名
```
变量/函数        → camelCase              如 orderList, getUserInfo
常量             → UPPER_SNAKE_CASE       如 MAX_PAGE_SIZE, ORDER_STATUS
布尔变量         → is/has/can/should前缀  如 isLoading, hasPermission
事件处理函数     → handle/on前缀          如 handleSubmit, onPageChange
组合式函数       → use前缀               如 useAuth, useCart
Props属性        → camelCase              如 orderStatus, showDetail
Emits事件        → camelCase              如 update:modelValue, statusChange
CSS类名          → kebab-case / BEM       如 order-card, order-card__header
```

---

## 3. 组件规范（Composition API）

### 3.1 单文件组件结构
```vue
<template>
  <!-- 模板部分 -->
</template>

<script setup lang="ts">
// 1. 类型导入
import type { OrderVO, OrderQuery } from '@/types/order'

// 2. 外部依赖导入
import { ref, computed, watch, onMounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { storeToRefs } from 'pinia'

// 3. 内部模块导入
import { getOrderList, cancelOrder } from '@/api/modules/order'
import { useUserStore } from '@/stores/modules/user'
import { usePagination } from '@/composables/usePagination'

// 4. 子组件导入
import OrderStatusTag from './components/OrderStatusTag.vue'
import BaseEmpty from '@/components/base/BaseEmpty.vue'

// 5. Props & Emits 定义
const props = withDefaults(defineProps<{
  userId: number
  status?: number
  showFilter?: boolean
}>(), {
  showFilter: true,
})

const emit = defineEmits<{
  statusChange: [status: number]
  orderSelect: [order: OrderVO]
}>()

// 6. Store / Router
const router = useRouter()
const route = useRoute()
const userStore = useUserStore()
const { userInfo } = storeToRefs(userStore)

// 7. 响应式数据
const orderList = ref<OrderVO[]>([])
const isLoading = ref(false)
const activeTab = ref<number>(0)

// 8. 计算属性
const filteredOrders = computed(() => {
  if (activeTab.value === 0) return orderList.value
  return orderList.value.filter(o => o.status === activeTab.value)
})

const totalAmount = computed(() =>
  orderList.value.reduce((sum, o) => sum + o.payAmount, 0)
)

// 9. 方法
async function fetchOrders() {
  isLoading.value = true
  try {
    const { data } = await getOrderList({ userId: props.userId, status: props.status })
    orderList.value = data.list
  } finally {
    isLoading.value = false
  }
}

function handleTabChange(tab: number) {
  activeTab.value = tab
  emit('statusChange', tab)
}

async function handleCancelOrder(orderId: number) {
  await cancelOrder(orderId)
  await fetchOrders()
}

function navigateToDetail(orderId: number) {
  router.push({ name: 'OrderDetail', params: { id: orderId } })
}

// 10. 监听器
watch(() => props.status, (newVal) => {
  if (newVal !== undefined) {
    activeTab.value = newVal
  }
})

// 11. 生命周期
onMounted(() => {
  fetchOrders()
})

// 12. 暴露给父组件的方法（如需要）
defineExpose({ fetchOrders })
</script>

<style lang="scss" scoped>
/* 组件样式 */
</style>
```

### 3.2 组件规则
```
1. 必须使用 <script setup lang="ts">（Composition API + TypeScript）
2. 单文件组件顺序：<template> → <script setup> → <style scoped>
3. script setup 内部按上述编号顺序组织代码
4. Props 使用 TypeScript 接口定义，配合 withDefaults 设置默认值
5. Emits 使用 TypeScript 方式定义
6. 组件模板不超过 200 行，过长需拆分子组件
7. 模板中避免复杂表达式，使用 computed 提取
8. 必须使用 scoped 样式，避免全局污染
9. 每个组件只做一件事（单一职责）
```

---

## 4. 模板规范

### 4.1 模板语法
```vue
<template>
  <!-- 根元素（Vue 3支持多根元素，但建议有一个主容器） -->
  <div class="order-list">
    <!-- 条件渲染：用 v-if/v-else-if/v-else -->
    <div v-if="isLoading" class="order-list__loading">
      <BaseSpinner />
    </div>

    <template v-else-if="orderList.length > 0">
      <!-- 列表渲染：v-for 必须搭配 :key -->
      <OrderCard
        v-for="order in filteredOrders"
        :key="order.id"
        :order="order"
        @click="navigateToDetail(order.id)"
        @cancel="handleCancelOrder(order.id)"
      />
    </template>

    <BaseEmpty v-else description="暂无订单" />

    <!-- 事件绑定 -->
    <button
      class="order-list__load-more"
      :disabled="isLoadingMore"
      @click="handleLoadMore"
    >
      {{ isLoadingMore ? '加载中...' : '加载更多' }}
    </button>
  </div>
</template>
```

### 4.2 模板规则
```
1. 属性顺序（推荐）：
   - 定义类：is, v-is
   - 列表渲染：v-for（同元素必须有 :key）
   - 条件渲染：v-if, v-else-if, v-else, v-show
   - 唯一标识：ref, :key
   - 双向绑定：v-model
   - 其他属性：:class, :style, 自定义prop
   - 事件：@click, @change, 自定义emit

2. v-for 和 v-if 禁止用在同一元素上，使用 <template v-for> + 子元素 v-if

3. 使用简写：: 代替 v-bind，@ 代替 v-on，# 代替 v-slot

4. 超过3个属性时换行书写（每个属性一行）

5. 模板中只使用简单表达式，复杂逻辑抽到 computed 或 methods

6. 使用语义化标签（section, article, nav, header, footer等）
```

---

## 5. 组合式函数（Composables）

```typescript
// composables/usePagination.ts
import { ref, reactive } from 'vue'
import type { Ref } from 'vue'

interface PaginationOptions {
  defaultPageSize?: number
  immediate?: boolean
}

interface PaginationResult<T> {
  list: Ref<T[]>
  total: Ref<number>
  isLoading: Ref<boolean>
  pagination: {
    page: number
    pageSize: number
  }
  fetchData: () => Promise<void>
  handlePageChange: (page: number) => void
  handleSizeChange: (size: number) => void
  refresh: () => Promise<void>
}

export function usePagination<T>(
  apiFn: (params: any) => Promise<{ list: T[]; total: number }>,
  params?: Ref<Record<string, any>> | Record<string, any>,
  options: PaginationOptions = {},
): PaginationResult<T> {
  const { defaultPageSize = 20, immediate = true } = options

  const list = ref<T[]>([]) as Ref<T[]>
  const total = ref(0)
  const isLoading = ref(false)
  const pagination = reactive({
    page: 1,
    pageSize: defaultPageSize,
  })

  async function fetchData() {
    isLoading.value = true
    try {
      const queryParams = {
        page: pagination.page,
        pageSize: pagination.pageSize,
        ...(isRef(params) ? params.value : params),
      }
      const result = await apiFn(queryParams)
      list.value = result.list
      total.value = result.total
    } finally {
      isLoading.value = false
    }
  }

  function handlePageChange(page: number) {
    pagination.page = page
    fetchData()
  }

  function handleSizeChange(size: number) {
    pagination.pageSize = size
    pagination.page = 1
    fetchData()
  }

  async function refresh() {
    pagination.page = 1
    await fetchData()
  }

  if (immediate) {
    fetchData()
  }

  return { list, total, isLoading, pagination, fetchData, handlePageChange, handleSizeChange, refresh }
}
```

### 5.1 Composables 规则
```
1. 文件名以 use 开头：usePagination.ts, useAuth.ts
2. 函数名以 use 开头，返回响应式数据和方法
3. 使用 TypeScript 定义参数类型和返回类型
4. 一个文件只导出一个主要的组合式函数
5. 可复用逻辑优先抽到 composables，而不是 mixin
6. 在 setup 内同步调用（不能放在 if/循环中）
7. 生命周期钩子可以在 composables 内使用
```

---

## 6. 状态管理（Pinia）

```typescript
// stores/modules/cart.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import type { CartItem } from '@/types/cart'

export const useCartStore = defineStore('cart', () => {
  // State
  const items = ref<CartItem[]>([])
  const selectedIds = ref<Set<number>>(new Set())

  // Getters
  const totalCount = computed(() =>
    items.value.reduce((sum, item) => sum + item.quantity, 0)
  )

  const totalPrice = computed(() =>
    items.value
      .filter(item => selectedIds.value.has(item.id))
      .reduce((sum, item) => sum + item.price * item.quantity, 0)
  )

  const selectedItems = computed(() =>
    items.value.filter(item => selectedIds.value.has(item.id))
  )

  // Actions
  function addItem(item: CartItem) {
    const existing = items.value.find(i => i.skuId === item.skuId)
    if (existing) {
      existing.quantity += item.quantity
    } else {
      items.value.push({ ...item })
    }
  }

  function removeItem(itemId: number) {
    items.value = items.value.filter(i => i.id !== itemId)
    selectedIds.value.delete(itemId)
  }

  function updateQuantity(itemId: number, quantity: number) {
    const item = items.value.find(i => i.id === itemId)
    if (item) {
      item.quantity = Math.max(1, quantity)
    }
  }

  function clearCart() {
    items.value = []
    selectedIds.value.clear()
  }

  function toggleSelect(itemId: number) {
    if (selectedIds.value.has(itemId)) {
      selectedIds.value.delete(itemId)
    } else {
      selectedIds.value.add(itemId)
    }
  }

  function selectAll() {
    selectedIds.value = new Set(items.value.map(i => i.id))
  }

  return {
    items, selectedIds,
    totalCount, totalPrice, selectedItems,
    addItem, removeItem, updateQuantity, clearCart, toggleSelect, selectAll,
  }
}, {
  persist: true,  // pinia-plugin-persistedstate 持久化
})
```

### 6.1 Pinia 规则
```
1. 使用 Setup Store 语法（组合式风格），不使用 Options Store
2. Store 文件放在 stores/modules/ 下，按业务模块拆分
3. Store 命名：use + 模块名 + Store，如 useCartStore
4. defineStore 的 id 使用小写字母，如 'cart', 'user'
5. State 使用 ref/reactive 定义
6. Getters 使用 computed 定义
7. Actions 使用普通函数定义
8. 在组件中使用 storeToRefs() 解构响应式 state/getters
9. 需要持久化的 store 配置 persist 选项
10. 不在 store 中直接操作 DOM 或路由
```

---

## 7. API 请求规范

### 7.1 Axios 封装
```typescript
// api/request.ts
import axios from 'axios'
import type { AxiosInstance, AxiosRequestConfig, AxiosResponse } from 'axios'
import { useUserStore } from '@/stores/modules/user'
import router from '@/router'

interface ApiResult<T = any> {
  code: number
  message: string
  data: T
  timestamp: number
}

const service: AxiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 15000,
})

// 请求拦截器
service.interceptors.request.use((config) => {
  const userStore = useUserStore()
  if (userStore.token) {
    config.headers.Authorization = `Bearer ${userStore.token}`
  }
  return config
})

// 响应拦截器
service.interceptors.response.use(
  (response: AxiosResponse<ApiResult>) => {
    const { code, message, data } = response.data
    if (code === 200) {
      return data
    }
    if (code === 1002) {
      // 未登录，跳转登录页
      const userStore = useUserStore()
      userStore.logout()
      router.push({ name: 'Login', query: { redirect: router.currentRoute.value.fullPath } })
    }
    return Promise.reject(new Error(message || '请求失败'))
  },
  (error) => {
    const message = error.response?.data?.message || error.message || '网络异常'
    // 显示错误提示
    console.error('[API Error]', message)
    return Promise.reject(error)
  },
)

export default service
```

### 7.2 API 模块定义
```typescript
// api/modules/order.ts
import request from '@/api/request'
import type { OrderVO, OrderDetailVO, OrderCreateDTO, OrderPageQuery } from '@/types/order'
import type { PageResult } from '@/types/api'

/** 创建订单 */
export function createOrder(data: OrderCreateDTO) {
  return request.post<number>('/api/v1/orders', data)
}

/** 分页查询订单 */
export function getOrderPage(params: OrderPageQuery) {
  return request.get<PageResult<OrderVO>>('/api/v1/orders', { params })
}

/** 获取订单详情 */
export function getOrderDetail(id: number) {
  return request.get<OrderDetailVO>(`/api/v1/orders/${id}`)
}

/** 取消订单 */
export function cancelOrder(id: number) {
  return request.put<void>(`/api/v1/orders/${id}/cancel`)
}

/** 删除订单 */
export function deleteOrder(id: number) {
  return request.delete<void>(`/api/v1/orders/${id}`)
}
```

### 7.3 API 规则
```
1. 按业务模块拆分 API 文件（api/modules/order.ts）
2. 每个函数添加 JSDoc 注释
3. 使用 TypeScript 泛型定义请求/响应类型
4. URL 使用模板字符串拼接路径参数
5. GET 请求参数放 params，POST/PUT 请求参数放 body
6. 统一在拦截器处理 Token 注入和错误处理
7. 不在组件中直接使用 axios，必须通过封装后的 request
```

---

## 8. 路由规范

```typescript
// router/modules/order.ts
import type { RouteRecordRaw } from 'vue-router'

const orderRoutes: RouteRecordRaw[] = [
  {
    path: '/orders',
    name: 'OrderList',
    component: () => import('@/pages/order/OrderList.vue'),
    meta: {
      title: '我的订单',
      requiresAuth: true,
    },
  },
  {
    path: '/orders/:id',
    name: 'OrderDetail',
    component: () => import('@/pages/order/OrderDetail.vue'),
    meta: {
      title: '订单详情',
      requiresAuth: true,
    },
  },
]

export default orderRoutes
```

```typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'
import { useUserStore } from '@/stores/modules/user'
import orderRoutes from './modules/order'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/',
      name: 'Home',
      component: () => import('@/pages/home/HomePage.vue'),
      meta: { title: '首页' },
    },
    {
      path: '/login',
      name: 'Login',
      component: () => import('@/pages/auth/LoginPage.vue'),
      meta: { title: '登录' },
    },
    ...orderRoutes,
    {
      path: '/:pathMatch(.*)*',
      name: 'NotFound',
      component: () => import('@/pages/error/NotFound.vue'),
    },
  ],
  scrollBehavior: () => ({ top: 0 }),
})

// 路由守卫
router.beforeEach((to, from) => {
  document.title = `${to.meta.title || ''} - 社区商户APP`

  if (to.meta.requiresAuth) {
    const userStore = useUserStore()
    if (!userStore.isLoggedIn) {
      return { name: 'Login', query: { redirect: to.fullPath } }
    }
  }
})

export default router
```

### 8.1 路由规则
```
1. 路由按模块拆分到 router/modules/ 目录
2. 页面组件使用懒加载 () => import(...)
3. 路由 name 使用 PascalCase
4. 路由 path 使用 kebab-case
5. 敏感页面通过 meta.requiresAuth 标记，路由守卫统一校验
6. meta.title 用于页面标题
7. 使用 scrollBehavior 统一处理滚动行为
```

---

## 9. TypeScript 类型定义

```typescript
// types/order.d.ts

/** 订单状态枚举 */
export enum OrderStatus {
  PendingPay = 0,
  PendingAccept = 1,
  Preparing = 2,
  Delivering = 3,
  Completed = 4,
  Cancelled = 5,
}

/** 订单列表项 */
export interface OrderVO {
  id: number
  orderNo: string
  status: OrderStatus
  statusName: string
  totalAmount: number
  payAmount: number
  deliveryFee: number
  itemCount: number
  storeName: string
  createTime: string
  items: OrderItemVO[]
}

/** 订单明细 */
export interface OrderItemVO {
  id: number
  productId: number
  productName: string
  productImage: string
  skuName: string
  price: number
  quantity: number
}

/** 创建订单参数 */
export interface OrderCreateDTO {
  storeId: number
  addressId?: number
  deliveryType: number
  couponId?: number
  remark?: string
  items: {
    skuId: number
    quantity: number
  }[]
}

/** 订单分页查询参数 */
export interface OrderPageQuery {
  page?: number
  pageSize?: number
  status?: OrderStatus
  startTime?: string
  endTime?: string
}
```

```typescript
// types/api.d.ts

/** 分页结果 */
export interface PageResult<T> {
  list: T[]
  total: number
  page: number
  pageSize: number
}

/** API响应包装 */
export interface ApiResult<T = any> {
  code: number
  message: string
  data: T
  timestamp: number
}
```

---

## 10. 性能优化规范

```
1. 组件懒加载
   - 路由页面使用 () => import(...)
   - 大型弹窗组件使用 defineAsyncComponent

2. 列表优化
   - 长列表使用虚拟滚动（vue-virtual-scroller）
   - v-for 必须使用唯一且稳定的 :key（优先使用id，禁止使用index）
   - 使用 v-memo 缓存不常变的列表项

3. 响应式优化
   - 大型只读数据使用 shallowRef / shallowReactive
   - 避免不必要的深层响应式（大数组/大对象）
   - computed 替代模板中的复杂表达式

4. 资源优化
   - 图片使用懒加载（v-lazy / Intersection Observer）
   - 图片使用CDN + WebP格式 + 按需缩放
   - 合理使用 keep-alive 缓存页面组件

5. 请求优化
   - 接口防抖/节流（搜索输入用 debounce）
   - 取消重复请求（页面切换时 abort）
   - 合理使用缓存策略
```

---

## 11. 代码质量工具配置

```
ESLint      → 代码风格检查（使用 @antfu/eslint-config 或 eslint-plugin-vue）
Prettier    → 代码格式化
TypeScript  → 类型检查（strict: true）
Husky       → Git hooks（提交前检查）
lint-staged → 只检查暂存文件

// .eslintrc 核心规则
{
  "rules": {
    "vue/multi-word-component-names": "error",
    "vue/component-api-style": ["error", ["script-setup"]],
    "vue/define-macros-order": "error",
    "vue/no-unused-refs": "warn",
    "vue/no-v-html": "warn",
    "@typescript-eslint/no-explicit-any": "warn",
    "@typescript-eslint/no-unused-vars": "error"
  }
}
```
