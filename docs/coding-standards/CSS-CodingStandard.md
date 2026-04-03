# CSS 编码规范

> 适用范围：所有前端样式代码
> 预处理器：SCSS/Sass
> 方案：CSS Modules + SCSS（Vue用scoped，React用CSS Modules）

---

## 1. 命名规范

### 1.1 BEM 命名法（推荐）
```css
/* Block（块）：独立的组件 */
.order-card { }

/* Element（元素）：块的组成部分，双下划线 __ 连接 */
.order-card__header { }
.order-card__title { }
.order-card__price { }
.order-card__footer { }

/* Modifier（修饰符）：状态或变体，双连字符 -- 连接 */
.order-card--active { }
.order-card--disabled { }
.order-card__title--highlight { }

/* 实际使用 */
.order-card { }
.order-card--pending { }
.order-card--completed { }
.order-card__header { }
.order-card__status { }
.order-card__status--warning { }
.order-card__item-list { }
.order-card__footer { }
```

### 1.2 命名规则
```
1. 使用 kebab-case（小写+连字符）
   .product-list { }      ✅
   .productList { }       ❌ 不用驼峰
   .product_list { }      ❌ 不用下划线

2. 名称有意义，描述功能而非外观
   .error-message { }     ✅ 描述功能
   .red-text { }          ❌ 描述外观

3. 不使用 ID 选择器做样式（ID用于JS，class用于CSS）
   #header { }            ❌
   .header { }            ✅

4. 避免过深嵌套（不超过3层）
   .order .list .item .name { }  ❌ 4层
   .order-list__item-name { }    ✅ BEM扁平化

5. 不使用 !important（除非覆盖第三方库样式）

6. 不使用通配符选择器 *（性能差）
```

---

## 2. 代码格式

### 2.1 基本格式
```css
/* 缩进：2个空格 */
/* 选择器与大括号之间有空格 */
/* 属性值冒号后有空格 */
/* 每个属性独占一行 */
/* 结束大括号独占一行 */

.order-card {
  display: flex;
  flex-direction: column;
  padding: 16px;
  margin-bottom: 12px;
  border-radius: 8px;
  background-color: #fff;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

/* 多个选择器各占一行 */
.order-card__title,
.order-card__subtitle {
  font-weight: 500;
  color: #333;
}

/* 单行规则（只有1个属性时可选单行） */
.icon-small { width: 16px; }
.icon-medium { width: 24px; }
.icon-large { width: 32px; }
```

### 2.2 属性书写顺序
```css
.component {
  /* 1. 布局定位 */
  display: flex;
  position: relative;
  top: 0;
  right: 0;
  z-index: 10;
  float: none;

  /* 2. 盒模型 */
  width: 100%;
  max-width: 600px;
  height: auto;
  min-height: 48px;
  padding: 16px;
  margin: 0 auto;
  box-sizing: border-box;
  overflow: hidden;

  /* 3. 弹性/网格布局 */
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 8px;

  /* 4. 排版文字 */
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  font-size: 14px;
  font-weight: 400;
  line-height: 1.5;
  text-align: left;
  color: #333;
  white-space: nowrap;
  text-overflow: ellipsis;

  /* 5. 视觉样式 */
  background-color: #fff;
  border: 1px solid #e8e8e8;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  opacity: 1;

  /* 6. 动画过渡 */
  transition: all 0.3s ease;
  animation: fadeIn 0.3s;
  transform: translateY(0);

  /* 7. 其他 */
  cursor: pointer;
  pointer-events: auto;
  user-select: none;
}
```

---

## 3. SCSS 规范

### 3.1 变量
```scss
// variables.scss — 全局设计Token

// 颜色系统
$color-primary: #ff6b35;
$color-primary-light: #ff8f65;
$color-primary-dark: #e55a28;
$color-success: #52c41a;
$color-warning: #faad14;
$color-error: #ff4d4f;
$color-info: #1890ff;

$color-text-primary: #333333;
$color-text-secondary: #666666;
$color-text-placeholder: #999999;
$color-text-disabled: #cccccc;

$color-bg-page: #f5f5f5;
$color-bg-card: #ffffff;
$color-bg-hover: #f0f0f0;

$color-border: #e8e8e8;
$color-border-light: #f0f0f0;

// 字体
$font-family-base: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC',
  'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;
$font-family-mono: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;

$font-size-xs: 10px;
$font-size-sm: 12px;
$font-size-base: 14px;
$font-size-md: 16px;
$font-size-lg: 18px;
$font-size-xl: 20px;
$font-size-2xl: 24px;
$font-size-3xl: 30px;

// 间距（基于4px网格）
$spacing-xs: 4px;
$spacing-sm: 8px;
$spacing-md: 12px;
$spacing-base: 16px;
$spacing-lg: 20px;
$spacing-xl: 24px;
$spacing-2xl: 32px;
$spacing-3xl: 48px;

// 圆角
$radius-sm: 4px;
$radius-base: 8px;
$radius-lg: 12px;
$radius-xl: 16px;
$radius-round: 999px;

// 阴影
$shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.06);
$shadow-base: 0 2px 8px rgba(0, 0, 0, 0.08);
$shadow-lg: 0 4px 16px rgba(0, 0, 0, 0.12);

// 断点
$breakpoint-xs: 320px;
$breakpoint-sm: 480px;
$breakpoint-md: 768px;
$breakpoint-lg: 1024px;
$breakpoint-xl: 1280px;

// z-index 层级
$z-index-dropdown: 100;
$z-index-sticky: 200;
$z-index-fixed: 300;
$z-index-modal-backdrop: 400;
$z-index-modal: 500;
$z-index-popover: 600;
$z-index-toast: 700;
```

### 3.2 Mixin
```scss
// mixins.scss

// 文本截断
@mixin text-ellipsis($lines: 1) {
  overflow: hidden;
  text-overflow: ellipsis;
  @if $lines == 1 {
    white-space: nowrap;
  } @else {
    display: -webkit-box;
    -webkit-line-clamp: $lines;
    -webkit-box-orient: vertical;
    white-space: normal;
  }
}

// Flex居中
@mixin flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}

@mixin flex-between {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

// 响应式
@mixin respond-to($breakpoint) {
  @if $breakpoint == 'sm' {
    @media (min-width: $breakpoint-sm) { @content; }
  } @else if $breakpoint == 'md' {
    @media (min-width: $breakpoint-md) { @content; }
  } @else if $breakpoint == 'lg' {
    @media (min-width: $breakpoint-lg) { @content; }
  } @else if $breakpoint == 'xl' {
    @media (min-width: $breakpoint-xl) { @content; }
  }
}

// 安全区域（移动端刘海屏/底部横条）
@mixin safe-area-bottom($extra: 0px) {
  padding-bottom: calc(#{$extra} + constant(safe-area-inset-bottom));
  padding-bottom: calc(#{$extra} + env(safe-area-inset-bottom));
}

// 1px边框（移动端高清屏）
@mixin hairline-border($color: $color-border, $position: bottom) {
  position: relative;
  &::after {
    content: '';
    position: absolute;
    #{$position}: 0;
    left: 0;
    right: 0;
    height: 1px;
    background-color: $color;
    transform: scaleY(0.5);
    transform-origin: 0 100%;
  }
}

// 清除浮动
@mixin clearfix {
  &::after {
    content: '';
    display: table;
    clear: both;
  }
}
```

### 3.3 SCSS 嵌套
```scss
// 嵌套不超过3层
.order-card {
  padding: $spacing-base;
  background: $color-bg-card;
  border-radius: $radius-base;

  &__header {
    @include flex-between;
    margin-bottom: $spacing-sm;
  }

  &__title {
    font-size: $font-size-md;
    font-weight: 500;
    color: $color-text-primary;
    @include text-ellipsis;
  }

  &__price {
    font-size: $font-size-lg;
    font-weight: 600;
    color: $color-primary;
  }

  &__status {
    font-size: $font-size-sm;
    padding: 2px 8px;
    border-radius: $radius-sm;

    &--pending { color: $color-warning; background: rgba($color-warning, 0.1); }
    &--completed { color: $color-success; background: rgba($color-success, 0.1); }
    &--cancelled { color: $color-text-disabled; background: $color-bg-hover; }
  }

  // 交互状态
  &:hover {
    box-shadow: $shadow-lg;
  }

  &--disabled {
    opacity: 0.5;
    pointer-events: none;
  }
}
```

---

## 4. 布局规范

### 4.1 Flexbox（一维布局首选）
```scss
// 常用Flex布局模式
.container {
  display: flex;
  flex-direction: row;           // 水平排列（默认）
  justify-content: space-between; // 主轴分布
  align-items: center;           // 交叉轴对齐
  flex-wrap: wrap;               // 允许换行
  gap: 12px;                     // 间距（推荐用gap代替margin）
}

.item {
  flex: 1;                       // 等分剩余空间
  flex: 0 0 auto;                // 不伸缩，按内容宽度
  flex: 0 0 200px;               // 固定宽度
}
```

### 4.2 Grid（二维布局首选）
```scss
// 商品网格列表
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  gap: 12px;
  padding: $spacing-base;
}

// 后台仪表盘布局
.dashboard {
  display: grid;
  grid-template-columns: 240px 1fr;
  grid-template-rows: 60px 1fr;
  grid-template-areas:
    'sidebar header'
    'sidebar main';
  height: 100vh;
}

.dashboard__sidebar { grid-area: sidebar; }
.dashboard__header { grid-area: header; }
.dashboard__main { grid-area: main; overflow: auto; }
```

### 4.3 布局规则
```
1. 使用 Flexbox 或 Grid 布局，不使用 float（除非兼容旧浏览器）
2. 间距优先使用 gap，其次 margin（margin 不用于子元素首/尾）
3. 使用 box-sizing: border-box（全局设置）
4. 页面布局使用百分比或 fr，组件内部使用 px
5. 避免固定高度，使用 min-height
6. 移动端使用 100dvh 代替 100vh（处理浏览器工具栏）
```

---

## 5. 响应式设计

### 5.1 移动优先（Mobile First）
```scss
// 基础样式为移动端
.product-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);  // 手机：2列
  gap: 8px;

  @include respond-to('md') {
    grid-template-columns: repeat(3, 1fr);  // 平板：3列
    gap: 12px;
  }

  @include respond-to('lg') {
    grid-template-columns: repeat(4, 1fr);  // 桌面：4列
    gap: 16px;
  }
}

// 文字大小响应式
.page-title {
  font-size: $font-size-lg;  // 移动端

  @include respond-to('md') {
    font-size: $font-size-xl;
  }

  @include respond-to('lg') {
    font-size: $font-size-2xl;
  }
}
```

### 5.2 响应式规则
```
1. 采用移动优先策略（min-width 向上断点）
2. 使用相对单位（rem/em/vw/vh），减少固定px
3. 图片使用 max-width: 100% 自适应
4. 触摸目标最小 44x44px（移动端点击区域）
5. 关键断点：480px / 768px / 1024px / 1280px
6. 测试覆盖：iPhone SE / iPhone 14 / iPad / Desktop
```

---

## 6. 动画与过渡

```scss
// 过渡（推荐用于交互反馈）
.button {
  transition: background-color 0.2s ease, transform 0.1s ease;

  &:hover {
    background-color: $color-primary-dark;
  }

  &:active {
    transform: scale(0.98);
  }
}

// 动画
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes slideUp {
  from { transform: translateY(100%); }
  to { transform: translateY(0); }
}

.modal {
  animation: fadeIn 0.3s ease;
}

.action-sheet {
  animation: slideUp 0.3s ease;
}

// 骨架屏闪烁效果
@keyframes shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

.skeleton {
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
}
```

### 6.1 动画规则
```
1. 只对 transform 和 opacity 做动画（GPU加速，性能好）
2. 避免动画 width/height/margin/padding/top/left（触发重排）
3. 使用 will-change 提前告知浏览器（少量使用，用完移除）
4. 动画时长：微交互 0.1-0.2s，过渡 0.2-0.3s，复杂动画 0.3-0.5s
5. 尊重用户偏好：@media (prefers-reduced-motion: reduce) 下禁用动画
6. 加载动画不超过 1s 循环
```

---

## 7. 移动端专属

```scss
// 安全区域适配
.bottom-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  @include safe-area-bottom(50px);
}

// 禁止页面缩放（已在meta viewport中设置）
// 禁止长按弹出菜单
.no-select {
  -webkit-touch-callout: none;
  user-select: none;
}

// 点击高亮效果
.tap-highlight {
  -webkit-tap-highlight-color: rgba(0, 0, 0, 0.1);
}

// 滚动容器
.scroll-container {
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;  // iOS丝滑滚动
  overscroll-behavior: contain;       // 阻止滚动穿透
}

// 输入框聚焦时页面不上推（iOS）
.input-fix {
  position: fixed;  // 或其他方案处理iOS键盘弹起
}
```

---

## 8. 性能优化

```
1. 避免使用 @import（会阻塞渲染），使用构建工具合并
2. 避免过于复杂的选择器（.a .b .c .d .e { }）
3. 避免使用通配符选择器 * { }
4. 合理使用 CSS 变量（自定义属性）减少重复值
5. 使用 CSS containment（contain: layout style paint）隔离组件
6. 图片使用 CSS background 时配合 image-set() 提供多分辨率
7. 使用 content-visibility: auto 延迟渲染屏幕外内容
8. 减少重绘重排：批量修改样式，使用 class 切换代替逐条修改
```

---

## 9. CSS 变量（自定义属性）

```scss
// 定义主题变量
:root {
  --color-primary: #ff6b35;
  --color-bg: #ffffff;
  --color-text: #333333;
  --radius: 8px;
  --spacing: 16px;
}

// 深色主题
[data-theme='dark'] {
  --color-primary: #ff8f65;
  --color-bg: #1a1a1a;
  --color-text: #e0e0e0;
}

// 使用变量
.card {
  background: var(--color-bg);
  color: var(--color-text);
  border-radius: var(--radius);
  padding: var(--spacing);
}

// 组件级变量
.button {
  --btn-height: 40px;
  --btn-padding: 0 16px;
  --btn-radius: 4px;

  height: var(--btn-height);
  padding: var(--btn-padding);
  border-radius: var(--btn-radius);

  &--large {
    --btn-height: 48px;
    --btn-padding: 0 24px;
  }

  &--round {
    --btn-radius: 999px;
  }
}
```

---

## 10. 通用工具类

```scss
// 常用工具类（按需生成，不全量引入）

// 文本
.text-center { text-align: center; }
.text-left { text-align: left; }
.text-right { text-align: right; }
.text-ellipsis { @include text-ellipsis; }
.text-ellipsis-2 { @include text-ellipsis(2); }

// 间距（基于4px网格）
.mt-4 { margin-top: 4px; }
.mt-8 { margin-top: 8px; }
.mt-12 { margin-top: 12px; }
.mt-16 { margin-top: 16px; }
.mb-8 { margin-bottom: 8px; }
.p-16 { padding: 16px; }

// Flex
.flex { display: flex; }
.flex-center { @include flex-center; }
.flex-between { @include flex-between; }
.flex-1 { flex: 1; }

// 可见性
.hidden { display: none; }
.invisible { visibility: hidden; }
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```
