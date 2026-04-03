# JavaScript 编码规范

> 适用范围：所有前端 JavaScript 代码（ES6+）
> 运行环境：现代浏览器、Node.js 18+

---

## 1. 基本规则

### 1.1 代码格式
```
缩进          → 2个空格（禁止Tab）
行宽          → 不超过100字符
分号          → 不加分号（配合ESLint自动处理，团队统一即可）
引号          → 单引号 '（JSX中使用双引号 "）
尾逗号        → 多行结构添加尾逗号（trailing comma）
大括号        → K&R风格（左括号不换行）
空行          → 函数之间空一行，逻辑段落之间空一行
```

### 1.2 格式示例
```javascript
// 对象/数组：多行时添加尾逗号
const config = {
  name: 'community-app',
  version: '1.0.0',
  features: [
    'ordering',
    'payment',
    'membership',
  ],
}

// 函数
function calculatePrice(items, coupon) {
  const subtotal = items.reduce((sum, item) => sum + item.price * item.quantity, 0)
  const discount = coupon ? coupon.value : 0
  return Math.max(0, subtotal - discount)
}

// 条件语句
if (order.status === OrderStatus.Pending) {
  processOrder(order)
} else if (order.status === OrderStatus.Cancelled) {
  refundOrder(order)
} else {
  logUnknownStatus(order)
}
```

---

## 2. 变量与常量

### 2.1 声明规则
```javascript
// 优先使用 const，需要重新赋值时使用 let，禁止使用 var
const MAX_RETRY = 3
const API_BASE_URL = '/api/v1'

let currentPage = 1
let isLoading = false

// 禁止
var count = 0  // ❌ 不使用 var

// 一个 const/let 声明一个变量
const name = 'order'
const status = 1
// 不要：const name = 'order', status = 1
```

### 2.2 命名规则
```javascript
// 变量/函数：camelCase
const userName = '张三'
const orderList = []
function getUserInfo() {}

// 常量：UPPER_SNAKE_CASE
const MAX_PAGE_SIZE = 100
const ORDER_STATUS = { PENDING: 0, COMPLETED: 4 }

// 布尔变量：is/has/can/should 前缀
const isActive = true
const hasPermission = false
const canEdit = true
const shouldRefresh = false

// 私有属性/方法（约定）：_ 前缀
const _internalCache = new Map()
function _parseResponse(data) {}

// 类名：PascalCase
class OrderManager {}
class ShoppingCart {}

// 枚举/常量对象：PascalCase
const OrderStatus = {
  PendingPay: 0,
  PendingAccept: 1,
  Completed: 4,
}
```

---

## 3. 函数

### 3.1 函数声明
```javascript
// 具名函数（顶层函数声明）
function createOrder(items, address) {
  // ...
}

// 箭头函数（回调、短函数）
const double = (n) => n * 2

const formatPrice = (price) => {
  return `¥${price.toFixed(2)}`
}

// 参数默认值
function paginate(list, page = 1, pageSize = 20) {
  const start = (page - 1) * pageSize
  return list.slice(start, start + pageSize)
}

// 解构参数（参数超过3个时使用对象参数）
function createOrder({ userId, storeId, items, couponId = null, remark = '' }) {
  // ...
}

// 调用
createOrder({
  userId: 1001,
  storeId: 2001,
  items: cartItems,
  remark: '不要辣',
})

// rest 参数
function mergeConfigs(...configs) {
  return Object.assign({}, ...configs)
}
```

### 3.2 函数规则
```
1. 单一职责：一个函数只做一件事
2. 函数体不超过 50 行（超过则拆分）
3. 参数不超过 3 个（超过则使用对象参数）
4. 不修改传入参数（纯函数优先）
5. 有返回值的函数，所有分支都应有明确返回值
6. 避免副作用（修改全局变量、DOM操作等集中管理）
7. 回调函数和短函数使用箭头函数
8. 顶层公共函数使用 function 声明（可被提升）
```

---

## 4. 对象与数组

### 4.1 对象操作
```javascript
// 对象简写
const name = '商品A'
const price = 99.9
const product = { name, price }  // 属性简写

// 方法简写
const cart = {
  items: [],
  add(item) {       // 方法简写
    this.items.push(item)
  },
}

// 计算属性名
const key = 'status'
const obj = { [key]: 'active' }

// 展开运算符（浅拷贝/合并）
const defaults = { pageSize: 20, page: 1 }
const query = { ...defaults, page: 3 }

// 解构赋值
const { id, status, payAmount: amount } = order  // 重命名
const { items = [] } = order  // 默认值

// 可选链
const cityName = order?.address?.city?.name
const firstItem = order?.items?.[0]

// 空值合并
const pageSize = query.pageSize ?? 20  // 只在 null/undefined 时使用默认值
```

### 4.2 数组操作
```javascript
// 展开运算符
const newItems = [...oldItems, newItem]
const merged = [...arr1, ...arr2]

// 解构
const [first, second, ...rest] = items
const [, , third] = items  // 跳过前两个

// 数组方法链（优先使用函数式方法，避免 for 循环）
const totalPrice = orders
  .filter((order) => order.status === OrderStatus.Completed)
  .map((order) => order.payAmount)
  .reduce((sum, amount) => sum + amount, 0)

// 查找
const found = orders.find((o) => o.id === targetId)
const exists = orders.some((o) => o.status === OrderStatus.Pending)
const allCompleted = orders.every((o) => o.status === OrderStatus.Completed)
const index = orders.findIndex((o) => o.id === targetId)

// 转换
const names = orders.map((o) => o.name)
const activeOrders = orders.filter((o) => o.isActive)
const grouped = orders.reduce((map, o) => {
  const key = o.status
  map[key] = map[key] || []
  map[key].push(o)
  return map
}, {})

// 扁平化
const allItems = orders.flatMap((o) => o.items)

// 去重
const uniqueIds = [...new Set(orders.map((o) => o.userId))]

// 排序（不修改原数组）
const sorted = [...orders].sort((a, b) => b.createTime - a.createTime)
```

### 4.3 规则
```
1. 使用展开运算符代替 Object.assign / Array.concat
2. 使用解构赋值获取对象/数组值
3. 使用 ?. 可选链代替层层判空
4. 使用 ?? 空值合并代替 || （避免 0/'' 被误判为 falsy）
5. 优先使用数组方法（map/filter/reduce）代替 for 循环
6. 不直接修改数组/对象，创建新的副本（不可变数据）
7. 排序前先拷贝数组（sort 会修改原数组）
```

---

## 5. 异步编程

### 5.1 async/await（推荐）
```javascript
// 优先使用 async/await
async function fetchOrderDetail(orderId) {
  try {
    const order = await getOrder(orderId)
    const store = await getStore(order.storeId)
    return { ...order, storeName: store.name }
  } catch (error) {
    console.error('[fetchOrderDetail] 失败:', error.message)
    throw error
  }
}

// 并发请求使用 Promise.all
async function fetchDashboardData() {
  const [orders, revenue, customers] = await Promise.all([
    getOrderStats(),
    getRevenueStats(),
    getCustomerStats(),
  ])
  return { orders, revenue, customers }
}

// 部分失败容忍使用 Promise.allSettled
async function batchSendNotifications(userIds) {
  const results = await Promise.allSettled(
    userIds.map((id) => sendNotification(id)),
  )
  const failed = results.filter((r) => r.status === 'rejected')
  if (failed.length > 0) {
    console.warn(`${failed.length}/${userIds.length} 通知发送失败`)
  }
}
```

### 5.2 Promise 使用规则
```javascript
// 创建 Promise
function delay(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms))
}

// 超时控制
function fetchWithTimeout(url, timeout = 5000) {
  return Promise.race([
    fetch(url),
    new Promise((_, reject) =>
      setTimeout(() => reject(new Error('请求超时')), timeout),
    ),
  ])
}
```

### 5.3 异步规则
```
1. 优先使用 async/await，代码更清晰
2. async 函数必须有 try/catch 错误处理（或由上层统一处理）
3. 无依赖关系的异步操作使用 Promise.all 并发执行
4. 避免在循环中使用 await（改用 Promise.all）
5. 不使用回调嵌套（callback hell）
6. Promise 链不超过 3 层，超过则重构为 async/await
```

---

## 6. 模块化（ES Modules）

### 6.1 导入导出
```javascript
// 具名导出（推荐）
export function formatPrice(price) {
  return `¥${price.toFixed(2)}`
}

export function formatDate(date) {
  return new Intl.DateTimeFormat('zh-CN').format(date)
}

export const ORDER_STATUS = {
  PENDING: 0,
  COMPLETED: 4,
}

// 默认导出（每个文件最多一个，用于组件/类）
export default class OrderService {
  // ...
}

// 导入
import OrderService from './OrderService'                    // 默认导入
import { formatPrice, formatDate } from './format'           // 具名导入
import { formatPrice as fmtPrice } from './format'           // 重命名
import * as utils from './utils'                             // 命名空间导入（慎用）
import type { OrderVO } from './types'                       // 类型导入（TS）
```

### 6.2 模块规则
```
1. 使用 ES Modules（import/export），不使用 CommonJS（require/module.exports）
2. 每个文件是一个模块，功能单一
3. 导入语句放在文件顶部，分组排列：
   - 第三方库
   - 项目内模块
   - 同级/相对模块
   - 类型导入
4. 使用具名导出（易于重构和 tree-shaking），组件可用默认导出
5. 避免循环依赖
6. 不使用通配符导入 import *（不利于 tree-shaking）
7. 动态导入用于代码分割：const module = await import('./heavy-module')
```

---

## 7. 错误处理

```javascript
// 自定义错误类
class BusinessError extends Error {
  constructor(code, message) {
    super(message)
    this.name = 'BusinessError'
    this.code = code
  }
}

// 错误处理
async function createOrder(data) {
  // 参数校验
  if (!data.items?.length) {
    throw new BusinessError(1001, '商品列表不能为空')
  }

  try {
    const result = await api.post('/orders', data)
    return result
  } catch (error) {
    if (error instanceof BusinessError) {
      // 业务错误，展示给用户
      showToast(error.message)
    } else if (error.name === 'AbortError') {
      // 请求被取消，忽略
      console.debug('请求已取消')
    } else {
      // 系统错误，上报并提示
      reportError(error)
      showToast('系统繁忙，请稍后重试')
    }
    throw error
  }
}

// 全局错误捕获
window.addEventListener('unhandledrejection', (event) => {
  console.error('未处理的Promise拒绝:', event.reason)
  reportError(event.reason)
})
```

### 7.1 错误处理规则
```
1. 不使用空 catch（至少打印日志或上报）
2. 不捕获错误后静默忽略（吞掉错误）
3. 区分业务错误和系统错误，分别处理
4. API 请求统一在拦截器中处理通用错误
5. 组件级别使用 ErrorBoundary（React）捕获渲染错误
6. 全局监听 unhandledrejection 和 error 事件
```

---

## 8. 条件与比较

```javascript
// 使用严格相等 ===，禁止 ==
if (status === 0) {}
if (name === '') {}
if (value === null) {}

// 简化布尔判断
if (isActive) {}           // 而不是 if (isActive === true)
if (!isActive) {}          // 而不是 if (isActive === false)

// 使用可选链简化判空
const city = user?.address?.city  // 而不是 user && user.address && user.address.city

// 使用空值合并简化默认值
const size = config.pageSize ?? 20  // 而不是 config.pageSize !== null && config.pageSize !== undefined ? config.pageSize : 20

// 多条件使用 includes
if (['pending', 'processing', 'delivering'].includes(status)) {}
// 而不是 if (status === 'pending' || status === 'processing' || status === 'delivering')

// 使用 Map/Object 代替长 switch/if-else
const statusHandlers = {
  pending: handlePending,
  completed: handleCompleted,
  cancelled: handleCancelled,
}
const handler = statusHandlers[status]
if (handler) handler(order)

// 提前返回减少嵌套（Guard Clauses）
function processOrder(order) {
  if (!order) return null
  if (order.status === 'cancelled') return null
  if (!order.items?.length) throw new Error('订单没有商品')

  // 主逻辑（减少嵌套层级）
  return calculateTotal(order.items)
}
```

---

## 9. 字符串处理

```javascript
// 使用模板字符串
const message = `订单 ${orderNo} 已创建，共 ${itemCount} 件商品`

// 多行字符串
const html = `
  <div class="order-card">
    <h3>${order.name}</h3>
    <p>¥${order.price.toFixed(2)}</p>
  </div>
`

// 标签模板（用于安全处理）
function safeHtml(strings, ...values) {
  return strings.reduce((result, str, i) => {
    const value = values[i - 1]
    return result + escapeHtml(value) + str
  })
}

// 字符串方法
str.startsWith('prefix')
str.endsWith('suffix')
str.includes('search')
str.padStart(10, '0')
str.trimStart()
str.replaceAll('old', 'new')
```

---

## 10. 解构与展开

```javascript
// 对象解构
const { name, price, status = 'active' } = product
const { address: { city, street } } = order  // 嵌套解构（不超过2层）

// 数组解构
const [first, ...rest] = items
const [, second] = items  // 跳过第一个

// 函数参数解构
function renderOrder({ id, name, items = [] }) {}

// 展开运算符 — 浅拷贝
const newOrder = { ...order, status: 'completed' }
const allItems = [...existingItems, ...newItems]

// 对象剩余属性
const { password, ...safeUser } = user  // 排除敏感字段
```

---

## 11. 最佳实践

```
1. 不使用 eval()、new Function()（安全风险）
2. 不使用 with 语句
3. 不使用 arguments，使用 rest 参数 ...args
4. 不修改内置原型（Array.prototype, Object.prototype等）
5. 使用 const 声明不会被重新赋值的变量
6. 使用 Number.isNaN() 代替 isNaN()
7. 使用 Object.keys/values/entries 遍历对象
8. 使用 Array.isArray() 判断数组
9. 使用 structuredClone() 或 JSON 方式深拷贝（注意 JSON 局限性）
10. 数字计算注意浮点精度（金额计算用整数分或专用库）
11. 避免隐式类型转换，显式转换：Number(), String(), Boolean()
12. console.log 调试代码提交前必须清除
```
