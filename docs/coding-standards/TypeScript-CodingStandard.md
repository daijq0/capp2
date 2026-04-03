# TypeScript 编码规范

> 适用范围：所有前端项目（Vue 3 / React）和 Node.js 后端
> TypeScript版本：5.x+
> 严格模式：strict: true

---

## 1. 基本配置

### 1.1 tsconfig.json 推荐配置
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "react-jsx",
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

### 1.2 严格模式说明
```
strict: true 等同于启用以下所有选项：
- strictNullChecks       → null/undefined 需要显式处理
- strictFunctionTypes    → 函数参数双变检查
- strictBindCallApply    → bind/call/apply 参数类型检查
- strictPropertyInitialization → 类属性必须初始化
- noImplicitAny          → 禁止隐式 any
- noImplicitThis         → 禁止隐式 this
- alwaysStrict           → 始终严格模式
```

---

## 2. 类型定义规范

### 2.1 基本类型
```typescript
// 原始类型 — 使用小写
const name: string = '商品A'
const price: number = 99.9
const isActive: boolean = true
const id: bigint = 1001n

// 数组
const items: string[] = ['A', 'B', 'C']          // 推荐
const items: Array<string> = ['A', 'B', 'C']     // 泛型语法（复杂类型时使用）
const matrix: number[][] = [[1, 2], [3, 4]]

// 元组
const pair: [string, number] = ['price', 99.9]
const record: [id: number, name: string, active: boolean] = [1, 'A', true]  // 命名元组

// 联合类型
type Status = 'pending' | 'completed' | 'cancelled'
type ID = string | number

// 字面量类型
type Direction = 'up' | 'down' | 'left' | 'right'
type HttpMethod = 'GET' | 'POST' | 'PUT' | 'DELETE'
```

### 2.2 接口（Interface）
```typescript
// 数据结构优先使用 interface（可扩展/合并）
interface OrderVO {
  id: number
  orderNo: string
  status: OrderStatus
  statusName: string
  totalAmount: number
  payAmount: number
  deliveryFee: number
  remark?: string                          // 可选属性
  readonly createTime: string              // 只读属性
  items: OrderItemVO[]
}

interface OrderItemVO {
  id: number
  productId: number
  productName: string
  productImage: string
  skuName: string
  price: number
  quantity: number
}

// 接口继承
interface OrderDetailVO extends OrderVO {
  address: AddressVO
  delivery: DeliveryVO
  payment: PaymentVO
  timeline: OrderTimelineItem[]
}

// 索引签名
interface StringMap {
  [key: string]: string
}

interface NumberRecord {
  [key: string]: number | undefined  // 配合 noUncheckedIndexedAccess
}
```

### 2.3 类型别名（Type）
```typescript
// 联合类型、交叉类型、工具类型用 type
type OrderStatus = 'pending' | 'completed' | 'cancelled'
type ID = string | number
type Nullable<T> = T | null
type MaybeArray<T> = T | T[]

// 函数类型
type Formatter = (value: number) => string
type AsyncFn<T> = () => Promise<T>
type EventHandler<E = Event> = (event: E) => void

// 交叉类型
type OrderWithStore = OrderVO & { storeName: string; storePhone: string }

// 映射类型
type Readonly<T> = { readonly [K in keyof T]: T[K] }
type Partial<T> = { [K in keyof T]?: T[K] }

// 条件类型
type ApiResponse<T> = T extends void ? { code: number; message: string }
  : { code: number; message: string; data: T }
```

### 2.4 Interface vs Type 选择
```
使用 interface:
- 定义对象/类的结构（数据模型、DTO、VO、Props）
- 需要 extends 继承的场景
- 需要声明合并的场景（如扩展第三方库类型）

使用 type:
- 联合类型、交叉类型
- 元组类型
- 函数类型签名
- 工具类型/映射类型/条件类型
- 基本类型别名
```

---

## 3. 枚举

```typescript
// 数字枚举（对应后端 int 类型字段）
enum OrderStatus {
  PendingPay = 0,
  PendingAccept = 1,
  Preparing = 2,
  Delivering = 3,
  Completed = 4,
  Cancelled = 5,
  Refunding = 6,
  Refunded = 7,
}

// 字符串枚举（前端内部状态/路由等）
enum PageName {
  Home = 'Home',
  OrderList = 'OrderList',
  OrderDetail = 'OrderDetail',
  Cart = 'Cart',
  Profile = 'Profile',
}

// 枚举使用
function getStatusLabel(status: OrderStatus): string {
  const labels: Record<OrderStatus, string> = {
    [OrderStatus.PendingPay]: '待支付',
    [OrderStatus.PendingAccept]: '待接单',
    [OrderStatus.Preparing]: '制作中',
    [OrderStatus.Delivering]: '配送中',
    [OrderStatus.Completed]: '已完成',
    [OrderStatus.Cancelled]: '已取消',
    [OrderStatus.Refunding]: '退款中',
    [OrderStatus.Refunded]: '已退款',
  }
  return labels[status]
}

// 替代方案：const 枚举（编译后被内联，零运行时开销）
const enum HttpStatus {
  OK = 200,
  BadRequest = 400,
  Unauthorized = 401,
  NotFound = 404,
}

// 替代方案：as const 对象（推荐，更灵活）
const ORDER_STATUS = {
  PendingPay: 0,
  PendingAccept: 1,
  Completed: 4,
  Cancelled: 5,
} as const

type OrderStatusValue = typeof ORDER_STATUS[keyof typeof ORDER_STATUS]
// 结果：0 | 1 | 4 | 5
```

---

## 4. 泛型

### 4.1 泛型函数
```typescript
// 基本泛型
function first<T>(arr: T[]): T | undefined {
  return arr[0]
}

// 多泛型参数
function mapObject<K extends string, V, R>(
  obj: Record<K, V>,
  fn: (value: V, key: K) => R,
): Record<K, R> {
  const result = {} as Record<K, R>
  for (const key in obj) {
    result[key] = fn(obj[key], key)
  }
  return result
}

// 泛型约束
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key]
}

// API请求泛型
async function apiGet<T>(url: string, params?: Record<string, any>): Promise<T> {
  const response = await fetch(url + '?' + new URLSearchParams(params))
  const result: ApiResult<T> = await response.json()
  if (result.code !== 200) {
    throw new Error(result.message)
  }
  return result.data
}

// 使用
const order = await apiGet<OrderDetailVO>(`/api/v1/orders/${id}`)
const orders = await apiGet<PageResult<OrderVO>>('/api/v1/orders', { page: 1 })
```

### 4.2 泛型接口
```typescript
// 分页结果
interface PageResult<T> {
  list: T[]
  total: number
  page: number
  pageSize: number
}

// API响应
interface ApiResult<T = unknown> {
  code: number
  message: string
  data: T
  timestamp: number
}

// 树形结构
interface TreeNode<T> {
  data: T
  children?: TreeNode<T>[]
  parent?: TreeNode<T>
}
```

### 4.3 泛型规则
```
1. 泛型参数命名：T（类型）、K（键）、V（值）、R（返回值）、E（元素）
2. 有意义时使用描述性名称：TData, TResponse, TItem
3. 使用 extends 约束泛型范围
4. 不要为了用泛型而用泛型（类型固定时直接写具体类型）
5. 默认泛型参数：<T = unknown>（调用方可省略）
```

---

## 5. 类型守卫与类型收窄

```typescript
// typeof 类型守卫
function formatValue(value: string | number): string {
  if (typeof value === 'string') {
    return value.trim()  // value 被收窄为 string
  }
  return value.toFixed(2)  // value 被收窄为 number
}

// instanceof 类型守卫
function handleError(error: unknown) {
  if (error instanceof BusinessError) {
    showToast(error.message)
  } else if (error instanceof Error) {
    reportError(error)
  } else {
    console.error('未知错误', error)
  }
}

// in 类型守卫
interface Cat { meow(): void }
interface Dog { bark(): void }

function makeSound(animal: Cat | Dog) {
  if ('meow' in animal) {
    animal.meow()
  } else {
    animal.bark()
  }
}

// 自定义类型守卫（类型谓词）
interface SuccessResult<T> { success: true; data: T }
interface ErrorResult { success: false; error: string }
type Result<T> = SuccessResult<T> | ErrorResult

function isSuccess<T>(result: Result<T>): result is SuccessResult<T> {
  return result.success === true
}

function handleResult(result: Result<OrderVO>) {
  if (isSuccess(result)) {
    console.log(result.data.orderNo)  // 安全访问 data
  } else {
    console.error(result.error)       // 安全访问 error
  }
}

// 断言函数
function assertNonNull<T>(value: T | null | undefined, message?: string): asserts value is T {
  if (value == null) {
    throw new Error(message ?? '值不能为空')
  }
}

function processOrder(order: OrderVO | null) {
  assertNonNull(order, '订单不存在')
  console.log(order.orderNo)  // 此处 order 已被收窄为 OrderVO
}
```

---

## 6. 工具类型

```typescript
// TypeScript 内置工具类型常用列表

// Partial<T> — 所有属性变为可选
type UpdateDTO = Partial<OrderVO>

// Required<T> — 所有属性变为必填
type StrictConfig = Required<AppConfig>

// Readonly<T> — 所有属性变为只读
type FrozenOrder = Readonly<OrderVO>

// Pick<T, K> — 选取部分属性
type OrderSummary = Pick<OrderVO, 'id' | 'orderNo' | 'status' | 'payAmount'>

// Omit<T, K> — 排除部分属性
type OrderCreateDTO = Omit<OrderVO, 'id' | 'createTime' | 'updateTime'>

// Record<K, V> — 键值对映射
type StatusLabelMap = Record<OrderStatus, string>
const statusLabels: StatusLabelMap = {
  [OrderStatus.PendingPay]: '待支付',
  [OrderStatus.Completed]: '已完成',
  // ...
}

// Extract<T, U> — 提取联合类型中匹配的成员
type ActiveStatus = Extract<OrderStatus, OrderStatus.PendingPay | OrderStatus.Preparing>

// Exclude<T, U> — 排除联合类型中匹配的成员
type TerminalStatus = Exclude<OrderStatus, OrderStatus.PendingPay | OrderStatus.Preparing>

// NonNullable<T> — 排除 null 和 undefined
type SafeString = NonNullable<string | null | undefined>  // string

// ReturnType<T> — 获取函数返回类型
type OrderResult = ReturnType<typeof createOrder>

// Parameters<T> — 获取函数参数类型
type CreateOrderParams = Parameters<typeof createOrder>

// Awaited<T> — 解包 Promise 类型
type OrderData = Awaited<ReturnType<typeof fetchOrder>>  // OrderVO
```

### 6.1 自定义工具类型
```typescript
// 深度 Partial
type DeepPartial<T> = {
  [K in keyof T]?: T[K] extends object ? DeepPartial<T[K]> : T[K]
}

// 深度 Readonly
type DeepReadonly<T> = {
  readonly [K in keyof T]: T[K] extends object ? DeepReadonly<T[K]> : T[K]
}

// 可空类型
type Nullable<T> = T | null
type Maybe<T> = T | null | undefined

// 值类型提取
type ValueOf<T> = T[keyof T]
```

---

## 7. 类型断言与类型转换

```typescript
// as 断言（尽量少用，优先使用类型守卫）
const input = document.getElementById('name') as HTMLInputElement
input.value = '张三'

// 非空断言 !（确定不为null时使用，慎用）
const element = document.querySelector('.container')!

// satisfies 操作符（TS 4.9+，推荐）
// 既能检查类型，又保留字面量类型
const config = {
  apiUrl: 'https://api.example.com',
  timeout: 5000,
  retries: 3,
} satisfies Record<string, string | number>
// config.apiUrl 的类型是 string（而非 string | number）
// config.timeout 的类型是 number

// const 断言
const STATUS = {
  PENDING: 0,
  COMPLETED: 4,
} as const
// typeof STATUS.PENDING → 0（字面量类型，而非 number）
```

### 7.1 断言规则
```
1. 优先使用类型守卫（typeof/instanceof/in/自定义守卫）自然收窄类型
2. as 断言仅在类型系统无法推断时使用
3. 禁止使用 as any（除非在测试代码中模拟）
4. 避免使用非空断言 !（用可选链 ?. 或条件判断替代）
5. 使用 satisfies 替代 as（保留更精确的类型推断）
6. unknown 优于 any（强制类型检查）
```

---

## 8. 函数类型

```typescript
// 函数签名
function add(a: number, b: number): number {
  return a + b
}

// 箭头函数类型
const formatPrice: (price: number) => string = (price) => {
  return `¥${price.toFixed(2)}`
}

// 函数重载
function createElement(tag: 'input'): HTMLInputElement
function createElement(tag: 'div'): HTMLDivElement
function createElement(tag: 'a'): HTMLAnchorElement
function createElement(tag: string): HTMLElement {
  return document.createElement(tag)
}

// 泛型函数
async function fetchData<T>(url: string): Promise<T> {
  const res = await fetch(url)
  return res.json()
}

// 回调函数类型
type OnSuccess<T> = (data: T) => void
type OnError = (error: Error) => void

function request<T>(
  url: string,
  onSuccess: OnSuccess<T>,
  onError?: OnError,
): void {
  // ...
}

// void vs undefined
function logMessage(msg: string): void {        // 不关心返回值
  console.log(msg)
}
function getUndefined(): undefined {             // 明确返回 undefined
  return undefined
}
```

---

## 9. 模块与导入

```typescript
// 类型导入（编译后不会保留，减小产物体积）
import type { OrderVO, OrderStatus } from '@/types/order'
import type { FC, ReactNode } from 'react'

// 混合导入
import { ref, computed } from 'vue'
import type { Ref, ComputedRef } from 'vue'

// 或使用内联类型导入
import { ref, computed, type Ref, type ComputedRef } from 'vue'

// 类型导出
export type { OrderVO, OrderCreateDTO }
export { OrderStatus }
```

### 9.1 导入规则
```
1. 类型导入使用 import type（或内联 type 关键字）
2. 类型导出使用 export type
3. 导入排序：
   - 第三方类型
   - 第三方模块
   - 项目类型
   - 项目模块
   - 相对路径模块
4. 使用路径别名 @/ 代替深层相对路径
```

---

## 10. 禁止事项与最佳实践

### 10.1 禁止
```typescript
// ❌ 禁止使用 any（用 unknown 替代）
function process(data: any) { }           // ❌
function process(data: unknown) { }       // ✅

// ❌ 禁止使用 @ts-ignore（用 @ts-expect-error 替代，需说明原因）
// @ts-ignore                              // ❌
// @ts-expect-error — 第三方库类型定义缺失   // ✅（有注释说明原因）

// ❌ 禁止类型断言为 any
const value = something as any             // ❌

// ❌ 禁止使用 Function 类型
function on(event: string, handler: Function) { }  // ❌
function on(event: string, handler: () => void) { }  // ✅

// ❌ 禁止使用 Object/String/Number/Boolean 包装类型
let name: String = 'test'                  // ❌ 包装类型
let name: string = 'test'                  // ✅ 原始类型

// ❌ 禁止不处理 Promise
fetchData()                                // ❌ 未 await 也未 .catch
await fetchData()                          // ✅
fetchData().catch(handleError)             // ✅
void fetchData()                           // ✅ 明确表示忽略返回值
```

### 10.2 最佳实践
```typescript
// ✅ 使用 unknown 代替 any，然后用类型守卫收窄
function safeJsonParse(json: string): unknown {
  return JSON.parse(json)
}

const data = safeJsonParse(text)
if (isOrderVO(data)) {
  console.log(data.orderNo)
}

// ✅ 使用 Record 代替 object/{}
function processConfig(config: Record<string, unknown>) { }

// ✅ 使用模板字面量类型
type EventName = `on${Capitalize<string>}`
type CssUnit = `${number}px` | `${number}rem` | `${number}%`

// ✅ 使用 const 断言精确类型
const routes = ['/', '/orders', '/cart'] as const
type Route = typeof routes[number]  // '/' | '/orders' | '/cart'

// ✅ 使用可区分联合（Discriminated Unions）
type ApiResult<T> =
  | { success: true; data: T }
  | { success: false; error: string }

function handleResult(result: ApiResult<OrderVO>) {
  if (result.success) {
    // result.data 可用
  } else {
    // result.error 可用
  }
}

// ✅ 使用 satisfies 保留字面量类型
const theme = {
  primary: '#ff6b35',
  background: '#ffffff',
} satisfies Record<string, string>

// ✅ 函数返回类型显式声明（公共API）
export function calculateDiscount(price: number, rate: number): number {
  return Math.round(price * rate * 100) / 100
}

// ✅ 使用 NoInfer 防止泛型推断污染（TS 5.4+）
function createStore<T>(initial: T, validate: (value: NoInfer<T>) => boolean) { }
```
