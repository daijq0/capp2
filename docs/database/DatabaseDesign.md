# 社区商户自定义APP平台 — 数据库设计文档

> **版本**: v1.0
> **日期**: 2026-04-01
> **文档状态**: 正式发布
> **编制依据**: RequirementsDocument.md、design.md

---

## 目录

- [1. 数据库架构设计](#1-数据库架构设计)
- [2. 数据库分库分表策略](#2-数据库分库分表策略)
- [3. 核心数据表设计](#3-核心数据表设计)
- [4. 索引设计规范](#4-索引设计规范)
- [5. 数据字典](#5-数据字典)
- [6. 数据迁移策略](#6-数据迁移策略)
- [7. 数据库运维规范](#7-数据库运维规范)

---

## 1. 数据库架构设计

### 1.1 数据库整体架构

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              数据存储架构                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                        MySQL 集群 (主业务数据)                        │   │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                  │   │
│   │  │ 用户库       │  │ 商户库       │  │ 订单库       │                  │   │
│   │  │ user_db     │  │ merchant_db │  │ order_db    │                  │   │
│   │  └─────────────┘  └─────────────┘  └─────────────┘                  │   │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                  │   │
│   │  │ 商品库       │  │ 营销库       │  │ 支付库       │                  │   │
│   │  │ product_db  │  │ market_db   │  │ payment_db  │                  │   │
│   │  └─────────────┘  └─────────────┘  └─────────────┘                  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                        Redis 集群 (缓存/会话)                         │   │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                  │   │
│   │  │ 会话缓存     │  │ 数据缓存     │  │ 分布式锁     │                  │   │
│   │  └─────────────┘  └─────────────┘  └─────────────┘                  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│   ┌──────────────────────┐  ┌──────────────────────┐                      │
│   │   Elasticsearch      │  │   MongoDB            │                      │
│   │   (搜索/日志)         │  │   (评价/内容)        │                      │
│   └──────────────────────┘  └──────────────────────┘                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 数据库选型说明

| 数据库类型 | 产品 | 版本 | 使用场景 | 选型理由 |
|-----------|------|------|---------|---------|
| 关系型数据库 | MySQL | 8.0+ | 核心业务数据 | 成熟稳定、ACID特性、生态完善 |
| 缓存数据库 | Redis | 7.0+ | 缓存/会话/分布式锁 | 高性能、数据结构丰富 |
| 搜索引擎 | Elasticsearch | 8.0+ | 商品搜索/日志分析 | 全文搜索、聚合分析 |
| 文档数据库 | MongoDB | 6.0+ | 评价/日志/非结构化数据 | 文档模型灵活、水平扩展 |
| 时序数据库 | InfluxDB | 2.0+ | 监控数据 | 时序数据存储、高效聚合 |

### 1.3 数据库连接配置

```yaml
# MySQL 连接池配置
spring:
  datasource:
    type: com.zaxxer.hikari.HikariDataSource
    hikari:
      minimum-idle: 10
      maximum-pool-size: 50
      idle-timeout: 600000
      max-lifetime: 1800000
      connection-timeout: 30000
      pool-name: CommunityHikariPool

# Redis 连接配置
  redis:
    cluster:
      nodes: redis1:6379,redis2:6379,redis3:6379
      max-redirects: 3
    lettuce:
      pool:
        max-active: 100
        max-idle: 50
        min-idle: 10
```

---

## 2. 数据库分库分表策略

### 2.1 分库策略

| 业务域 | 数据库名 | 分库键 | 分库数量 | 分库算法 |
|-------|---------|-------|---------|---------|
| 用户中心 | user_db | user_id | 4 | user_id % 4 |
| 商户中心 | merchant_db | merchant_id | 4 | merchant_id % 4 |
| 商品中心 | product_db | merchant_id | 4 | merchant_id % 4 |
| 订单中心 | order_db | merchant_id | 8 | merchant_id % 8 |
| 支付中心 | payment_db | merchant_id | 4 | merchant_id % 4 |
| 营销中心 | market_db | merchant_id | 4 | merchant_id % 4 |

### 2.2 分表策略

| 表名 | 分表键 | 分表策略 | 分表数量 | 说明 |
|------|-------|---------|---------|------|
| t_order | create_time | 按月分表 | 12/年 | 订单表按月分表 |
| t_order_item | order_id | 跟随订单表 | 12/年 | 订单商品表跟随订单 |
| t_payment_record | create_time | 按月分表 | 12/年 | 支付流水按月分表 |
| t_points_record | create_time | 按月分表 | 12/年 | 积分记录按月分表 |
| t_user_login_log | create_time | 按月分表 | 12/年 | 登录日志按月分表 |

### 2.3 分片规则配置

```java
// ShardingSphere 分片规则配置示例
@Configuration
public class ShardingConfig {

    @Bean
    public DataSource shardingDataSource() throws SQLException {
        // 订单表分片规则
        TableRuleConfiguration orderTableRule = new TableRuleConfiguration();
        orderTableRule.setLogicTable("t_order");
        orderTableRule.setActualDataNodes("order_db${0..7}.t_order_${202601..202612}");
        orderTableRule.setTableShardingStrategy(
            new StandardShardingStrategyConfiguration("create_time",
                new OrderTableShardingAlgorithm()));
        orderTableRule.setDatabaseShardingStrategy(
            new StandardShardingStrategyConfiguration("merchant_id",
                new OrderDbShardingAlgorithm()));

        // ... 其他表配置

        return ShardingDataSourceFactory.createDataSource(shardingRuleConfig);
    }
}
```

---

## 3. 核心数据表设计

### 3.1 用户域 (user_db)

#### 3.1.1 用户基础信息表 (t_user)

```sql
CREATE TABLE `t_user` (
  `id` bigint NOT NULL COMMENT '用户ID（雪花算法）',
  `user_no` varchar(32) NOT NULL COMMENT '用户编号',
  `phone` varchar(20) NOT NULL COMMENT '手机号',
  `password` varchar(100) DEFAULT NULL COMMENT '密码（BCrypt加密）',
  `nickname` varchar(50) DEFAULT NULL COMMENT '昵称',
  `avatar` varchar(500) DEFAULT NULL COMMENT '头像URL',
  `gender` tinyint DEFAULT 0 COMMENT '性别: 0-未知 1-男 2-女',
  `birthday` date DEFAULT NULL COMMENT '生日',
  `email` varchar(100) DEFAULT NULL COMMENT '邮箱',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态: 0-禁用 1-正常 2-注销中',
  `register_source` varchar(20) DEFAULT NULL COMMENT '注册来源: APP/MINI_PROGRAM/H5',
  `register_channel` varchar(50) DEFAULT NULL COMMENT '注册渠道',
  `invite_user_id` bigint DEFAULT NULL COMMENT '邀请人用户ID',
  `register_time` datetime NOT NULL COMMENT '注册时间',
  `last_login_time` datetime DEFAULT NULL COMMENT '最后登录时间',
  `last_login_ip` varchar(50) DEFAULT NULL COMMENT '最后登录IP',
  `last_login_device` varchar(100) DEFAULT NULL COMMENT '最后登录设备',
  `login_count` int NOT NULL DEFAULT 0 COMMENT '登录次数',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `is_deleted` tinyint NOT NULL DEFAULT 0 COMMENT '逻辑删除: 0-未删除 1-已删除',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_user_no` (`user_no`),
  UNIQUE KEY `uk_phone` (`phone`),
  KEY `idx_invite_user` (`invite_user_id`),
  KEY `idx_register_time` (`register_time`),
  KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='用户基础信息表';
```

#### 3.1.2 用户第三方账号绑定表 (t_user_third_party)

```sql
CREATE TABLE `t_user_third_party` (
  `id` bigint NOT NULL COMMENT '主键ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `platform` varchar(20) NOT NULL COMMENT '平台: WECHAT/ALIPAY/APPLE/QQ',
  `open_id` varchar(100) NOT NULL COMMENT '第三方OpenID',
  `union_id` varchar(100) DEFAULT NULL COMMENT 'UnionID',
  `nickname` varchar(100) DEFAULT NULL COMMENT '第三方昵称',
  `avatar` varchar(500) DEFAULT NULL COMMENT '第三方头像',
  `gender` tinyint DEFAULT NULL COMMENT '性别',
  `province` varchar(50) DEFAULT NULL COMMENT '省份',
  `city` varchar(50) DEFAULT NULL COMMENT '城市',
  `bind_time` datetime NOT NULL COMMENT '绑定时间',
  `last_auth_time` datetime DEFAULT NULL COMMENT '最近授权时间',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态: 0-解绑 1-绑定',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_platform_openid` (`platform`, `open_id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_union_id` (`union_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='用户第三方账号绑定表';
```

#### 3.1.3 用户收货地址表 (t_user_address)

```sql
CREATE TABLE `t_user_address` (
  `id` bigint NOT NULL COMMENT '地址ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `consignee` varchar(50) NOT NULL COMMENT '收货人姓名',
  `phone` varchar(20) NOT NULL COMMENT '联系电话',
  `province_code` varchar(10) DEFAULT NULL COMMENT '省编码',
  `province` varchar(50) NOT NULL COMMENT '省',
  `city_code` varchar(10) DEFAULT NULL COMMENT '市编码',
  `city` varchar(50) NOT NULL COMMENT '市',
  `district_code` varchar(10) DEFAULT NULL COMMENT '区编码',
  `district` varchar(50) NOT NULL COMMENT '区',
  `address` varchar(200) NOT NULL COMMENT '详细地址',
  `longitude` decimal(10,7) DEFAULT NULL COMMENT '经度',
  `latitude` decimal(10,7) DEFAULT NULL COMMENT '纬度',
  `tag` varchar(20) DEFAULT NULL COMMENT '标签: 家/公司/学校',
  `is_default` tinyint NOT NULL DEFAULT 0 COMMENT '是否默认: 0-否 1-是',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `is_deleted` tinyint NOT NULL DEFAULT 0 COMMENT '逻辑删除: 0-未删除 1-已删除',
  PRIMARY KEY (`id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_location` (`longitude`, `latitude`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='用户收货地址表';
```

#### 3.1.4 用户登录日志表 (t_user_login_log)

```sql
CREATE TABLE `t_user_login_log_yyyyMM` (
  `id` bigint NOT NULL COMMENT '日志ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `login_type` varchar(20) NOT NULL COMMENT '登录方式: PASSWORD/SMS/WECHAT/ALIPAY',
  `login_time` datetime NOT NULL COMMENT '登录时间',
  `login_ip` varchar(50) NOT NULL COMMENT '登录IP',
  `login_device` varchar(100) DEFAULT NULL COMMENT '登录设备',
  `device_model` varchar(100) DEFAULT NULL COMMENT '设备型号',
  `os_type` varchar(20) DEFAULT NULL COMMENT '操作系统: IOS/ANDROID/WINDOWS/MAC',
  `os_version` varchar(50) DEFAULT NULL COMMENT '系统版本',
  `app_version` varchar(20) DEFAULT NULL COMMENT 'APP版本',
  `login_status` tinyint NOT NULL COMMENT '登录状态: 0-失败 1-成功',
  `fail_reason` varchar(200) DEFAULT NULL COMMENT '失败原因',
  `logout_time` datetime DEFAULT NULL COMMENT '登出时间',
  `token_id` varchar(64) DEFAULT NULL COMMENT 'TokenID',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (`id`),
  KEY `idx_user_time` (`user_id`, `login_time`),
  KEY `idx_login_time` (`login_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='用户登录日志表';
```

### 3.2 商户域 (merchant_db)

#### 3.2.1 商户基础信息表 (t_merchant)

```sql
CREATE TABLE `t_merchant` (
  `id` bigint NOT NULL COMMENT '商户ID',
  `merchant_no` varchar(32) NOT NULL COMMENT '商户编号',
  `name` varchar(100) NOT NULL COMMENT '商户名称',
  `short_name` varchar(50) DEFAULT NULL COMMENT '商户简称',
  `logo` varchar(500) DEFAULT NULL COMMENT 'Logo URL',
  `cover_image` varchar(500) DEFAULT NULL COMMENT '封面图',
  `description` text COMMENT '商户简介',
  `business_type` varchar(20) NOT NULL COMMENT '业态类型: RESTAURANT/FASHION/RETAIL',
  `industry_code` varchar(20) DEFAULT NULL COMMENT '行业编码',
  `contact_name` varchar(50) NOT NULL COMMENT '联系人',
  `contact_phone` varchar(20) NOT NULL COMMENT '联系电话',
  `contact_email` varchar(100) DEFAULT NULL COMMENT '联系邮箱',
  `province_code` varchar(10) DEFAULT NULL COMMENT '省编码',
  `province` varchar(50) DEFAULT NULL COMMENT '省',
  `city_code` varchar(10) DEFAULT NULL COMMENT '市编码',
  `city` varchar(50) DEFAULT NULL COMMENT '市',
  `district_code` varchar(10) DEFAULT NULL COMMENT '区编码',
  `district` varchar(50) DEFAULT NULL COMMENT '区',
  `address` varchar(200) DEFAULT NULL COMMENT '详细地址',
  `longitude` decimal(10,7) DEFAULT NULL COMMENT '经度',
  `latitude` decimal(10,7) DEFAULT NULL COMMENT '纬度',
  `delivery_radius` int DEFAULT 3000 COMMENT '配送半径(米)',
  `service_area` text DEFAULT NULL COMMENT '服务区域JSON(多边形坐标)',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态: 0-禁用 1-正常 2-审核中 3-审核拒绝',
  `audit_time` datetime DEFAULT NULL COMMENT '审核时间',
  `auditor` varchar(50) DEFAULT NULL COMMENT '审核人',
  `audit_remark` varchar(500) DEFAULT NULL COMMENT '审核备注',
  `expire_time` datetime DEFAULT NULL COMMENT '服务到期时间',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `is_deleted` tinyint NOT NULL DEFAULT 0 COMMENT '逻辑删除: 0-未删除 1-已删除',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_merchant_no` (`merchant_no`),
  KEY `idx_status` (`status`),
  KEY `idx_business_type` (`business_type`),
  KEY `idx_location` (`longitude`, `latitude`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商户基础信息表';
```

#### 3.2.2 门店信息表 (t_store)

```sql
CREATE TABLE `t_store` (
  `id` bigint NOT NULL COMMENT '门店ID',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `store_no` varchar(32) NOT NULL COMMENT '门店编号',
  `name` varchar(100) NOT NULL COMMENT '门店名称',
  `logo` varchar(500) DEFAULT NULL COMMENT 'Logo',
  `cover_image` varchar(500) DEFAULT NULL COMMENT '封面图',
  `province_code` varchar(10) DEFAULT NULL COMMENT '省编码',
  `province` varchar(50) NOT NULL COMMENT '省',
  `city_code` varchar(10) DEFAULT NULL COMMENT '市编码',
  `city` varchar(50) NOT NULL COMMENT '市',
  `district_code` varchar(10) DEFAULT NULL COMMENT '区编码',
  `district` varchar(50) NOT NULL COMMENT '区',
  `address` varchar(200) NOT NULL COMMENT '详细地址',
  `longitude` decimal(10,7) DEFAULT NULL COMMENT '经度',
  `latitude` decimal(10,7) DEFAULT NULL COMMENT '纬度',
  `delivery_radius` int DEFAULT 3000 COMMENT '配送半径(米)',
  `service_area` text DEFAULT NULL COMMENT '服务区域JSON',
  `contact_phone` varchar(20) DEFAULT NULL COMMENT '联系电话',
  `business_hours` varchar(500) DEFAULT NULL COMMENT '营业时间JSON',
  `is_open` tinyint NOT NULL DEFAULT 1 COMMENT '营业状态: 0-休息 1-营业',
  `open_time` datetime DEFAULT NULL COMMENT '开业时间',
  `close_time` datetime DEFAULT NULL COMMENT '歇业时间',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态: 0-禁用 1-正常',
  `sort` int DEFAULT 0 COMMENT '排序',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `is_deleted` tinyint NOT NULL DEFAULT 0 COMMENT '逻辑删除: 0-未删除 1-已删除',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_store_no` (`store_no`),
  KEY `idx_merchant_id` (`merchant_id`),
  KEY `idx_location` (`longitude`, `latitude`),
  KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='门店信息表';
```

#### 3.2.3 商户配置表 (t_merchant_config)

```sql
CREATE TABLE `t_merchant_config` (
  `id` bigint NOT NULL COMMENT '配置ID',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `store_id` bigint DEFAULT NULL COMMENT '门店ID(为空表示全局配置)',
  `config_group` varchar(50) NOT NULL COMMENT '配置分组: BASIC/PAYMENT/DELIVERY/MARKETING/NOTICE',
  `config_key` varchar(100) NOT NULL COMMENT '配置键',
  `config_value` text COMMENT '配置值(JSON)',
  `value_type` varchar(20) DEFAULT 'STRING' COMMENT '值类型: STRING/JSON/NUMBER/BOOLEAN',
  `description` varchar(200) DEFAULT NULL COMMENT '配置说明',
  `is_public` tinyint NOT NULL DEFAULT 0 COMMENT '是否公开: 0-否 1-是',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_merchant_store_key` (`merchant_id`, `store_id`, `config_key`),
  KEY `idx_config_group` (`config_group`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商户配置表';

-- 配置项说明
-- BASIC 分组:
--   enabled_modules: 启用的功能模块JSON
--   theme_config: 主题配置JSON
--   service_fee: 服务费率
-- DELIVERY 分组:
--   delivery_fee_config: 配送费配置JSON
--   delivery_time_config: 配送时间配置
-- PAYMENT 分组:
--   wechat_pay_config: 微信支付配置
--   alipay_config: 支付宝配置
-- MARKETING 分组:
--   points_rate: 积分比率
--   member_config: 会员配置
-- NOTICE 分组:
--   sms_config: 短信配置
--   push_config: 推送配置
```

#### 3.2.4 商户资质表 (t_merchant_qualification)

```sql
CREATE TABLE `t_merchant_qualification` (
  `id` bigint NOT NULL COMMENT '资质ID',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `qualification_type` varchar(50) NOT NULL COMMENT '资质类型: BUSINESS_LICENSE/FOOD_LICENSE/ID_CARD',
  `qualification_name` varchar(100) NOT NULL COMMENT '资质名称',
  `qualification_no` varchar(100) DEFAULT NULL COMMENT '资质编号',
  `image_url` varchar(500) NOT NULL COMMENT '资质图片URL',
  `start_date` date DEFAULT NULL COMMENT '有效期开始',
  `end_date` date DEFAULT NULL COMMENT '有效期结束',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态: 0-无效 1-有效 2-审核中 3-审核拒绝',
  `audit_time` datetime DEFAULT NULL COMMENT '审核时间',
  `auditor` varchar(50) DEFAULT NULL COMMENT '审核人',
  `audit_remark` varchar(500) DEFAULT NULL COMMENT '审核备注',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  KEY `idx_merchant_id` (`merchant_id`),
  KEY `idx_type_status` (`qualification_type`, `status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商户资质表';
```

### 3.3 商品域 (product_db)

#### 3.3.1 商品分类表 (t_category)

```sql
CREATE TABLE `t_category` (
  `id` bigint NOT NULL COMMENT '分类ID',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `store_id` bigint DEFAULT NULL COMMENT '门店ID(为空表示全局)',
  `parent_id` bigint DEFAULT 0 COMMENT '父分类ID(0表示顶级)',
  `name` varchar(50) NOT NULL COMMENT '分类名称',
  `icon` varchar(500) DEFAULT NULL COMMENT '分类图标',
  `image` varchar(500) DEFAULT NULL COMMENT '分类图片',
  `level` tinyint NOT NULL DEFAULT 1 COMMENT '层级: 1/2/3',
  `path` varchar(200) DEFAULT NULL COMMENT '分类路径(1/2/3)',
  `sort` int DEFAULT 0 COMMENT '排序',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态: 0-禁用 1-正常',
  `is_leaf` tinyint NOT NULL DEFAULT 1 COMMENT '是否叶子节点: 0-否 1-是',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `is_deleted` tinyint NOT NULL DEFAULT 0 COMMENT '逻辑删除: 0-未删除 1-已删除',
  PRIMARY KEY (`id`),
  KEY `idx_merchant_parent` (`merchant_id`, `parent_id`),
  KEY `idx_merchant_store` (`merchant_id`, `store_id`),
  KEY `idx_path` (`path`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品分类表';
```

#### 3.3.2 商品SPU表 (t_product)

```sql
CREATE TABLE `t_product` (
  `id` bigint NOT NULL COMMENT '商品ID',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `store_id` bigint DEFAULT NULL COMMENT '门店ID',
  `category_id` bigint NOT NULL COMMENT '分类ID',
  `product_no` varchar(32) NOT NULL COMMENT '商品编号',
  `name` varchar(200) NOT NULL COMMENT '商品名称',
  `sub_title` varchar(200) DEFAULT NULL COMMENT '副标题',
  `description` text COMMENT '商品描述',
  `main_image` varchar(500) NOT NULL COMMENT '主图',
  `images` text COMMENT '图片列表JSON',
  `video` varchar(500) DEFAULT NULL COMMENT '视频URL',
  `product_type` tinyint NOT NULL DEFAULT 1 COMMENT '商品类型: 1-实物 2-虚拟 3-服务',
  `is_multi_spec` tinyint NOT NULL DEFAULT 0 COMMENT '是否多规格: 0-否 1-是',
  `price` decimal(10,2) NOT NULL COMMENT '销售价',
  `original_price` decimal(10,2) DEFAULT NULL COMMENT '原价',
  `member_price` decimal(10,2) DEFAULT NULL COMMENT '会员价',
  `cost_price` decimal(10,2) DEFAULT NULL COMMENT '成本价',
  `total_stock` int NOT NULL DEFAULT 0 COMMENT '总库存',
  `available_stock` int NOT NULL DEFAULT 0 COMMENT '可用库存',
  `locked_stock` int NOT NULL DEFAULT 0 COMMENT '锁定库存',
  `unit` varchar(20) DEFAULT '件' COMMENT '单位',
  `weight` decimal(10,2) DEFAULT NULL COMMENT '重量(kg)',
  `volume` decimal(10,2) DEFAULT NULL COMMENT '体积(m³)',
  `sales` int NOT NULL DEFAULT 0 COMMENT '销量',
  `virtual_sales` int DEFAULT 0 COMMENT '虚拟销量',
  `view_count` int DEFAULT 0 COMMENT '浏览量',
  `favorite_count` int DEFAULT 0 COMMENT '收藏数',
  `sort` int DEFAULT 0 COMMENT '排序',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态: 0-下架 1-上架 2-售罄',
  `is_recommend` tinyint NOT NULL DEFAULT 0 COMMENT '是否推荐: 0-否 1-是',
  `is_new` tinyint NOT NULL DEFAULT 0 COMMENT '是否新品: 0-否 1-是',
  `is_hot` tinyint NOT NULL DEFAULT 0 COMMENT '是否热销: 0-否 1-是',
  `tags` varchar(200) DEFAULT NULL COMMENT '标签JSON',
  `detail_content` longtext COMMENT '详情内容(富文本)',
  `sale_time_start` datetime DEFAULT NULL COMMENT '开售时间',
  `sale_time_end` datetime DEFAULT NULL COMMENT '停售时间',
  `create_by` bigint DEFAULT NULL COMMENT '创建人',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `is_deleted` tinyint NOT NULL DEFAULT 0 COMMENT '逻辑删除: 0-未删除 1-已删除',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_product_no` (`product_no`),
  KEY `idx_merchant_category` (`merchant_id`, `category_id`),
  KEY `idx_merchant_store` (`merchant_id`, `store_id`),
  KEY `idx_status_sort` (`status`, `sort`),
  KEY `idx_status_sales` (`status`, `sales`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品SPU表';
```

#### 3.3.3 商品规格表 (t_product_spec)

```sql
CREATE TABLE `t_product_spec` (
  `id` bigint NOT NULL COMMENT '规格ID',
  `product_id` bigint NOT NULL COMMENT '商品ID',
  `name` varchar(50) NOT NULL COMMENT '规格名称(颜色/尺码/口味)',
  `sort` int DEFAULT 0 COMMENT '排序',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  KEY `idx_product_id` (`product_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品规格表';
```

#### 3.3.4 商品规格值表 (t_product_spec_value)

```sql
CREATE TABLE `t_product_spec_value` (
  `id` bigint NOT NULL COMMENT '规格值ID',
  `spec_id` bigint NOT NULL COMMENT '规格ID',
  `value` varchar(100) NOT NULL COMMENT '规格值',
  `image` varchar(500) DEFAULT NULL COMMENT '规格图片',
  `color_code` varchar(20) DEFAULT NULL COMMENT '颜色编码',
  `sort` int DEFAULT 0 COMMENT '排序',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (`id`),
  KEY `idx_spec_id` (`spec_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品规格值表';
```

#### 3.3.5 商品SKU表 (t_product_sku)

```sql
CREATE TABLE `t_product_sku` (
  `id` bigint NOT NULL COMMENT 'SKU ID',
  `product_id` bigint NOT NULL COMMENT '商品ID',
  `sku_no` varchar(64) NOT NULL COMMENT 'SKU编号',
  `specs` varchar(500) NOT NULL COMMENT '规格JSON [{"specId":1,"specName":"颜色","valueId":1,"value":"红色"}]',
  `specs_desc` varchar(200) DEFAULT NULL COMMENT '规格描述',
  `price` decimal(10,2) NOT NULL COMMENT '销售价',
  `original_price` decimal(10,2) DEFAULT NULL COMMENT '原价',
  `member_price` decimal(10,2) DEFAULT NULL COMMENT '会员价',
  `cost_price` decimal(10,2) DEFAULT NULL COMMENT '成本价',
  `total_stock` int NOT NULL DEFAULT 0 COMMENT '总库存',
  `available_stock` int NOT NULL DEFAULT 0 COMMENT '可用库存',
  `locked_stock` int NOT NULL DEFAULT 0 COMMENT '锁定库存',
  `image` varchar(500) DEFAULT NULL COMMENT 'SKU图片',
  `weight` decimal(10,2) DEFAULT NULL COMMENT '重量(kg)',
  `volume` decimal(10,2) DEFAULT NULL COMMENT '体积(m³)',
  `barcode` varchar(50) DEFAULT NULL COMMENT '条形码',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态: 0-禁用 1-正常',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_sku_no` (`sku_no`),
  KEY `idx_product_id` (`product_id`),
  KEY `idx_barcode` (`barcode`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品SKU表';
```

### 3.4 订单域 (order_db)

#### 3.4.1 订单主表 (t_order_yyyyMM)

```sql
CREATE TABLE `t_order_yyyyMM` (
  `id` bigint NOT NULL COMMENT '订单ID',
  `order_no` varchar(64) NOT NULL COMMENT '订单号',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `store_id` bigint NOT NULL COMMENT '门店ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `order_type` tinyint NOT NULL COMMENT '订单类型: 1-外卖 2-堂食 3-自提 4-快递',
  `table_no` varchar(20) DEFAULT NULL COMMENT '桌号(堂食)',
  `table_id` bigint DEFAULT NULL COMMENT '桌台ID',
  `order_source` varchar(20) DEFAULT 'APP' COMMENT '订单来源: APP/MINI_PROGRAM/H5/SCAN',
  `parent_order_id` bigint DEFAULT NULL COMMENT '主订单ID(加单场景)',
  `status` smallint NOT NULL DEFAULT 0 COMMENT '订单状态',
  `product_count` int NOT NULL COMMENT '商品数量',
  `product_amount` decimal(10,2) NOT NULL COMMENT '商品金额',
  `discount_amount` decimal(10,2) DEFAULT 0 COMMENT '优惠金额',
  `delivery_fee` decimal(10,2) DEFAULT 0 COMMENT '配送费',
  `package_fee` decimal(10,2) DEFAULT 0 COMMENT '包装费',
  `service_fee` decimal(10,2) DEFAULT 0 COMMENT '服务费',
  `total_amount` decimal(10,2) NOT NULL COMMENT '订单总金额',
  `pay_amount` decimal(10,2) NOT NULL COMMENT '实付金额',
  `coupon_id` bigint DEFAULT NULL COMMENT '优惠券ID',
  `coupon_no` varchar(64) DEFAULT NULL COMMENT '优惠券编号',
  `coupon_amount` decimal(10,2) DEFAULT 0 COMMENT '优惠券抵扣金额',
  `promotion_id` bigint DEFAULT NULL COMMENT '促销活动ID',
  `promotion_amount` decimal(10,2) DEFAULT 0 COMMENT '促销优惠金额',
  `points_amount` decimal(10,2) DEFAULT 0 COMMENT '积分抵扣金额',
  `points_used` int DEFAULT 0 COMMENT '使用积分',
  `consignee` varchar(50) DEFAULT NULL COMMENT '收货人',
  `phone` varchar(20) DEFAULT NULL COMMENT '联系电话',
  `province_code` varchar(10) DEFAULT NULL COMMENT '省编码',
  `province` varchar(50) DEFAULT NULL COMMENT '省',
  `city_code` varchar(10) DEFAULT NULL COMMENT '市编码',
  `city` varchar(50) DEFAULT NULL COMMENT '市',
  `district_code` varchar(10) DEFAULT NULL COMMENT '区编码',
  `district` varchar(50) DEFAULT NULL COMMENT '区',
  `address` varchar(200) DEFAULT NULL COMMENT '详细地址',
  `longitude` decimal(10,7) DEFAULT NULL COMMENT '经度',
  `latitude` decimal(10,7) DEFAULT NULL COMMENT '纬度',
  `remark` varchar(500) DEFAULT NULL COMMENT '订单备注',
  `tableware_count` int DEFAULT 0 COMMENT '餐具数量',
  `delivery_type` tinyint DEFAULT NULL COMMENT '配送方式: 1-商家配送 2-三方配送 3-自提',
  `delivery_time` datetime DEFAULT NULL COMMENT '期望送达时间',
  `delivery_rider_id` bigint DEFAULT NULL COMMENT '骑手ID',
  `delivery_rider_name` varchar(50) DEFAULT NULL COMMENT '骑手姓名',
  `delivery_rider_phone` varchar(20) DEFAULT NULL COMMENT '骑手电话',
  `pickup_code` varchar(20) DEFAULT NULL COMMENT '取餐码',
  `invoice_type` tinyint DEFAULT NULL COMMENT '发票类型: 1-个人 2-企业',
  `invoice_title` varchar(100) DEFAULT NULL COMMENT '发票抬头',
  `invoice_tax_no` varchar(50) DEFAULT NULL COMMENT '纳税人识别号',
  `pay_type` tinyint DEFAULT NULL COMMENT '支付方式: 1-微信 2-支付宝 3-余额',
  `pay_status` tinyint NOT NULL DEFAULT 0 COMMENT '支付状态: 0-待支付 1-已支付 2-已退款',
  `pay_time` datetime DEFAULT NULL COMMENT '支付时间',
  `pay_trade_no` varchar(64) DEFAULT NULL COMMENT '支付流水号',
  `accept_time` datetime DEFAULT NULL COMMENT '接单时间',
  `prepare_time` datetime DEFAULT NULL COMMENT '开始制作时间',
  `ready_time` datetime DEFAULT NULL COMMENT '制作完成时间',
  `delivery_time` datetime DEFAULT NULL COMMENT '配送开始时间',
  `complete_time` datetime DEFAULT NULL COMMENT '完成时间',
  `cancel_time` datetime DEFAULT NULL COMMENT '取消时间',
  `cancel_type` tinyint DEFAULT NULL COMMENT '取消方: 1-用户 2-商户 3-系统',
  `cancel_reason` varchar(200) DEFAULT NULL COMMENT '取消原因',
  `cancel_reason_id` int DEFAULT NULL COMMENT '取消原因ID',
  `refund_status` tinyint DEFAULT 0 COMMENT '退款状态: 0-无 1-退款中 2-已退款',
  `refund_amount` decimal(10,2) DEFAULT NULL COMMENT '退款金额',
  `is_evaluated` tinyint NOT NULL DEFAULT 0 COMMENT '是否评价: 0-否 1-是',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_order_no` (`order_no`),
  KEY `idx_merchant_status` (`merchant_id`, `status`),
  KEY `idx_merchant_time` (`merchant_id`, `create_time`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_pay_trade_no` (`pay_trade_no`),
  KEY `idx_create_time` (`create_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='订单主表';
```

#### 3.4.2 订单商品表 (t_order_item_yyyyMM)

```sql
CREATE TABLE `t_order_item_yyyyMM` (
  `id` bigint NOT NULL COMMENT '订单商品ID',
  `order_id` bigint NOT NULL COMMENT '订单ID',
  `order_no` varchar(64) NOT NULL COMMENT '订单号',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `product_id` bigint NOT NULL COMMENT '商品ID',
  `sku_id` bigint DEFAULT NULL COMMENT 'SKU ID',
  `product_name` varchar(200) NOT NULL COMMENT '商品名称',
  `product_image` varchar(500) NOT NULL COMMENT '商品图片',
  `sku_specs` varchar(500) DEFAULT NULL COMMENT 'SKU规格JSON',
  `sku_specs_desc` varchar(200) DEFAULT NULL COMMENT '规格描述',
  `price` decimal(10,2) NOT NULL COMMENT '单价',
  `original_price` decimal(10,2) DEFAULT NULL COMMENT '原价',
  `quantity` int NOT NULL COMMENT '数量',
  `amount` decimal(10,2) NOT NULL COMMENT '小计金额',
  `discount_amount` decimal(10,2) DEFAULT 0 COMMENT '优惠金额',
  `real_amount` decimal(10,2) NOT NULL COMMENT '实付金额',
  `add_items` text COMMENT '加料项目JSON',
  `remark` varchar(200) DEFAULT NULL COMMENT '备注',
  `refund_status` tinyint DEFAULT 0 COMMENT '退款状态: 0-无 1-退款中 2-已退款',
  `refund_quantity` int DEFAULT 0 COMMENT '退款数量',
  `refund_amount` decimal(10,2) DEFAULT NULL COMMENT '退款金额',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (`id`),
  KEY `idx_order_id` (`order_id`),
  KEY `idx_product_id` (`product_id`),
  KEY `idx_user_id` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='订单商品表';
```

#### 3.4.3 订单状态变更记录表 (t_order_status_log)

```sql
CREATE TABLE `t_order_status_log` (
  `id` bigint NOT NULL COMMENT '日志ID',
  `order_id` bigint NOT NULL COMMENT '订单ID',
  `order_no` varchar(64) NOT NULL COMMENT '订单号',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `from_status` smallint DEFAULT NULL COMMENT '原状态',
  `to_status` smallint NOT NULL COMMENT '新状态',
  `action` varchar(50) NOT NULL COMMENT '操作: PAY/ACCEPT/REJECT/PREPARE/READY/DELIVER/COMPLETE/CANCEL/REFUND',
  `operator_type` tinyint NOT NULL COMMENT '操作人类型: 1-用户 2-商户 3-骑手 4-系统',
  `operator_id` bigint DEFAULT NULL COMMENT '操作人ID',
  `operator_name` varchar(50) DEFAULT NULL COMMENT '操作人姓名',
  `remark` varchar(500) DEFAULT NULL COMMENT '备注',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (`id`),
  KEY `idx_order_id` (`order_id`),
  KEY `idx_merchant_time` (`merchant_id`, `create_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='订单状态变更记录表';
```

### 3.5 支付域 (payment_db)

#### 3.5.1 支付流水表 (t_payment_record)

```sql
CREATE TABLE `t_payment_record` (
  `id` bigint NOT NULL COMMENT '支付ID',
  `payment_no` varchar(64) NOT NULL COMMENT '支付流水号',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `order_id` bigint NOT NULL COMMENT '订单ID',
  `order_no` varchar(64) NOT NULL COMMENT '订单号',
  `pay_type` tinyint NOT NULL COMMENT '支付方式: 1-微信 2-支付宝 3-余额 4-积分',
  `pay_channel` varchar(20) DEFAULT NULL COMMENT '支付渠道: APP/H5/JSAPI/NATIVE',
  `pay_amount` decimal(10,2) NOT NULL COMMENT '支付金额',
  `currency` varchar(10) DEFAULT 'CNY' COMMENT '币种',
  `status` tinyint NOT NULL DEFAULT 0 COMMENT '状态: 0-待支付 1-支付成功 2-支付失败 3-已关闭 4-已退款',
  `third_party_no` varchar(64) DEFAULT NULL COMMENT '第三方交易号',
  `third_party_data` text COMMENT '第三方返回数据JSON',
  `pay_time` datetime DEFAULT NULL COMMENT '支付时间',
  `expire_time` datetime DEFAULT NULL COMMENT '过期时间',
  `notify_url` varchar(200) DEFAULT NULL COMMENT '回调地址',
  `notify_status` tinyint DEFAULT 0 COMMENT '回调状态: 0-未回调 1-已回调',
  `notify_time` datetime DEFAULT NULL COMMENT '回调时间',
  `notify_count` int DEFAULT 0 COMMENT '回调次数',
  `client_ip` varchar(50) DEFAULT NULL COMMENT '客户端IP',
  `device_info` varchar(200) DEFAULT NULL COMMENT '设备信息',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_payment_no` (`payment_no`),
  KEY `idx_order_id` (`order_id`),
  KEY `idx_merchant_user` (`merchant_id`, `user_id`),
  KEY `idx_third_party_no` (`third_party_no`),
  KEY `idx_status_time` (`status`, `create_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='支付流水表';
```

#### 3.5.2 退款记录表 (t_refund_record)

```sql
CREATE TABLE `t_refund_record` (
  `id` bigint NOT NULL COMMENT '退款ID',
  `refund_no` varchar(64) NOT NULL COMMENT '退款流水号',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `order_id` bigint NOT NULL COMMENT '订单ID',
  `order_no` varchar(64) NOT NULL COMMENT '订单号',
  `payment_id` bigint NOT NULL COMMENT '支付ID',
  `payment_no` varchar(64) NOT NULL COMMENT '支付流水号',
  `refund_type` tinyint NOT NULL COMMENT '退款类型: 1-仅退款 2-退货退款',
  `refund_reason` varchar(200) NOT NULL COMMENT '退款原因',
  `refund_reason_id` int DEFAULT NULL COMMENT '退款原因ID',
  `refund_amount` decimal(10,2) NOT NULL COMMENT '退款金额',
  `apply_time` datetime NOT NULL COMMENT '申请时间',
  `status` tinyint NOT NULL DEFAULT 0 COMMENT '状态: 0-待审核 1-审核通过 2-审核拒绝 3-退款中 4-退款成功 5-退款失败',
  `audit_time` datetime DEFAULT NULL COMMENT '审核时间',
  `auditor` varchar(50) DEFAULT NULL COMMENT '审核人',
  `audit_remark` varchar(500) DEFAULT NULL COMMENT '审核备注',
  `third_party_refund_no` varchar(64) DEFAULT NULL COMMENT '第三方退款号',
  `refund_time` datetime DEFAULT NULL COMMENT '退款完成时间',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_refund_no` (`refund_no`),
  KEY `idx_order_id` (`order_id`),
  KEY `idx_payment_id` (`payment_id`),
  KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='退款记录表';
```

### 3.6 会员域 (member_db)

#### 3.6.1 会员等级配置表 (t_member_level)

```sql
CREATE TABLE `t_member_level` (
  `id` bigint NOT NULL COMMENT '等级ID',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `level` int NOT NULL COMMENT '等级序号',
  `name` varchar(50) NOT NULL COMMENT '等级名称',
  `icon` varchar(500) DEFAULT NULL COMMENT '等级图标',
  `background_image` varchar(500) DEFAULT NULL COMMENT '背景图',
  `min_amount` decimal(10,2) DEFAULT 0 COMMENT '升级最低消费金额',
  `min_points` int DEFAULT 0 COMMENT '升级最低积分',
  `discount` decimal(3,2) DEFAULT 1.00 COMMENT '折扣比例(0.88=88折)',
  `points_rate` decimal(3,2) DEFAULT 1.00 COMMENT '积分倍率',
  `benefits` text COMMENT '权益JSON',
  `rights` text COMMENT '特权JSON',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态: 0-禁用 1-正常',
  `sort` int DEFAULT 0 COMMENT '排序',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_merchant_level` (`merchant_id`, `level`),
  KEY `idx_merchant_id` (`merchant_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='会员等级配置表';
```

#### 3.6.2 用户会员表 (t_user_member)

```sql
CREATE TABLE `t_user_member` (
  `id` bigint NOT NULL COMMENT '会员ID',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `member_no` varchar(32) DEFAULT NULL COMMENT '会员编号',
  `level_id` bigint NOT NULL COMMENT '等级ID',
  `level_name` varchar(50) NOT NULL COMMENT '等级名称',
  `total_amount` decimal(10,2) NOT NULL DEFAULT 0 COMMENT '累计消费金额',
  `total_points` int NOT NULL DEFAULT 0 COMMENT '累计积分',
  `available_points` int NOT NULL DEFAULT 0 COMMENT '可用积分',
  `frozen_points` int NOT NULL DEFAULT 0 COMMENT '冻结积分',
  `balance` decimal(10,2) NOT NULL DEFAULT 0 COMMENT '储值余额',
  `frozen_balance` decimal(10,2) NOT NULL DEFAULT 0 COMMENT '冻结余额',
  `total_orders` int NOT NULL DEFAULT 0 COMMENT '订单数',
  `total_refund` decimal(10,2) DEFAULT 0 COMMENT '累计退款金额',
  `join_time` datetime NOT NULL COMMENT '入会时间',
  `level_up_time` datetime DEFAULT NULL COMMENT '最近升级时间',
  `last_consume_time` datetime DEFAULT NULL COMMENT '最近消费时间',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态: 0-禁用 1-正常',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_merchant_user` (`merchant_id`, `user_id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_member_no` (`member_no`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='用户会员表';
```

#### 3.6.3 积分记录表 (t_points_record_yyyyMM)

```sql
CREATE TABLE `t_points_record_yyyyMM` (
  `id` bigint NOT NULL COMMENT '记录ID',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `type` tinyint NOT NULL COMMENT '类型: 1-获取 2-消费 3-过期 4-调整 5-冻结 6-解冻',
  `points` int NOT NULL COMMENT '积分数量(正数为获取,负数为消费)',
  `balance` int NOT NULL COMMENT '变动后余额',
  `source` varchar(50) NOT NULL COMMENT '来源: ORDER/SIGN_IN/TASK/EXCHANGE/REFUND/ADMIN',
  `source_id` varchar(64) DEFAULT NULL COMMENT '来源ID',
  `order_no` varchar(64) DEFAULT NULL COMMENT '关联订单号',
  `description` varchar(200) DEFAULT NULL COMMENT '描述',
  `expire_time` datetime DEFAULT NULL COMMENT '过期时间',
  `operator` varchar(50) DEFAULT NULL COMMENT '操作人',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (`id`),
  KEY `idx_merchant_user` (`merchant_id`, `user_id`),
  KEY `idx_create_time` (`create_time`),
  KEY `idx_source` (`source`, `source_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='积分记录表';
```

### 3.7 营销域 (market_db)

#### 3.7.1 优惠券模板表 (t_coupon_template)

```sql
CREATE TABLE `t_coupon_template` (
  `id` bigint NOT NULL COMMENT '模板ID',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `name` varchar(100) NOT NULL COMMENT '优惠券名称',
  `coupon_type` tinyint NOT NULL COMMENT '类型: 1-满减 2-折扣 3-现金 4-免配送费',
  `discount_value` decimal(10,2) NOT NULL COMMENT '优惠值(金额/折扣比例)',
  `min_amount` decimal(10,2) DEFAULT 0 COMMENT '最低消费金额',
  `discount_limit` decimal(10,2) DEFAULT NULL COMMENT '折扣上限',
  `total_count` int NOT NULL COMMENT '发行总量',
  `received_count` int NOT NULL DEFAULT 0 COMMENT '已领取数量',
  `used_count` int NOT NULL DEFAULT 0 COMMENT '已使用数量',
  `valid_type` tinyint NOT NULL COMMENT '有效期类型: 1-固定时间 2-相对天数',
  `valid_start` datetime DEFAULT NULL COMMENT '有效期开始',
  `valid_end` datetime DEFAULT NULL COMMENT '有效期结束',
  `valid_days` int DEFAULT NULL COMMENT '有效天数(相对)',
  `receive_limit` int DEFAULT 1 COMMENT '每人限领数量',
  `apply_scope` tinyint NOT NULL DEFAULT 1 COMMENT '适用范围: 1-全场 2-指定分类 3-指定商品',
  `apply_ids` text COMMENT '适用ID列表JSON',
  `exclude_ids` text COMMENT '排除ID列表JSON',
  `use_scene` varchar(50) DEFAULT NULL COMMENT '使用场景: NEW_USER/BIRTHDAY/MEMBER',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态: 0-禁用 1-启用',
  `start_time` datetime DEFAULT NULL COMMENT '发放开始时间',
  `end_time` datetime DEFAULT NULL COMMENT '发放结束时间',
  `create_by` bigint DEFAULT NULL COMMENT '创建人',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `is_deleted` tinyint NOT NULL DEFAULT 0 COMMENT '逻辑删除: 0-未删除 1-已删除',
  PRIMARY KEY (`id`),
  KEY `idx_merchant_status` (`merchant_id`, `status`),
  KEY `idx_use_scene` (`use_scene`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='优惠券模板表';
```

#### 3.7.2 用户优惠券表 (t_user_coupon)

```sql
CREATE TABLE `t_user_coupon` (
  `id` bigint NOT NULL COMMENT '优惠券ID',
  `merchant_id` bigint NOT NULL COMMENT '商户ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `template_id` bigint NOT NULL COMMENT '模板ID',
  `coupon_no` varchar(64) NOT NULL COMMENT '优惠券编号',
  `coupon_name` varchar(100) NOT NULL COMMENT '优惠券名称',
  `coupon_type` tinyint NOT NULL COMMENT '类型',
  `discount_value` decimal(10,2) NOT NULL COMMENT '优惠值',
  `min_amount` decimal(10,2) DEFAULT 0 COMMENT '最低消费金额',
  `status` tinyint NOT NULL DEFAULT 0 COMMENT '状态: 0-未使用 1-已使用 2-已过期 3-已作废',
  `order_id` bigint DEFAULT NULL COMMENT '使用的订单ID',
  `order_no` varchar(64) DEFAULT NULL COMMENT '使用的订单号',
  `use_time` datetime DEFAULT NULL COMMENT '使用时间',
  `valid_start` datetime NOT NULL COMMENT '有效期开始',
  `valid_end` datetime NOT NULL COMMENT '有效期结束',
  `apply_scope` tinyint NOT NULL DEFAULT 1 COMMENT '适用范围',
  `apply_ids` text COMMENT '适用ID列表',
  `receive_source` varchar(50) DEFAULT 'RECEIVE' COMMENT '领取来源: RECEIVE/SEND/EXCHANGE',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_coupon_no` (`coupon_no`),
  KEY `idx_merchant_user` (`merchant_id`, `user_id`),
  KEY `idx_template_id` (`template_id`),
  KEY `idx_status_valid` (`status`, `valid_end`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='用户优惠券表';
```

---

## 4. 索引设计规范

### 4.1 索引设计原则

```
索引设计原则：

1. 主键索引
   - 所有表使用 bigint 类型主键
   - 使用雪花算法生成ID，保证有序性
   - 避免UUID作为主键（页分裂问题）

2. 唯一索引
   - 业务唯一字段：订单号、商品编号、优惠券编号
   - 复合唯一：商户ID + 业务编号
   - 防止重复数据

3. 组合索引
   - 遵循最左前缀原则
   - 高选择性字段在前
   - 常用查询条件组合
   - 单表索引数量不超过5个

4. 覆盖索引
   - 避免 SELECT *，使用覆盖索引
   - 统计查询使用覆盖索引
   - 减少回表查询

5. 索引维护
   - 定期分析索引使用率
   - 删除无用索引
   - 优化慢查询
   - 索引区分度 >= 0.1
```

### 4.2 核心索引设计

```sql
-- 订单表核心索引
-- 主查询：按商户+状态+时间查询
CREATE INDEX idx_order_merchant_status_time ON t_order(merchant_id, status, create_time);
-- 用户查询：按用户ID查询
CREATE INDEX idx_order_user_time ON t_order(user_id, create_time);
-- 支付流水查询
CREATE INDEX idx_order_pay_trade ON t_order(pay_trade_no);

-- 商品表索引
-- 分类查询
CREATE INDEX idx_product_category ON t_product(merchant_id, category_id, status);
-- 列表排序
CREATE INDEX idx_product_list ON t_product(merchant_id, status, sort, sales);
-- 推荐商品
CREATE INDEX idx_product_recommend ON t_product(merchant_id, is_recommend, status);

-- 用户优惠券索引
-- 可用优惠券查询
CREATE INDEX idx_coupon_available ON t_user_coupon(merchant_id, user_id, status, valid_end);

-- 积分记录索引
-- 积分查询
CREATE INDEX idx_points_query ON t_points_record(merchant_id, user_id, create_time);
```

### 4.3 索引监控SQL

```sql
-- 查看索引使用情况
SELECT
    TABLE_NAME,
    INDEX_NAME,
    CARDINALITY,
    SEQ_IN_INDEX
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = 'community_db'
ORDER BY TABLE_NAME, INDEX_NAME;

-- 查看未使用的索引
SELECT * FROM sys.schema_unused_indexes
WHERE object_schema = 'community_db';

-- 查看冗余索引
SELECT * FROM sys.schema_redundant_indexes
WHERE table_schema = 'community_db';
```

---

## 5. 数据字典

### 5.1 订单状态字典

| 状态值 | 状态名称 | 英文标识 | 说明 | 允许操作 |
|-------|---------|---------|------|---------|
| 0 | 待支付 | PENDING | 订单创建，等待支付 | 支付、取消 |
| 10 | 已支付 | PAID | 支付成功，等待接单 | 接单、拒单、取消 |
| 20 | 已接单 | ACCEPTED | 商户已接单 | 开始制作 |
| 30 | 制作中 | PREPARING | 商品准备中 | 完成制作 |
| 40 | 待取货 | READY | 准备完成，等待取货/配送 | 开始配送、确认取货 |
| 50 | 配送中 | DELIVERING | 配送员配送中 | 确认送达 |
| 60 | 已完成 | COMPLETED | 订单完成 | 评价、申请退款 |
| 70 | 已取消 | CANCELLED | 订单取消 | 无 |
| 80 | 退款中 | REFUNDING | 退款申请中 | 审核退款 |
| 90 | 已退款 | REFUNDED | 退款完成 | 无 |

### 5.2 支付状态字典

| 状态值 | 状态名称 | 英文标识 | 说明 |
|-------|---------|---------|------|
| 0 | 待支付 | PENDING | 等待支付 |
| 1 | 支付成功 | SUCCESS | 支付成功 |
| 2 | 支付失败 | FAILED | 支付失败 |
| 3 | 已关闭 | CLOSED | 订单关闭 |
| 4 | 退款中 | REFUNDING | 退款中 |
| 5 | 已退款 | REFUNDED | 退款完成 |

### 5.3 支付方式字典

| 方式值 | 方式名称 | 英文标识 | 说明 |
|-------|---------|---------|------|
| 1 | 微信支付 | WECHAT | 微信支付 |
| 2 | 支付宝 | ALIPAY | 支付宝 |
| 3 | 余额支付 | BALANCE | 用户余额 |
| 4 | 积分抵扣 | POINTS | 积分抵扣 |

### 5.4 订单类型字典

| 类型值 | 类型名称 | 英文标识 | 适用业态 | 说明 |
|-------|---------|---------|---------|------|
| 1 | 外卖订单 | DELIVERY | 餐饮 | 配送到家 |
| 2 | 堂食订单 | DINE_IN | 餐饮 | 到店堂食 |
| 3 | 自提订单 | PICKUP | 餐饮/零售 | 到店自取 |
| 4 | 快递订单 | SHIPPING | 服饰/零售 | 快递配送 |

### 5.5 商品状态字典

| 状态值 | 状态名称 | 英文标识 | 说明 |
|-------|---------|---------|------|
| 0 | 已下架 | OFF_SHELF | 商户手动下架 |
| 1 | 已上架 | ON_SHELF | 正常销售 |
| 2 | 已售罄 | SOLD_OUT | 库存为0 |
| 3 | 已过期 | EXPIRED | 超过销售时间 |

### 5.6 业态类型字典

| 类型值 | 类型名称 | 英文标识 | 说明 |
|-------|---------|---------|------|
| 1 | 餐饮 | RESTAURANT | 餐饮业态 |
| 2 | 服饰 | FASHION | 服饰业态 |
| 3 | 综合零售 | RETAIL | 综合零售业态 |

### 5.7 优惠券类型字典

| 类型值 | 类型名称 | 英文标识 | 说明 |
|-------|---------|---------|------|
| 1 | 满减券 | DISCOUNT | 满X元减Y元 |
| 2 | 折扣券 | PERCENT | 打折券 |
| 3 | 现金券 | CASH | 无门槛现金券 |
| 4 | 免配送费券 | FREE_DELIVERY | 免配送费 |

### 5.8 优惠券状态字典

| 状态值 | 状态名称 | 英文标识 | 说明 |
|-------|---------|---------|------|
| 0 | 未使用 | UNUSED | 可使用 |
| 1 | 已使用 | USED | 已使用 |
| 2 | 已过期 | EXPIRED | 已过期 |
| 3 | 已作废 | INVALID | 已作废 |

---

## 6. 数据迁移策略

### 6.1 迁移脚本命名规范

```
命名规则: V{版本号}__{功能描述}.sql

示例:
V1.0.0__init_database.sql           # 数据库初始化
V1.0.1__add_order_table.sql         # 新增订单表
V1.0.2__add_member_level.sql        # 新增会员等级
V1.1.0__add_product_video.sql       # 商品表添加视频字段
V1.2.0__add_coupon_template.sql     # 优惠券模板表
```

### 6.2 迁移脚本模板

```sql
-- ===========================================
-- 脚本编号: V1.0.1__add_order_table.sql
-- 脚本描述: 创建订单相关表
-- 创建时间: 2026-04-01
-- 创建人: 开发团队
-- 执行说明: 初始化创建，无依赖
-- ===========================================

-- 创建订单主表
CREATE TABLE IF NOT EXISTS `t_order` (
  -- 字段定义...
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='订单主表';

-- 创建订单商品表
CREATE TABLE IF NOT EXISTS `t_order_item` (
  -- 字段定义...
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='订单商品表';

-- 创建索引
CREATE INDEX idx_order_merchant_status ON t_order(merchant_id, status);

-- 回滚脚本
-- DROP TABLE IF EXISTS `t_order`;
-- DROP TABLE IF EXISTS `t_order_item`;
```

### 6.3 Flyway配置

```yaml
# application.yml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
    baseline-version: 0
    validate-on-migrate: true
    out-of-order: false
    table: flyway_schema_history
```

---

## 7. 数据库运维规范

### 7.1 数据库连接规范

```java
// 禁止使用 root 账号连接数据库
// 应用账号命名规则: app_{数据库名}
// 示例: app_community, app_order

// 账号权限配置
GRANT SELECT, INSERT, UPDATE, DELETE ON community_db.* TO 'app_community'@'%';
GRANT SELECT ON community_db.* TO 'app_readonly'@'%';
```

### 7.2 SQL开发规范

```
SQL开发规范：

1. 禁止事项
   - 禁止使用 SELECT *
   - 禁止在 WHERE 子句中对字段进行函数操作
   - 禁止使用子查询（相关子查询）
   - 禁止大表做全表扫描
   - 禁止在事务中进行远程调用

2. 必须事项
   - 必须使用预编译语句
   - 批量操作必须使用 batch
   - 大批量操作必须分批执行
   - 复杂查询必须审核执行计划
   - 敏感数据必须加密存储

3. 建议事项
   - 使用覆盖索引查询
   - 避免使用 != 或 <> 操作符
   - 避免使用 OR 连接条件
   - 合理使用 LIMIT
   - 使用 EXPLAIN 分析查询
```

### 7.3 数据备份规范

```
备份策略：

1. 全量备份
   - 时间: 每日凌晨2:00
   - 工具: xtrabackup / mysqldump
   - 保留: 7天
   - 存储: 异地OSS

2. 增量备份
   - 时间: 每4小时
   - 工具: binlog
   - 保留: 3天

3. 备份验证
   - 每周进行一次恢复演练
   - 记录备份文件大小和校验和

4. 备份监控
   - 备份任务失败告警
   - 备份空间不足告警
   - 备份超时告警
```

---

## 附录

### 附录A：表命名规范

| 前缀 | 说明 | 示例 |
|------|------|------|
| t_ | 业务数据表 | t_order, t_product |
| tmp_ | 临时表 | tmp_import_data |
| log_ | 日志表 | log_operation |
| dict_ | 数据字典表 | dict_order_status |
| rel_ | 关联关系表 | rel_user_role |

### 附录B：字段命名规范

| 后缀 | 说明 | 示例 |
|------|------|------|
| _id | 外键ID | user_id, merchant_id |
| _no | 业务编号 | order_no, product_no |
| _time | 时间 | create_time, pay_time |
| _date | 日期 | birth_date |
| _count | 数量 | product_count |
| _amount | 金额 | pay_amount |
| _rate | 比率 | points_rate |
| _status | 状态 | order_status |
| _type | 类型 | order_type |
| _url | URL地址 | image_url |
| _json | JSON数据 | specs_json |

### 附录C：文档修订记录

| 版本 | 日期 | 修订人 | 修订内容 |
|------|------|--------|---------|
| v1.0 | 2026-04-01 | 开发团队 | 初始版本 |

---

> **文档结束**
