# CLAUDE.md — 社区商户自定义APP平台

> 本文件为 Claude Code 的项目指引。请在每次对话开始时自动加载此文件。

---

## 项目简介

本项目是一个多租户 SaaS 平台，为小商户提供一站式自定义APP解决方案。商户通过后台配置即可生成专属APP，支持餐饮、服饰、综合零售等多业态。

**三大系统端：**

| 端 | 技术栈 | 说明 |
|---|---|---|
| 商户管理平台（Web后台） | Vue 3 + TypeScript + Element Plus | 管理后台，PC端 |
| 商户自定义APP（商户端） | uni-app (Vue 3) / React Native | 商户日常经营移动端 |
| 用户端APP（消费者端） | uni-app (Vue 3) / React Native | C端用户点餐/购物 |
| 后端服务 | Java 17 + Spring Boot 3 + MyBatis-Plus | RESTful API 微服务 |
| 数据库 | MySQL 8 + Redis 7 | 主库 + 缓存 |

**核心文档：**
- [需求规格说明书](RequirementsDocument.md) — 769个需求点，FR编号体系
- [原始业务需求](BusinessCommunity.md) — 项目初始需求

---

## 项目目录结构（规划）

```
communityApp2/
├── CLAUDE.md                          # 本文件 — Claude Code 项目指引
├── BusinessCommunity.md               # 原始业务需求
├── RequirementsDocument.md            # 详细需求规格说明书
├── docs/                              # 项目文档
│   ├── coding-standards/              # 编码规范（7份）
│   ├── api/                           # API文档（Swagger/OpenAPI）
│   └── design/                        # 设计文档/架构图
│
├── backend/                           # 后端 Java 服务
│   ├── pom.xml                        # Maven 根 POM
│   ├── community-common/              # 公共模块（工具类/常量/异常/基类）
│   ├── community-api/                 # API接口定义（DTO/VO/Feign）
│   ├── community-auth/                # 认证授权服务
│   ├── community-gateway/             # API网关
│   ├── community-merchant/            # 商户服务
│   ├── community-order/               # 订单服务
│   ├── community-product/             # 商品服务
│   ├── community-payment/             # 支付服务
│   ├── community-user/                # 用户服务
│   ├── community-marketing/           # 营销服务
│   ├── community-content/             # 内容/CMS服务
│   └── community-admin/               # 平台管理服务
│
├── frontend/                          # 前端项目
│   ├── admin/                         # 商户管理后台（Vue 3 + Element Plus）
│   ├── merchant-app/                  # 商户端APP（uni-app）
│   └── user-app/                      # 用户端APP（uni-app）
│
├── deploy/                            # 部署配置
│   ├── docker/                        # Dockerfile / docker-compose
│   ├── k8s/                           # Kubernetes 配置
│   └── nginx/                         # Nginx 配置
│
└── scripts/                           # 脚本
    ├── init-db.sql                    # 数据库初始化
    ├── seed-data.sql                  # 测试数据
    └── deploy.sh                      # 部署脚本
```

---

## 常用 Bash 命令

### 后端（Java / Spring Boot）

```bash
# 编译打包（跳过测试）
cd backend && mvn clean package -DskipTests

# 编译打包（含测试）
cd backend && mvn clean package

# 运行单个服务（开发模式）
cd backend/community-order && mvn spring-boot:run -Dspring-boot.run.profiles=dev

# 运行全部测试
cd backend && mvn test

# 运行指定模块测试
cd backend && mvn test -pl community-order

# 运行指定测试类
cd backend && mvn test -pl community-order -Dtest=OrderServiceImplTest

# 检查依赖漏洞
cd backend && mvn dependency-check:check

# 代码格式化检查
cd backend && mvn spotless:check

# 代码格式化修复
cd backend && mvn spotless:apply

# 生成API文档
cd backend && mvn javadoc:javadoc
```

### 前端（Vue 3 / uni-app）

```bash
# 安装依赖
cd frontend/admin && pnpm install

# 开发模式启动
cd frontend/admin && pnpm dev

# 生产构建
cd frontend/admin && pnpm build

# 代码检查
cd frontend/admin && pnpm lint

# 代码检查并修复
cd frontend/admin && pnpm lint:fix

# 类型检查
cd frontend/admin && pnpm type-check

# 运行测试
cd frontend/admin && pnpm test

# 运行测试（监听模式）
cd frontend/admin && pnpm test:watch

# 测试覆盖率
cd frontend/admin && pnpm test:coverage

# uni-app 编译到微信小程序
cd frontend/user-app && pnpm dev:mp-weixin

# uni-app 编译到H5
cd frontend/user-app && pnpm dev:h5

# uni-app 编译到APP
cd frontend/user-app && pnpm build:app
```

### 数据库

```bash
# 连接MySQL
mysql -u root -p community_db

# 执行初始化脚本
mysql -u root -p community_db < scripts/init-db.sql

# 导出数据库结构
mysqldump -u root -p --no-data community_db > scripts/schema-backup.sql

# Redis CLI
redis-cli -h localhost -p 6379
```

### Docker

```bash
# 启动全部服务（开发环境）
docker compose -f deploy/docker/docker-compose.dev.yml up -d

# 停止全部服务
docker compose -f deploy/docker/docker-compose.dev.yml down

# 查看日志
docker compose -f deploy/docker/docker-compose.dev.yml logs -f community-order

# 重建指定服务
docker compose -f deploy/docker/docker-compose.dev.yml up -d --build community-order
```

### Git

```bash
# 查看分支状态
git status

# 创建功能分支
git checkout -b feature/FR-3001-product-crud

# 提交代码（遵循commit规范）
git commit -m "feat(product): 商品CRUD接口实现 (FR-3001~FR-3010)"

# 变基到develop（合并前）
git fetch origin && git rebase origin/develop

# 推送分支
git push origin feature/FR-3001-product-crud
```

---

## 编码规范引用

本项目的编码规范文档位于 `docs/coding-standards/`，请严格遵守：

| 技术 | 规范文件 | 要点速览 |
|------|----------|---------|
| **Java** | [Java-CodingStandard.md](docs/coding-standards/Java-CodingStandard.md) | Spring Boot分层架构、Controller/Service/Mapper规范、统一响应Result\<T\>、全局异常处理、RESTful API `/api/v1/` |
| **Vue 3** | [Vue3-CodingStandard.md](docs/coding-standards/Vue3-CodingStandard.md) | Composition API + `<script setup lang="ts">`、Pinia状态管理、组合式函数use前缀 |
| **React** | [React-CodingStandard.md](docs/coding-standards/React-CodingStandard.md) | 函数组件 + Hooks、Zustand状态管理、CSS Modules |
| **HTML** | [HTML-CodingStandard.md](docs/coding-standards/HTML-CodingStandard.md) | 语义化标签、可访问性A11y、SEO |
| **JavaScript** | [JavaScript-CodingStandard.md](docs/coding-standards/JavaScript-CodingStandard.md) | ES6+、const优先、async/await、ES Modules |
| **CSS** | [CSS-CodingStandard.md](docs/coding-standards/CSS-CodingStandard.md) | BEM命名、SCSS变量/Mixin、移动优先响应式、Flexbox/Grid |
| **TypeScript** | [TypeScript-CodingStandard.md](docs/coding-standards/TypeScript-CodingStandard.md) | strict:true、interface定义数据结构、禁止any、类型导入import type |

### 核心编码约定速查

```
Java:
  - 包结构: com.community.app.{模块}.{层级}
  - Controller 不含业务逻辑，只做参数接收和转发
  - Entity 不直接暴露给前端，必须通过 DTO/VO 转换
  - 金额使用 BigDecimal，时间使用 LocalDateTime
  - 事务注解: @Transactional(rollbackFor = Exception.class)
  - API路径: /api/v1/{资源名}（RESTful）

前端:
  - Vue 3: <script setup lang="ts">，Pinia，组合式函数use前缀
  - 组件文件 PascalCase.vue，多单词命名
  - API封装在 api/modules/ 下，按业务模块拆分
  - 全局样式变量在 assets/styles/variables.scss
  - CSS使用BEM命名 .block__element--modifier
```

---

## 代码库规范

### 分支策略（Git Flow 简化版）

```
main              ← 生产环境代码，只接受 release 和 hotfix 合并
  │
  ├── develop     ← 开发主线，所有功能分支合并到此
  │     │
  │     ├── feature/FR-xxxx-描述    ← 功能分支（从develop拉出）
  │     ├── feature/FR-3001-product-crud
  │     └── feature/FR-4001-order-management
  │
  ├── release/v1.0.0   ← 发布分支（从develop拉出，测试通过后合并到main和develop）
  │
  └── hotfix/fix-描述   ← 紧急修复（从main拉出，修复后合并到main和develop）
```

### 分支命名规范

```
功能分支:   feature/FR-{需求编号}-{简短描述}     如 feature/FR-3001-product-crud
修复分支:   fix/{issue编号或描述}                 如 fix/order-price-calc-error
热修复:     hotfix/{描述}                         如 hotfix/payment-callback-timeout
发布分支:   release/v{主版本}.{次版本}.{补丁}     如 release/v1.0.0
重构分支:   refactor/{描述}                       如 refactor/order-service-optimization
```

### Commit Message 规范（Conventional Commits）

```
格式: <type>(<scope>): <subject> (FR-xxxx)

type:
  feat      新功能
  fix       Bug修复
  docs      文档变更
  style     代码格式（不影响逻辑的变更）
  refactor  重构（非新功能、非Bug修复）
  perf      性能优化
  test      测试相关
  build     构建/依赖变更
  ci        CI/CD配置变更
  chore     杂项（不修改src的变更）

scope: 模块名（product/order/user/payment/admin/merchant-app/user-app）

示例:
  feat(product): 商品CRUD接口实现 (FR-3001~FR-3010)
  fix(order): 修复订单金额计算精度问题
  docs(api): 更新订单接口Swagger文档
  refactor(payment): 支付回调处理逻辑优化
  test(order): 补充订单创建单元测试
```

### 合并策略

```
feature → develop:  使用 Squash Merge（压缩为单次提交，保持develop历史干净）
develop → release:  使用 Merge Commit（保留历史）
release → main:     使用 Merge Commit + Tag
hotfix → main:      使用 Merge Commit + Tag
hotfix → develop:   使用 Cherry-pick 或 Merge

操作流程:
1. 功能分支开发完成后，先 rebase develop 解决冲突
2. 发起 Pull Request，至少1人 Code Review
3. CI 流水线通过后（构建+测试+Lint），方可合并
4. 合并后删除功能分支
```

### Pull Request 规范

```markdown
标题: [模块] 简短描述 (FR-xxxx)

## 变更说明
- 实现了什么功能 / 修复了什么问题

## 需求追溯
- 关联需求: FR-3001, FR-3002

## 影响范围
- 涉及模块: community-product
- 数据库变更: 是/否（附SQL）
- 配置变更: 是/否

## 测试
- [ ] 单元测试通过
- [ ] 接口测试通过
- [ ] 本地联调通过

## 截图（UI变更时必须提供）
```

---

## 测试说明

### 后端测试

```
测试框架: JUnit 5 + Mockito + Spring Boot Test
测试数据库: H2 内存数据库（单元测试）/ Testcontainers（集成测试）

目录结构:
src/test/java/
  └── com/community/app/order/
      ├── controller/
      │   └── OrderControllerTest.java      ← 接口测试（MockMvc）
      ├── service/
      │   └── OrderServiceImplTest.java      ← 业务逻辑测试
      └── mapper/
          └── OrderMapperTest.java           ← 数据访问测试

测试规则:
1. 测试类名: 被测类名 + Test
2. 测试方法: 被测方法名_测试场景（如 createOrder_success, createOrder_stockNotEnough）
3. 使用 @DisplayName 添加中文描述
4. 遵循 Given-When-Then 模式
5. Service 层测试用 @MockBean 模拟外部依赖
6. Controller 层测试用 MockMvc 测HTTP请求/响应
7. Mapper 层测试用 @MybatisPlusTest + H2
8. 覆盖率目标: 核心业务代码 ≥ 80%

命令:
  mvn test                                    # 全部测试
  mvn test -pl community-order                # 指定模块
  mvn test -Dtest=OrderServiceImplTest        # 指定类
  mvn jacoco:report                           # 生成覆盖率报告
```

### 前端测试

```
测试框架: Vitest + @testing-library/vue (或 @testing-library/react)
E2E测试: Playwright

目录结构:
src/
  ├── components/
  │   └── OrderCard/
  │       ├── index.vue
  │       └── OrderCard.test.ts              ← 组件测试（与组件同级）
  ├── composables/
  │   └── useCart.test.ts                    ← Hook测试
  └── utils/
      └── format.test.ts                     ← 工具函数测试

e2e/
  ├── order.spec.ts                          ← E2E测试
  └── fixtures/

测试规则:
1. 测试文件与源文件同级，命名: xxx.test.ts
2. 使用 describe + it 组织测试
3. 组件测试关注用户行为，不测实现细节
4. Mock API请求（msw 或 vi.mock）
5. 覆盖率目标: 工具函数 ≥ 90%，组件 ≥ 70%

命令:
  pnpm test                                   # 运行测试
  pnpm test:watch                             # 监听模式
  pnpm test:coverage                          # 覆盖率
  pnpm test:e2e                               # E2E测试
```

---

## 开发环境设置

### 必备工具

| 工具 | 版本要求 | 用途 |
|------|---------|------|
| JDK | 17+ | Java后端运行环境 |
| Maven | 3.9+ | Java项目构建 |
| Node.js | 18+ (LTS) | 前端运行环境 |
| pnpm | 8+ | 前端包管理器（禁止npm/yarn） |
| MySQL | 8.0+ | 主数据库 |
| Redis | 7.0+ | 缓存/会话/消息队列 |
| Docker | 24+ | 容器化部署/本地中间件 |
| Git | 2.40+ | 版本控制 |

### IDE 配置

**后端（IntelliJ IDEA）：**
```
必装插件:
  - Lombok
  - MyBatisX
  - Maven Helper
  - Spring Boot Assistant
  - GitToolBox

配置:
  - 文件编码: UTF-8
  - 换行符: LF（Unix）
  - 代码风格: 导入项目根目录下的 .editorconfig
  - Save Actions: 保存时自动格式化 + 优化import
```

**前端（VS Code）：**
```
必装扩展:
  - Vue - Official (Vue Language Features)
  - TypeScript Vue Plugin (Volar)
  - ESLint
  - Prettier
  - Tailwind CSS IntelliSense（如果使用）
  - EditorConfig for VS Code
  - GitLens

settings.json 关键配置:
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "typescript.preferences.importModuleSpecifier": "non-relative",
  "vue.complete.casing.tags": "pascal"
}
```

### 首次启动步骤

```bash
# 1. 克隆项目
git clone <repo-url> communityApp2
cd communityApp2

# 2. 启动中间件（MySQL + Redis）
docker compose -f deploy/docker/docker-compose.dev.yml up -d mysql redis

# 3. 初始化数据库
mysql -u root -p < scripts/init-db.sql
mysql -u root -p < scripts/seed-data.sql

# 4. 启动后端（在IDE中运行，或命令行）
cd backend
mvn clean install -DskipTests
cd community-gateway && mvn spring-boot:run -Dspring-boot.run.profiles=dev &
cd ../community-user && mvn spring-boot:run -Dspring-boot.run.profiles=dev &
cd ../community-product && mvn spring-boot:run -Dspring-boot.run.profiles=dev &
cd ../community-order && mvn spring-boot:run -Dspring-boot.run.profiles=dev &

# 5. 启动前端
cd frontend/admin
pnpm install
pnpm dev
# 默认地址: http://localhost:5173

# 6. 启动用户端APP（H5模式本地调试）
cd frontend/user-app
pnpm install
pnpm dev:h5
# 默认地址: http://localhost:5174
```

### 环境变量

```bash
# 后端环境变量（或在 application-dev.yml 中配置）
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_DATABASE=community_db
MYSQL_USERNAME=root
MYSQL_PASSWORD=<password>
REDIS_HOST=localhost
REDIS_PORT=6379
JWT_SECRET=<secret-key>
WECHAT_APP_ID=<app-id>
WECHAT_APP_SECRET=<app-secret>
ALIPAY_APP_ID=<app-id>
ALIPAY_PRIVATE_KEY=<private-key>
OSS_ACCESS_KEY=<access-key>
OSS_SECRET_KEY=<secret-key>
OSS_BUCKET=community-uploads

# 前端环境变量（.env.development）
VITE_API_BASE_URL=http://localhost:8080
VITE_APP_TITLE=社区商户管理平台
VITE_UPLOAD_URL=http://localhost:8080/api/v1/upload
VITE_MAP_KEY=<高德/腾讯地图Key>
```

---

## 核心文件与实用函数

### 后端核心文件

```
backend/community-common/
├── src/main/java/com/community/app/common/
│   ├── result/
│   │   ├── Result.java                 ← 统一响应包装类 Result<T>
│   │   └── PageResult.java             ← 分页响应包装类
│   ├── exception/
│   │   ├── BusinessException.java      ← 业务异常（自定义code+message）
│   │   ├── ErrorCode.java              ← 错误码枚举（按模块分段）
│   │   └── GlobalExceptionHandler.java ← 全局异常处理器
│   ├── base/
│   │   ├── BaseEntity.java             ← 实体基类（id/createTime/updateTime/deleted）
│   │   ├── BaseDTO.java                ← DTO基类
│   │   └── PageQuery.java              ← 分页查询基类（page/pageSize/sortField/sortOrder）
│   ├── config/
│   │   ├── MyBatisPlusConfig.java      ← MyBatis-Plus配置（分页插件/自动填充）
│   │   ├── RedisConfig.java            ← Redis配置（序列化/缓存管理器）
│   │   ├── WebMvcConfig.java           ← MVC配置（CORS/拦截器注册）
│   │   └── SecurityConfig.java         ← Spring Security / JWT配置
│   ├── util/
│   │   ├── JwtUtil.java                ← JWT Token工具
│   │   ├── RedisUtil.java              ← Redis操作工具
│   │   ├── DateUtil.java               ← 日期工具
│   │   ├── SnowflakeIdUtil.java        ← 雪花ID生成器
│   │   ├── SensitiveUtil.java          ← 数据脱敏工具（手机号/身份证）
│   │   └── PriceUtil.java              ← 金额计算工具（BigDecimal安全运算）
│   ├── annotation/
│   │   ├── RequireAuth.java            ← 需要登录注解
│   │   ├── RequireRole.java            ← 需要角色注解
│   │   └── RateLimiter.java            ← 限流注解
│   └── enums/
│       ├── OrderStatusEnum.java        ← 订单状态枚举
│       ├── PayStatusEnum.java          ← 支付状态枚举
│       └── BusinessTypeEnum.java       ← 业态类型枚举（餐饮/服饰/零售）
```

### 前端核心文件

```
frontend/admin/src/
├── api/
│   ├── request.ts                      ← Axios封装（拦截器/Token注入/错误处理）
│   └── modules/
│       ├── order.ts                    ← 订单API（类型安全的请求函数）
│       ├── product.ts                  ← 商品API
│       └── user.ts                     ← 用户API
├── composables/
│   ├── useAuth.ts                      ← 登录/登出/Token管理
│   ├── usePagination.ts                ← 通用分页Hook
│   ├── usePermission.ts                ← 权限控制Hook
│   ├── useUpload.ts                    ← 文件上传Hook（进度/预览/压缩）
│   └── useWebSocket.ts                 ← WebSocket连接（新订单推送）
├── stores/modules/
│   ├── user.ts                         ← 用户状态（登录信息/Token/权限）
│   ├── cart.ts                         ← 购物车状态
│   ├── app.ts                          ← 应用全局状态（主题/语言/设备信息）
│   └── merchant.ts                     ← 商户配置状态（功能开关/店铺信息）
├── utils/
│   ├── format.ts                       ← 格式化工具（价格/日期/手机号脱敏）
│   ├── validate.ts                     ← 校验工具（手机号/邮箱/身份证正则）
│   ├── storage.ts                      ← localStorage/sessionStorage封装
│   ├── auth.ts                         ← Token存取/刷新
│   └── permission.ts                   ← 路由权限/按钮权限判断
└── constants/
    ├── orderStatus.ts                  ← 订单状态常量/映射
    ├── api.ts                          ← API路径常量
    └── regex.ts                        ← 通用正则表达式
```

---

## 意外行为与注意事项

### 金额计算精度
```
JavaScript浮点精度问题: 0.1 + 0.2 !== 0.3
后端: 所有金额字段使用 BigDecimal，禁止 float/double
前端: 金额计算使用整数分（乘100取整）或使用 decimal.js 库
数据库: 金额字段使用 DECIMAL(10,2)
API传输: 金额以"分"为单位传输（integer），前端展示时除100
```

### 多租户数据隔离
```
所有数据表必须包含 merchant_id（商户ID）字段
所有查询必须带 merchant_id 条件（通过MyBatis拦截器自动注入）
绝对禁止跨商户数据访问
Redis Key 前缀必须包含商户ID: merchant:{merchantId}:order:{orderId}
文件上传路径隔离: /uploads/{merchantId}/images/
```

### 并发与库存
```
库存扣减必须使用乐观锁或分布式锁（Redis + Lua），禁止先查后扣
订单创建是核心高并发场景，需防止超卖
支付回调必须幂等（基于交易流水号去重）
```

### 前端状态与缓存
```
Token 刷新: 当API返回401时，拦截器自动尝试刷新Token，失败则跳转登录页
购物车数据: 使用Pinia持久化存储，清除缓存会丢失购物车（需与后端同步机制配合）
uni-app 注意: 部分 Web API 在小程序环境不可用（如 localStorage → uni.setStorageSync）
页面返回刷新: 从订单详情返回列表时需刷新数据（使用 onShow 或路由守卫）
```

### 支付相关
```
支付回调URL不能使用内网地址（需公网可达）
微信/支付宝回调要验证签名，防止伪造
支付超时自动取消订单（默认30分钟，使用延迟队列/定时任务）
退款操作必须记录操作人和原因，不可逆
```

### 文件上传
```
图片上传限制: 单文件 ≤ 10MB，格式白名单 jpg/jpeg/png/gif/webp
视频上传限制: 单文件 ≤ 50MB，格式白名单 mp4/mov
上传前前端压缩图片（质量80%，最大宽度1920px）
文件名使用UUID重命名，禁止保留原始文件名（安全+防重复）
使用OSS/COS对象存储，不存本地磁盘
```

### 数据库迁移
```
数据库变更必须通过SQL脚本，禁止直连生产库手动修改
迁移脚本命名: V{版本号}__{描述}.sql（如 V1.0.1__add_coupon_table.sql）
使用 Flyway 或 Liquibase 管理迁移版本
每次迁移必须同时提供回滚脚本（R{版本号}__{描述}.sql）
ALTER TABLE 在大表上执行要评估锁表时间
```

### 日志与监控
```
生产环境日志级别: INFO（业务模块）, WARN（框架模块）
日志禁止打印: 密码、Token、完整身份证号、完整银行卡号
关键操作必须打日志: 订单创建、支付回调、退款、登录/登出
异常日志必须包含堆栈和业务上下文（userId, orderId等）
使用 MDC 传递 traceId 实现全链路追踪
```

### Windows 开发注意
```
Git 配置 autocrlf: git config core.autocrlf input（统一使用LF换行符）
文件路径大小写: Windows不区分大小写，但Linux区分，保持统一小写
长路径问题: git config core.longpaths true
Docker Desktop 需启用 WSL2 后端
MySQL/Redis 建议使用 Docker 运行，避免 Windows 原生安装兼容问题
```

---

## API 设计规约

```
基础路径:    /api/v1/{资源名}
认证方式:    Bearer Token（JWT）放在 Authorization Header
请求格式:    Content-Type: application/json
响应格式:    统一 Result<T> 包装

响应结构:
{
  "code": 200,           // 200成功，其他为错误码（见ErrorCode枚举）
  "message": "success",  // 提示信息
  "data": { ... },       // 业务数据（列表用PageResult包装）
  "timestamp": 1711849200000
}

分页请求:
  GET /api/v1/orders?page=1&pageSize=20&status=1&startTime=2026-03-01

分页响应:
  {
    "code": 200,
    "data": {
      "list": [...],
      "total": 100,
      "page": 1,
      "pageSize": 20
    }
  }

错误码分段:
  1000-1999  通用错误（参数/认证/权限）
  2000-2999  订单模块
  3000-3999  商品模块
  4000-4999  支付模块
  5000-5999  用户模块
  6000-6999  营销模块
  7000-7999  商户模块
```

---

## 需求追溯

本项目使用 FR 编号体系追溯需求，详见 [RequirementsDocument.md](RequirementsDocument.md)。

```
FR-1xxx ~ FR-18xxx  → 商户管理平台（Web后台）
FR-20xxx            → 商户自定义APP（商户端）
FR-30xxx            → 用户端APP（消费者端）
NFR-xxx             → 非功能需求（技术需求）

在代码注释、Commit Message、PR描述中引用需求编号:
  // FR-3001: 商品创建接口
  feat(product): 商品CRUD接口实现 (FR-3001~FR-3010)
```

---

## Claude Code 使用提示

```
1. 修改代码前先读取相关文件，理解现有代码结构
2. 遵循本项目分层架构，不跨层调用
3. 新建API接口必须同时更新：Controller + Service + Mapper + DTO + VO
4. 数据库变更必须提供SQL迁移脚本
5. 生成代码后运行 lint 和 test 确认无报错
6. 金额相关逻辑使用 BigDecimal（Java）或 整数分（JS），不用浮点
7. 所有用户输入必须校验（后端@Valid，前端表单校验）
8. 返回前端的数据使用VO，敏感字段脱敏
9. Commit Message 遵循 Conventional Commits 格式
10. PR 提交前确保 rebase 到最新 develop 分支
```
