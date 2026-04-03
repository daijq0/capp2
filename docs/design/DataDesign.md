# 社区商户自定义APP平台 — 数据设计文档

> **版本**: v1.0
> **日期**: 2026-03-31
> **文档状态**: 正式发布
> **编制依据**: RequirementsDocument.md

---

## 目录

- [1. 数据库设计](#1-数据库设计)
- [2. 缓存设计](#2-缓存设计)
- [3. 消息设计](#3-消息设计)

---

## 1. 数据库设计

### 1.1 数据库命名规范

```
命名规范：
├── 表命名
│   ├── 格式: t_{模块}_{功能}
│   ├── 示例: t_user, t_merchant, t_order
│   └── 说明: 全部小写，下划线分隔
│
├── 字段命名
│   ├── 格式: 小写+下划线
│   ├── 示例: user_id, merchant_name
│   └── 说明: 与代码保持一致
│
├── 索引命名
│   ├── 主键: pk_{表名}
│   ├── 唯一索引: uk_{表名}_{字段}
│   └── 普通索引: idx_{表名}_{字段}
│
└── 外键命名
    └── fk_{表名}_{关联表}_{字段}
```

### 1.2 核心表设计

#### 1.2.1 用户表 (t_user)

| 字段名 | 类型 | 说明 |
|-------|------|------|
| id | BIGINT | 主键ID |
| user_no | VARCHAR(32) | 用户编号 |
| phone | VARCHAR(11) | 手机号 |
| password | VARCHAR(128) | 密码(加密) |
| nickname | VARCHAR(50) | 昵称 |
| avatar | VARCHAR(255) | 头像 |
| gender | TINYINT | 性别(0未知 1男 2女) |
| birthday | DATE | 生日 |
| status | TINYINT | 状态(0禁用 1正常) |
| merchant_id | BIGINT | 默认商户ID(游客) |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

#### 1.2.2 商户表 (t_merchant)

| 字段名 | 类型 | 说明 |
|-------|------|------|
| id | BIGINT | 主键ID |
| merchant_no | VARCHAR(32) | 商户编号 |
| name | VARCHAR(100) | 商户名称 |
| logo | VARCHAR(255) | Logo |
| cover_image | VARCHAR(255) | 封面图 |
| business_type | VARCHAR(20) | 业态(RESTAURANT/FASHION/RETAIL) |
| contact_name | VARCHAR(50) | 联系人 |
| contact_phone | VARCHAR(11) | 联系电话 |
| address | VARCHAR(255) | 地址 |
| longitude | DECIMAL(10,6) | 经度 |
| latitude | DECIMAL(10,6) | 纬度 |
| status | TINYINT | 状态(0禁用 1正常) |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

#### 1.2.3 商品表 (t_product)

| 字段名 | 类型 | 说明 |
|-------|------|------|
| id | BIGINT | 主键ID |
| product_no | VARCHAR(32) | 商品编号 |
| merchant_id | BIGINT | 商户ID |
| name | VARCHAR(100) | 商品名称 |
| category_id | BIGINT | 分类ID |
| main_image | VARCHAR(255) | 主图 |
| images | TEXT | 图片列表(JSON) |
| description | TEXT | 商品描述 |
| price | DECIMAL(10,2) | 售价 |
| original_price | DECIMAL(10,2) | 原价 |
| member_price | DECIMAL(10,2) | 会员价 |
| sales | INT | 销量 |
| status | TINYINT | 状态(0下架 1上架) |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

#### 1.2.4 商品SKU表 (t_product_sku)

| 字段名 | 类型 | 说明 |
|-------|------|------|
| id | BIGINT | 主键ID |
| sku_no | VARCHAR(32) | SKU编号 |
| product_id | BIGINT | 商品ID |
| merchant_id | BIGINT | 商户ID |
| spec_name | VARCHAR(50) | 规格名称 |
| spec_values | VARCHAR(255) | 规格值 |
| price | DECIMAL(10,2) | 价格 |
| stock | INT | 库存 |
| image | VARCHAR(255) | 规格图片 |
| status | TINYINT | 状态(0禁用 1启用) |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

#### 1.2.5 订单表 (t_order)

| 字段名 | 类型 | 说明 |
|-------|------|------|
| id | BIGINT | 主键ID |
| order_no | VARCHAR(32) | 订单编号 |
| merchant_id | BIGINT | 商户ID |
| store_id | BIGINT | 门店ID |
| user_id | BIGINT | 用户ID |
| order_type | VARCHAR(20) | 订单类型(DELIVERY/TAKEAWAY/DINE_IN) |
| total_amount | DECIMAL(10,2) | 订单金额 |
| discount_amount | DECIMAL(10,2) | 优惠金额 |
| delivery_fee | DECIMAL(10,2) | 配送费 |
| packing_fee | DECIMAL(10,2) | 打包费 |
| pay_amount | DECIMAL(10,2) | 实付金额 |
| status | VARCHAR(20) | 订单状态 |
| address_id | BIGINT | 地址ID |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

#### 1.2.6 订单明细表 (t_order_item)

| 字段名 | 类型 | 说明 |
|-------|------|------|
| id | BIGINT | 主键ID |
| order_id | BIGINT | 订单ID |
| product_id | BIGINT | 商品ID |
| sku_id | BIGINT | SKU ID |
| product_name | VARCHAR(100) | 商品名称 |
| sku_name | VARCHAR(50) | SKU名称 |
| price | DECIMAL(10,2) | 单价 |
| quantity | INT | 数量 |
| amount | DECIMAL(10,2) | 金额 |
| created_at | DATETIME | 创建时间 |

---

## 2. 缓存设计

### 2.1 Redis数据结构

```
Redis数据结构设计：
├── String类型
│   ├── 用户Token: token:{user_id}
│   ├── 验证码: sms:{phone}
│   └── 分布式锁: lock:{key}
│
├── Hash类型
│   ├── 商品缓存: product:{product_id}
│   └── 商户配置: merchant:{merchant_id}
│
├── List类型
│   ├── 订单队列: order:queue
│   └── 消息队列: message:queue
│
├── Set类型
│   ├── 用户标签: user:{user_id}:tags
│   └── 商品收藏: user:{user_id}:favorites
│
└── ZSet类型
    ├── 排行榜: ranking:{type}
    └── 延时队列: delayed:queue
```

### 2.2 缓存策略

| 缓存类型 | 缓存Key | 过期时间 | 更新策略 |
|---------|---------|---------|---------|
| 用户Token | token:{user_id} | 7天 | 主动更新 |
| 验证码 | sms:{phone} | 5分钟 | 主动更新 |
| 商品详情 | product:{product_id} | 1小时 | 主动更新 |
| 商户信息 | merchant:{merchant_id} | 30分钟 | 主动更新 |
| 排行榜 | ranking:{type} | 10分钟 | 定时更新 |

---

## 3. 消息设计

### 3.1 RabbitMQ队列设计

```
消息队列设计：
├── 订单消息
│   ├── order.create: 订单创建
│   ├── order.pay: 订单支付
│   ├── order.cancel: 订单取消
│   └── order.finish: 订单完成
│
├── 营销消息
│   ├── coupon.issue: 优惠券发放
│   ├── coupon.use: 优惠券核销
│   └── activity.start: 活动开始
│
├── 通知消息
│   ├── notice.order: 订单通知
│   ├── notice.payment: 支付通知
│   └── notice.marketing: 营销通知
│
└── 延迟消息
    ├── delay.order.cancel: 订单超时取消
    └── delay.order.auto-confirm: 订单自动确认
```

---

## 附录

### 附录A：文档修订记录

| 版本 | 日期 | 修订人 | 修订内容 |
|------|------|--------|---------|
| v1.0 | 2026-03-31 | 数据团队 | 初始版本，从design.md拆分 |

---

> **文档结束**
