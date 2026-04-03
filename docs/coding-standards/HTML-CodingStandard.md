# HTML 编码规范

> 适用范围：所有前端页面模板、Vue/React 组件模板、H5页面、邮件模板

---

## 1. 基本规则

### 1.1 文档声明与基础结构
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="页面描述">
  <title>页面标题 - 社区商户APP</title>
  <!-- CSS 放在 head 中 -->
  <link rel="stylesheet" href="/css/main.css">
</head>
<body>
  <!-- 页面内容 -->

  <!-- JS 放在 body 底部或使用 defer -->
  <script src="/js/main.js" defer></script>
</body>
</html>
```

### 1.2 格式规则
```
1. 缩进：2个空格（与前端项目统一）
2. 属性值使用双引号，不使用单引号
3. 标签和属性名使用小写
4. 自闭合标签不加斜杠（HTML5规范）：<img> <br> <input> <hr>
5. 布尔属性不写值：<input disabled> 而非 <input disabled="disabled">
6. 属性顺序（推荐）：
   - id
   - class
   - name
   - data-*
   - src, href, for, type, value
   - title, alt
   - role, aria-*
7. 每行不超过 120 字符，属性过多时换行
```

---

## 2. 语义化标签

### 2.1 页面结构标签
```html
<!-- 使用语义化标签代替 div 套 div -->
<header>                   <!-- 页头/导航区域 -->
  <nav>                    <!-- 导航链接 -->
    <ul>
      <li><a href="/">首页</a></li>
      <li><a href="/orders">订单</a></li>
    </ul>
  </nav>
</header>

<main>                     <!-- 页面主要内容（每页只有一个） -->
  <section>                <!-- 独立的内容区块 -->
    <h2>推荐商品</h2>
    <article>              <!-- 独立的内容单元（文章/商品卡片等） -->
      <h3>商品名称</h3>
      <p>商品描述</p>
    </article>
  </section>

  <aside>                  <!-- 侧边栏/附属信息 -->
    <h3>热门分类</h3>
  </aside>
</main>

<footer>                   <!-- 页脚 -->
  <p>&copy; 2026 社区商户APP</p>
</footer>
```

### 2.2 内容标签选择
```html
<!-- 标题层级：h1 → h6，不跳级 -->
<h1>页面主标题</h1>         <!-- 每页只有一个 h1 -->
<h2>章节标题</h2>
<h3>子章节标题</h3>

<!-- 文本内容 -->
<p>段落文本</p>
<strong>重要文本（语义强调）</strong>
<em>强调文本</em>
<time datetime="2026-03-31">2026年3月31日</time>
<address>联系地址信息</address>
<mark>高亮/标记文本</mark>

<!-- 列表 -->
<ul>无序列表（项目符号）</ul>
<ol>有序列表（编号）</ol>
<dl>定义列表（术语+解释）</dl>

<!-- 表格（用于展示数据，不用于布局） -->
<table>
  <caption>订单列表</caption>
  <thead>
    <tr><th scope="col">订单号</th><th scope="col">金额</th></tr>
  </thead>
  <tbody>
    <tr><td>20260331001</td><td>¥99.00</td></tr>
  </tbody>
</table>

<!-- 媒体 -->
<figure>
  <img src="product.jpg" alt="商品名称 - 红色M码" width="300" height="400">
  <figcaption>商品展示图</figcaption>
</figure>
```

### 2.3 语义化规则
```
1. 根据内容含义选择标签，不是根据外观
   - 标题用 h1-h6，不用 <div class="title">
   - 段落用 p，不用 <div class="text">
   - 导航用 nav，不用 <div class="nav">

2. 禁止滥用 div 和 span
   - div 仅用于没有语义含义的分组/布局容器
   - span 仅用于行内没有语义含义的文本包裹

3. 不使用表格进行页面布局

4. 不使用已废弃的标签：<center> <font> <b>（用 <strong>） <i>（用 <em>）
```

---

## 3. 表单规范

```html
<form action="/api/v1/orders" method="POST" novalidate>
  <!-- 使用 fieldset + legend 分组 -->
  <fieldset>
    <legend>收货信息</legend>

    <!-- label 与 input 关联（for + id） -->
    <div class="form-group">
      <label for="name">收货人姓名</label>
      <input
        type="text"
        id="name"
        name="name"
        placeholder="请输入姓名"
        required
        maxlength="20"
        autocomplete="name"
      >
    </div>

    <div class="form-group">
      <label for="phone">手机号</label>
      <input
        type="tel"
        id="phone"
        name="phone"
        placeholder="请输入手机号"
        required
        pattern="^1[3-9]\d{9}$"
        inputmode="numeric"
        autocomplete="tel"
      >
    </div>

    <div class="form-group">
      <label for="address">详细地址</label>
      <textarea
        id="address"
        name="address"
        rows="3"
        placeholder="请输入详细地址"
        required
        maxlength="200"
      ></textarea>
    </div>
  </fieldset>

  <!-- 正确使用 input type -->
  <input type="email">     <!-- 邮箱 -->
  <input type="number">    <!-- 数字 -->
  <input type="date">      <!-- 日期 -->
  <input type="search">    <!-- 搜索 -->
  <input type="password">  <!-- 密码 -->

  <button type="submit">提交订单</button>
  <button type="button">取消</button>  <!-- 非提交按钮明确 type="button" -->
</form>
```

### 3.1 表单规则
```
1. 每个 input 必须有关联的 label（for + id 或 label 包裹 input）
2. 使用正确的 input type（tel/email/number/date/search等）
3. 添加 placeholder 提示文本
4. 添加客户端校验属性（required, pattern, maxlength, min, max等）
5. 使用 autocomplete 属性提升自动填充体验
6. 移动端使用 inputmode 属性优化键盘类型
7. 提交按钮使用 button type="submit"，非提交按钮用 type="button"
```

---

## 4. 图片与多媒体

```html
<!-- 图片：必须有 alt 属性 -->
<img
  src="product-thumb.jpg"
  alt="红色连衣裙 - 正面展示"
  width="300"
  height="400"
  loading="lazy"
>

<!-- 响应式图片 -->
<picture>
  <source srcset="product-large.webp" type="image/webp" media="(min-width: 768px)">
  <source srcset="product-small.webp" type="image/webp">
  <img src="product-fallback.jpg" alt="商品图片">
</picture>

<!-- 图标：使用 SVG sprite 或 icon font -->
<svg class="icon" aria-hidden="true">
  <use href="#icon-cart"></use>
</svg>

<!-- 装饰性图片：空 alt -->
<img src="divider.png" alt="" role="presentation">

<!-- 视频 -->
<video
  controls
  preload="metadata"
  poster="video-cover.jpg"
  playsinline
>
  <source src="product.mp4" type="video/mp4">
  <p>您的浏览器不支持视频播放</p>
</video>
```

### 4.1 图片规则
```
1. 必须有 alt 属性（描述图片内容，装饰性图片用空 alt=""）
2. 指定 width 和 height 避免布局偏移（CLS）
3. 非首屏图片使用 loading="lazy" 懒加载
4. 优先使用 WebP 格式，配合 <picture> 提供回退
5. 图标使用 SVG（矢量清晰、体积小），不使用位图图标
6. 禁止使用图片代替文本（SEO和可访问性问题）
```

---

## 5. 可访问性（A11y）

```html
<!-- WAI-ARIA 属性 -->
<button aria-label="关闭弹窗" aria-describedby="modal-desc">
  <svg aria-hidden="true">×</svg>
</button>

<!-- 角色标注 -->
<div role="alert">操作成功！</div>
<div role="dialog" aria-modal="true" aria-labelledby="dialog-title">
  <h2 id="dialog-title">确认删除</h2>
  <p id="modal-desc">删除后不可恢复</p>
</div>

<!-- 导航 landmark -->
<nav aria-label="主导航">...</nav>
<nav aria-label="面包屑">...</nav>

<!-- 表单可访问性 -->
<input type="text" aria-required="true" aria-invalid="true" aria-describedby="name-error">
<span id="name-error" role="alert">姓名不能为空</span>

<!-- 跳过导航链接 -->
<a href="#main-content" class="skip-link">跳转到主要内容</a>

<!-- 键盘可操作 -->
<div role="button" tabindex="0" @keydown.enter="handleClick" @click="handleClick">
  可点击的非 button 元素
</div>
```

### 5.1 可访问性规则
```
1. 图片必须有 alt 文本
2. 表单控件必须有 label
3. 交互元素可键盘操作（Tab 聚焦、Enter/Space 触发）
4. 颜色对比度符合 WCAG 2.1 AA 标准（普通文本 4.5:1，大文本 3:1）
5. 不仅依赖颜色传达信息（如错误状态同时使用红色+图标+文字）
6. 动态内容更新使用 aria-live 通知屏幕阅读器
7. 弹窗/模态框正确管理焦点（打开时焦点移入，关闭时恢复）
8. 自定义组件添加适当的 role 和 aria-* 属性
```

---

## 6. SEO 优化

```html
<head>
  <!-- 基本 SEO -->
  <title>商品名称 - 分类 - 品牌名</title>
  <meta name="description" content="150字以内的页面描述">
  <meta name="keywords" content="关键词1,关键词2">
  <link rel="canonical" href="https://example.com/products/123">

  <!-- Open Graph（社交分享） -->
  <meta property="og:title" content="商品名称">
  <meta property="og:description" content="商品描述">
  <meta property="og:image" content="https://example.com/images/product.jpg">
  <meta property="og:url" content="https://example.com/products/123">
  <meta property="og:type" content="product">

  <!-- 移动端 -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#ff6b35">
  <link rel="icon" type="image/svg+xml" href="/favicon.svg">
  <link rel="apple-touch-icon" href="/apple-touch-icon.png">
</head>
```

### 6.1 SEO 规则
```
1. 每页有唯一的 title 和 meta description
2. 正确使用标题层级（h1 > h2 > h3），h1 每页一个
3. 链接使用描述性文字，避免"点击这里"
4. 图片有描述性 alt 文本
5. 使用语义化标签帮助搜索引擎理解页面结构
6. SPA 应用使用 SSR/SSG 或预渲染优化 SEO
```

---

## 7. 安全规范

```
1. 禁止内联事件处理（onclick="..."），使用 addEventListener 或框架事件绑定
2. 外部链接添加 rel="noopener noreferrer"
   <a href="https://external.com" target="_blank" rel="noopener noreferrer">外部链接</a>
3. 用户输入内容展示前进行 HTML 转义，防止 XSS
4. 表单使用 CSRF Token
5. 敏感表单禁止 autocomplete：<input type="password" autocomplete="new-password">
6. iframe 使用 sandbox 属性限制权限
7. 使用 Content-Security-Policy 响应头限制资源加载来源
```

---

## 8. 性能规范

```
1. CSS 放在 <head> 中，JS 放在 </body> 前或使用 defer/async
2. 关键资源使用 preload：<link rel="preload" href="font.woff2" as="font" crossorigin>
3. 第三方资源使用 dns-prefetch：<link rel="dns-prefetch" href="//cdn.example.com">
4. 避免深层嵌套（DOM节点层级不超过 15 层）
5. 减少 DOM 节点总数（页面不超过 1500 个节点）
6. 使用语义化标签减少无意义的 div 包裹
7. 图片指定尺寸避免布局偏移
8. 关键 CSS 内联到 <head> 中加速首屏渲染
```
