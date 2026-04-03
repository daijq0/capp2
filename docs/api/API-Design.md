# 社区商户自定义APP平台 — API接口设计文档

> **版本**: v1.0
> **日期**: 2026-04-01
> **文档状态**: 正式发布
> **编制依据**: RequirementsDocument.md、design.md

---

## 目录

- [1. API设计规范](#1-api设计规范)
- [2. 用户端API接口](#2-用户端api接口)
- [3. 商户端API接口](#3-商户端api接口)
- [4. 公共API接口](#4-公共api接口)
- [5. 接口安全设计](#5-接口安全设计)
- [6. 错误码定义](#6-错误码定义)

---

## 1. API设计规范

### 1.1 RESTful API规范

```
API设计原则：

1. 资源命名
   - 使用名词复数形式：/products, /orders, /users
   - 层级关系：/merchants/{id}/products
   - 避免动词：正确 /orders  错误 /getOrders

2. HTTP方法语义
   ┌────────────┬─────────────────────────────────────────────────────┐
   │ HTTP方法    │ 说明                                                 │
   ├────────────┼─────────────────────────────────────────────────────┤
   │ GET        │ 获取资源（幂等、安全）                                 │
   │ POST       │ 创建资源（非幂等）                                     │
   │ PUT        │ 全量更新资源（幂等）                                   │
   │ PATCH      │ 部分更新资源（幂等）                                   │
   │ DELETE     │ 删除资源（幂等）                                       │
   └────────────┴─────────────────────────────────────────────────────┘

3. 版本管理
   - URL版本：/api/v1/products
   - Header版本：Accept: application/vnd.api.v1+json

4. 命名规范
   - 路径：小写、连字符分隔：/user-addresses
   - 参数：驼峰命名：userId, orderId
   - 响应字段：驼峰命名：createTime, totalPrice
```

### 1.2 统一请求格式

#### 请求头

```
Content-Type: application/json
Accept: application/json
Authorization: Bearer {accessToken}
X-Request-Id: {traceId}
X-Client-Type: APP/WEB/MINI_PROGRAM
X-Client-Version: 1.0.0
X-Device-Id: {deviceId}
```

#### 分页请求参数

```
┌─────────────┬──────────┬──────────────────────────────────────────┐
│ 参数名       │ 类型      │ 说明                                      │
├─────────────┼──────────┼──────────────────────────────────────────┤
│ pageNum     │ int      │ 页码，从1开始，默认1                        │
│ pageSize    │ int      │ 每页条数，默认20，最大100                    │
│ orderBy     │ string   │ 排序字段                                   │
│ orderType   │ string   │ 排序方式：ASC/DESC                         │
└─────────────┴──────────┴──────────────────────────────────────────┘
```

### 1.3 统一响应格式

#### 成功响应

```json
{
  "code": 0,
  "message": "success",
  "data": {
    // 业务数据
  },
  "traceId": "a1b2c3d4e5f6",
  "timestamp": 1711929600000
}
```

#### 分页响应

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [...],
    "total": 100,
    "pageNum": 1,
    "pageSize": 20,
    "pages": 5
  },
  "traceId": "a1b2c3d4e5f6",
  "timestamp": 1711929600000
}
```

#### 错误响应

```json
{
  "code": 40001,
  "message": "参数错误",
  "data": null,
  "errors": [
    {
      "field": "phone",
      "message": "手机号格式不正确"
    }
  ],
  "traceId": "a1b2c3d4e5f6",
  "timestamp": 1711929600000
}
```

---

## 2. 用户端API接口

### 2.1 认证模块

#### 2.1.1 发送短信验证码

```
POST /api/v1/auth/sms/send

描述：发送短信验证码
限流：同一手机号60秒内只能发送1次

请求参数：
{
  "phone": "13800138000",
  "type": "LOGIN",     // LOGIN-登录 REGISTER-注册 RESET_PASSWORD-重置密码
  "captchaId": "xxx",  // 图形验证码ID（可选，风控触发时必填）
  "captchaCode": "1234" // 图形验证码（可选）
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "expireTime": 300  // 验证码有效期（秒）
  }
}
```

#### 2.1.2 手机号登录

```
POST /api/v1/auth/login/sms

描述：手机号+验证码登录
限流：同一IP每分钟最多5次

请求参数：
{
  "phone": "13800138000",
  "code": "123456",
  "inviteCode": "ABC123"  // 邀请码（可选）
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 7200,
    "userInfo": {
      "userId": 10001,
      "phone": "138****8000",
      "nickname": "用户昵称",
      "avatar": "https://...",
      "isNewUser": false
    }
  }
}
```

#### 2.1.3 密码登录

```
POST /api/v1/auth/login/password

描述：账号密码登录
限流：同一账号连续错误5次锁定30分钟

请求参数：
{
  "account": "13800138000",  // 手机号或邮箱
  "password": "password123",
  "captchaId": "xxx",        // 图形验证码ID
  "captchaCode": "1234"      // 图形验证码
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 7200,
    "userInfo": {
      "userId": 10001,
      "phone": "138****8000",
      "nickname": "用户昵称",
      "avatar": "https://..."
    }
  }
}
```

#### 2.1.4 微信登录

```
POST /api/v1/auth/wechat/login

描述：微信授权登录

请求参数：
{
  "code": "微信授权code",
  "inviteCode": "ABC123"  // 邀请码（可选）
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 7200,
    "userInfo": {
      "userId": 10001,
      "phone": "138****8000",
      "nickname": "用户昵称",
      "avatar": "https://..."
    },
    "isNewUser": true,
    "needBindPhone": true  // 是否需要绑定手机号
  }
}
```

#### 2.1.5 绑定手机号

```
POST /api/v1/auth/bind-phone

描述：绑定手机号（第三方登录后）

请求参数：
{
  "phone": "13800138000",
  "code": "123456"
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 7200
  }
}
```

#### 2.1.6 刷新Token

```
POST /api/v1/auth/token/refresh

描述：使用refreshToken刷新accessToken

请求参数：
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 7200
  }
}
```

#### 2.1.7 登出

```
POST /api/v1/auth/logout

描述：用户登出

请求参数：无

响应：
{
  "code": 0,
  "message": "success"
}
```

### 2.2 用户模块

#### 2.2.1 获取用户信息

```
GET /api/v1/users/me

描述：获取当前登录用户信息

请求参数：无

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "userId": 10001,
    "userNo": "U202604010001",
    "phone": "138****8000",
    "nickname": "用户昵称",
    "avatar": "https://...",
    "gender": 1,
    "birthday": "1990-01-01",
    "email": "user@example.com",
    "registerTime": "2026-04-01 10:00:00",
    "memberInfo": {
      "levelId": 2,
      "levelName": "银卡会员",
      "levelIcon": "https://...",
      "totalPoints": 1000,
      "availablePoints": 800,
      "balance": 100.00
    }
  }
}
```

#### 2.2.2 更新用户信息

```
PUT /api/v1/users/me

描述：更新用户信息

请求参数：
{
  "nickname": "新昵称",
  "avatar": "https://...",
  "gender": 1,
  "birthday": "1990-01-01",
  "email": "user@example.com"
}

响应：
{
  "code": 0,
  "message": "success"
}
```

#### 2.2.3 获取收货地址列表

```
GET /api/v1/users/addresses

描述：获取用户收货地址列表

请求参数：无

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "consignee": "张三",
        "phone": "138****8000",
        "province": "北京市",
        "city": "北京市",
        "district": "朝阳区",
        "address": "某某街道某某小区",
        "longitude": 116.4074,
        "latitude": 39.9042,
        "tag": "家",
        "isDefault": true
      }
    ],
    "total": 1
  }
}
```

#### 2.2.4 添加收货地址

```
POST /api/v1/users/addresses

描述：添加收货地址

请求参数：
{
  "consignee": "张三",
  "phone": "13800138000",
  "provinceCode": "110000",
  "province": "北京市",
  "cityCode": "110100",
  "city": "北京市",
  "districtCode": "110105",
  "district": "朝阳区",
  "address": "某某街道某某小区",
  "longitude": 116.4074,
  "latitude": 39.9042,
  "tag": "家",
  "isDefault": true
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 1
  }
}
```

#### 2.2.5 更新收货地址

```
PUT /api/v1/users/addresses/{id}

描述：更新收货地址

请求参数：
{
  "consignee": "张三",
  "phone": "13800138000",
  "provinceCode": "110000",
  "province": "北京市",
  "cityCode": "110100",
  "city": "北京市",
  "districtCode": "110105",
  "district": "朝阳区",
  "address": "某某街道某某小区",
  "longitude": 116.4074,
  "latitude": 39.9042,
  "tag": "家",
  "isDefault": true
}

响应：
{
  "code": 0,
  "message": "success"
}
```

#### 2.2.6 删除收货地址

```
DELETE /api/v1/users/addresses/{id}

描述：删除收货地址

请求参数：无

响应：
{
  "code": 0,
  "message": "success"
}
```

### 2.3 商品模块

#### 2.3.1 获取商户信息

```
GET /api/v1/merchants/{merchantId}

描述：获取商户详情

请求参数：无

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 1,
    "name": "鑫鑫餐馆",
    "logo": "https://...",
    "coverImage": "https://...",
    "description": "营业中",
    "businessType": "RESTAURANT",
    "address": "北京市朝阳区某某街道",
    "longitude": 116.4074,
    "latitude": 39.9042,
    "distance": 500,  // 距离（米）
    "businessHours": "10:00-22:00",
    "isOpen": true,
    "deliveryInfo": {
      "deliveryFee": 3.00,
      "minAmount": 20.00,
      "deliveryRadius": 3000,
      "estimatedTime": 30  // 预计送达时间（分钟）
    },
    "rating": 4.8,
    "reviewCount": 128,
    "saleCount": 5000,
    "notice": "今日特惠菜品已上线..."
  }
}
```

#### 2.3.2 获取商品分类列表

```
GET /api/v1/categories

描述：获取商品分类列表

请求参数：
- merchantId: 商户ID（必填）
- parentId: 父分类ID（可选）

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "name": "热销推荐",
        "icon": "https://...",
        "sort": 0
      },
      {
        "id": 2,
        "name": "主食",
        "icon": "https://...",
        "sort": 1,
        "children": [
          {
            "id": 21,
            "name": "米饭类",
            "parentId": 2
          }
        ]
      }
    ]
  }
}
```

#### 2.3.3 获取商品列表

```
GET /api/v1/products

描述：获取商品列表

请求参数：
- merchantId: 商户ID（必填）
- categoryId: 分类ID（可选）
- keyword: 搜索关键词（可选）
- minPrice: 最低价格（可选）
- maxPrice: 最高价格（可选）
- sort: 排序字段（sales/price/createdAt）
- order: 排序方式（asc/desc）
- pageNum: 页码
- pageSize: 每页条数

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "productNo": "P202604010001",
        "name": "秘制红烧肉",
        "subTitle": "软糯入味",
        "mainImage": "https://...",
        "price": 28.00,
        "originalPrice": 35.00,
        "memberPrice": 26.00,
        "sales": 328,
        "status": 1,
        "isRecommend": true,
        "isNew": false,
        "isHot": true,
        "tags": ["招牌", "热销"],
        "availableStock": 100
      }
    ],
    "total": 100,
    "pageNum": 1,
    "pageSize": 20,
    "pages": 5
  }
}
```

#### 2.3.4 获取商品详情

```
GET /api/v1/products/{id}

描述：获取商品详情

请求参数：无

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 1,
    "productNo": "P202604010001",
    "name": "秘制红烧肉",
    "subTitle": "软糯入味",
    "description": "精选五花肉...",
    "mainImage": "https://...",
    "images": [
      "https://...",
      "https://..."
    ],
    "video": "https://...",
    "price": 28.00,
    "originalPrice": 35.00,
    "memberPrice": 26.00,
    "sales": 328,
    "virtualSales": 500,
    "status": 1,
    "isRecommend": true,
    "isNew": false,
    "isHot": true,
    "tags": ["招牌", "热销"],
    "availableStock": 100,
    "unit": "份",
    "weight": 0.5,
    "detailContent": "<p>图文详情...</p>",
    "specs": [
      {
        "id": 1,
        "name": "份量",
        "values": [
          {"id": 1, "value": "小份", "price": 25.00},
          {"id": 2, "value": "中份", "price": 28.00},
          {"id": 3, "value": "大份", "price": 35.00}
        ]
      },
      {
        "id": 2,
        "name": "口味",
        "values": [
          {"id": 4, "value": "微辣"},
          {"id": 5, "value": "中辣"},
          {"id": 6, "value": "特辣"}
        ]
      }
    ],
    "addItems": [
      {
        "id": 1,
        "name": "加蛋",
        "price": 3.00
      },
      {
        "id": 2,
        "name": "加芝士",
        "price": 5.00
      }
    ],
    "skus": [
      {
        "id": 1,
        "skuNo": "SKU001",
        "specs": [
          {"specId": 1, "specName": "份量", "valueId": 2, "value": "中份"},
          {"specId": 2, "specName": "口味", "valueId": 4, "value": "微辣"}
        ],
        "price": 28.00,
        "stock": 50,
        "image": "https://..."
      }
    ],
    "reviews": {
      "total": 128,
      "goodRate": 95.0,
      "list": [
        {
          "id": 1,
          "userId": 100,
          "userName": "用***",
          "avatar": "https://...",
          "rating": 5,
          "content": "味道很赞！",
          "images": ["https://..."],
          "createTime": "2026-03-30 12:00:00",
          "merchantReply": "感谢好评..."
        }
      ]
    }
  }
}
```

#### 2.3.5 商品搜索

```
GET /api/v1/search

描述：商品搜索

请求参数：
- keyword: 搜索关键词
- merchantId: 商户ID（可选）
- filters: 筛选条件JSON（可选）
- sort: 排序字段
- order: 排序方式
- pageNum: 页码
- pageSize: 每页条数

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "keyword": "红烧肉",
    "list": [...],
    "total": 50,
    "suggestions": ["红烧排骨", "红烧茄子"],
    "hotKeywords": ["红烧肉", "宫保鸡丁", "鱼香肉丝"]
  }
}
```

#### 2.3.6 搜索联想

```
GET /api/v1/search/suggest

描述：搜索联想词

请求参数：
- keyword: 搜索关键词

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {"keyword": "红烧肉", "count": 100},
      {"keyword": "红烧排骨", "count": 50}
    ]
  }
}
```

### 2.4 购物车模块

#### 2.4.1 获取购物车

```
GET /api/v1/cart

描述：获取购物车信息

请求参数：
- merchantId: 商户ID（可选，多商户场景）

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "merchantId": 1,
    "merchantName": "鑫鑫餐馆",
    "items": [
      {
        "id": 1,
        "productId": 1,
        "skuId": 1,
        "productName": "秘制红烧肉",
        "productImage": "https://...",
        "skuSpecs": "中份/微辣",
        "price": 28.00,
        "quantity": 2,
        "amount": 56.00,
        "addItems": [
          {"id": 1, "name": "加蛋", "price": 3.00, "quantity": 1}
        ],
        "remark": "多放葱花",
        "stock": 50,
        "status": 1
      }
    ],
    "invalidItems": [...],  // 失效商品
    "productAmount": 112.00,
    "discountAmount": 10.00,
    "deliveryFee": 3.00,
    "packageFee": 2.00,
    "totalAmount": 107.00,
    "couponRecommend": {
      "couponId": 1,
      "couponName": "满100减10",
      "discountAmount": 10.00
    }
  }
}
```

#### 2.4.2 添加商品到购物车

```
POST /api/v1/cart/items

描述：添加商品到购物车

请求参数：
{
  "merchantId": 1,
  "productId": 1,
  "skuId": 1,
  "quantity": 1,
  "addItems": [
    {"id": 1, "quantity": 1}
  ],
  "remark": "多放葱花"
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "cartItemId": 1,
    "quantity": 1
  }
}
```

#### 2.4.3 更新购物车商品

```
PUT /api/v1/cart/items/{id}

描述：更新购物车商品数量或规格

请求参数：
{
  "quantity": 2,
  "skuId": 2,  // 更换规格
  "addItems": [...],
  "remark": "多放葱花"
}

响应：
{
  "code": 0,
  "message": "success"
}
```

#### 2.4.4 删除购物车商品

```
DELETE /api/v1/cart/items

描述：删除购物车商品（支持批量）

请求参数：
{
  "ids": [1, 2, 3]
}

响应：
{
  "code": 0,
  "message": "success"
}
```

#### 2.4.5 清空购物车

```
DELETE /api/v1/cart/clear

描述：清空购物车

请求参数：
- merchantId: 商户ID（可选）

响应：
{
  "code": 0,
  "message": "success"
}
```

### 2.5 订单模块

#### 2.5.1 订单预计算

```
POST /api/v1/orders/pre-calculate

描述：订单金额预计算（下单前调用）

请求参数：
{
  "merchantId": 1,
  "storeId": 1,
  "items": [
    {
      "productId": 1,
      "skuId": 1,
      "quantity": 2,
      "addItems": [{"id": 1, "quantity": 1}],
      "remark": "多放葱花"
    }
  ],
  "addressId": 1,
  "deliveryType": "DELIVERY",
  "couponId": 1,
  "usePoints": 100
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "productAmount": 56.00,
    "discountAmount": 5.60,
    "deliveryFee": 3.00,
    "packageFee": 2.00,
    "couponDiscount": 10.00,
    "pointsDiscount": 1.00,
    "totalAmount": 44.40,
    "payAmount": 44.40,
    "availableCoupons": [
      {
        "couponId": 1,
        "couponName": "满100减10",
        "discountAmount": 10.00,
        "isOptimal": true
      }
    ],
    "pointsMaxDiscount": 2.00,
    "pointsMaxUse": 200
  }
}
```

#### 2.5.2 创建订单

```
POST /api/v1/orders

描述：创建订单
限流：同一用户每分钟最多10次

请求参数：
{
  "merchantId": 1,
  "storeId": 1,
  "orderType": "DELIVERY",
  "deliveryType": "DELIVERY",
  "items": [
    {
      "productId": 1,
      "skuId": 1,
      "quantity": 2,
      "addItems": [{"id": 1, "quantity": 1}],
      "remark": "多放葱花"
    }
  ],
  "addressId": 1,
  "deliveryTime": "2026-04-01 12:30:00",
  "couponId": 1,
  "usePoints": 100,
  "remark": "备注信息",
  "tablewareCount": 2,
  "invoice": {
    "type": 1,
    "title": "个人",
    "taxNo": ""
  },
  "idempotencyKey": "unique_key_xxx"  // 幂等键
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "orderId": 1,
    "orderNo": "O202604010001",
    "payAmount": 44.40,
    "expireTime": "2026-04-01 10:15:00",  // 支付过期时间
    "paymentInfo": {
      "paymentId": 1,
      "paymentNo": "P202604010001"
    }
  }
}
```

#### 2.5.3 获取订单列表

```
GET /api/v1/orders

描述：获取订单列表

请求参数：
- status: 订单状态（可选，多个逗号分隔）
- orderType: 订单类型（可选）
- startDate: 开始日期（可选）
- endDate: 结束日期（可选）
- pageNum: 页码
- pageSize: 每页条数

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "orderNo": "O202604010001",
        "orderType": 1,
        "orderTypeName": "外卖",
        "status": 10,
        "statusName": "已支付",
        "merchantId": 1,
        "merchantName": "鑫鑫餐馆",
        "merchantLogo": "https://...",
        "productCount": 3,
        "productAmount": 56.00,
        "totalAmount": 51.00,
        "payAmount": 51.00,
        "payType": 1,
        "payTypeName": "微信支付",
        "products": [
          {
            "productName": "秘制红烧肉",
            "productImage": "https://...",
            "skuSpecs": "中份/微辣",
            "quantity": 2,
            "price": 28.00
          }
        ],
        "consignee": "张三",
        "phone": "138****8000",
        "address": "北京市朝阳区某某街道",
        "createTime": "2026-04-01 10:00:00"
      }
    ],
    "total": 50,
    "pageNum": 1,
    "pageSize": 20,
    "pages": 3
  }
}
```

#### 2.5.4 获取订单详情

```
GET /api/v1/orders/{orderNo}

描述：获取订单详情

请求参数：无

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 1,
    "orderNo": "O202604010001",
    "orderType": 1,
    "orderTypeName": "外卖",
    "status": 50,
    "statusName": "配送中",
    "merchantId": 1,
    "merchantName": "鑫鑫餐馆",
    "merchantLogo": "https://...",
    "merchantPhone": "13800138000",
    "storeAddress": "北京市朝阳区某某街道",
    "productCount": 3,
    "products": [
      {
        "productId": 1,
        "productName": "秘制红烧肉",
        "productImage": "https://...",
        "skuSpecs": "中份/微辣",
        "quantity": 2,
        "price": 28.00,
        "amount": 56.00,
        "addItems": [
          {"name": "加蛋", "price": 3.00, "quantity": 1}
        ],
        "remark": "多放葱花"
      }
    ],
    "productAmount": 56.00,
    "discountAmount": 5.00,
    "deliveryFee": 3.00,
    "packageFee": 2.00,
    "totalAmount": 56.00,
    "couponDiscount": 5.00,
    "pointsDiscount": 0,
    "payAmount": 51.00,
    "payType": 1,
    "payTypeName": "微信支付",
    "payTime": "2026-04-01 10:01:00",
    "consignee": "张三",
    "phone": "13800138000",
    "province": "北京市",
    "city": "北京市",
    "district": "朝阳区",
    "address": "某某街道某某小区",
    "longitude": 116.4074,
    "latitude": 39.9042,
    "remark": "备注信息",
    "deliveryTime": "2026-04-01 10:30:00",
    "deliveryInfo": {
      "riderName": "王师傅",
      "riderPhone": "139****5678",
      "estimatedTime": 15,  // 预计剩余分钟
      "distance": 1.5  // 距离（公里）
    },
    "pickupCode": "A001",
    "statusTimeline": [
      {"status": 0, "statusName": "待支付", "time": "10:00"},
      {"status": 10, "statusName": "已支付", "time": "10:01"},
      {"status": 20, "statusName": "已接单", "time": "10:02"},
      {"status": 30, "statusName": "制作中", "time": "10:05"},
      {"status": 40, "statusName": "待取货", "time": "10:20"},
      {"status": 50, "statusName": "配送中", "time": "10:22"}
    ],
    "isEvaluated": false,
    "canCancel": false,
    "canRefund": true,
    "canReorder": true,
    "createTime": "2026-04-01 10:00:00"
  }
}
```

#### 2.5.5 取消订单

```
POST /api/v1/orders/{orderNo}/cancel

描述：取消订单

请求参数：
{
  "reasonId": 1,  // 取消原因ID
  "reason": "不想买了"  // 取消原因
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "refundAmount": 51.00,  // 退款金额
    "refundType": "ORIGINAL"  // 退款方式: ORIGINAL-原路退回
  }
}
```

#### 2.5.6 确认收货

```
POST /api/v1/orders/{orderNo}/confirm

描述：确认收货

请求参数：无

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "pointsEarned": 51,  // 获得积分
    "canEvaluate": true
  }
}
```

#### 2.5.7 申请退款

```
POST /api/v1/orders/{orderNo}/refund

描述：申请退款

请求参数：
{
  "refundType": 1,  // 1-仅退款 2-退货退款
  "reasonId": 1,
  "reason": "商品质量问题",
  "amount": 50.00,  // 退款金额
  "items": [  // 退款的商品（部分退款）
    {
      "orderItemId": 1,
      "quantity": 1
    }
  ],
  "images": ["https://..."],  // 凭证图片
  "description": "描述"
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "refundId": 1,
    "refundNo": "R202604010001"
  }
}
```

#### 2.5.8 再来一单

```
POST /api/v1/orders/{orderNo}/reorder

描述：再来一单（将订单商品加入购物车）

请求参数：无

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "addedItems": 3,
    "failedItems": [
      {
        "productName": "已下架商品",
        "reason": "商品已下架"
      }
    ]
  }
}
```

### 2.6 支付模块

#### 2.6.1 预支付

```
POST /api/v1/payments/prepay

描述：获取支付参数

请求参数：
{
  "orderId": 1,
  "payType": 1  // 1-微信 2-支付宝 3-余额
}

响应（微信支付）：
{
  "code": 0,
  "message": "success",
  "data": {
    "paymentId": 1,
    "paymentNo": "P202604010001",
    "payType": 1,
    "payAmount": 51.00,
    "expireTime": "2026-04-01 10:15:00",
    "payParams": {
      "appId": "wx1234567890",
      "partnerId": "1234567890",
      "prepayId": "wx20260401...",
      "package": "Sign=WXPay",
      "nonceStr": "xxx",
      "timeStamp": "1711929600",
      "sign": "xxx"
    }
  }
}

响应（支付宝）：
{
  "code": 0,
  "message": "success",
  "data": {
    "paymentId": 1,
    "paymentNo": "P202604010001",
    "payType": 2,
    "payAmount": 51.00,
    "expireTime": "2026-04-01 10:15:00",
    "payParams": {
      "orderStr": "alipay_sdk=xxx..."
    }
  }
}
```

#### 2.6.2 查询支付状态

```
GET /api/v1/payments/{paymentNo}/status

描述：查询支付状态

请求参数：无

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "paymentNo": "P202604010001",
    "status": 1,
    "statusName": "支付成功",
    "payAmount": 51.00,
    "payTime": "2026-04-01 10:01:00",
    "orderNo": "O202604010001"
  }
}
```

### 2.7 会员模块

#### 2.7.1 获取会员信息

```
GET /api/v1/member/info

描述：获取会员信息

请求参数：
- merchantId: 商户ID

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "memberNo": "M202604010001",
    "levelId": 2,
    "levelName": "银卡会员",
    "levelIcon": "https://...",
    "totalAmount": 1500.00,
    "totalPoints": 1500,
    "availablePoints": 1200,
    "balance": 100.00,
    "totalOrders": 50,
    "nextLevel": {
      "levelId": 3,
      "levelName": "金卡会员",
      "needAmount": 500.00,
      "progress": 75.0
    },
    "benefits": [
      {"name": "95折优惠", "icon": "https://..."},
      {"name": "积分1.5倍", "icon": "https://..."}
    ]
  }
}
```

#### 2.7.2 获取积分记录

```
GET /api/v1/member/points/records

描述：获取积分记录

请求参数：
- merchantId: 商户ID
- type: 类型（可选）
- pageNum: 页码
- pageSize: 每页条数

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "type": 1,
        "typeName": "获取",
        "points": 100,
        "balance": 1200,
        "source": "ORDER",
        "sourceName": "消费获取",
        "description": "订单O202604010001消费获取",
        "createTime": "2026-04-01 10:30:00"
      }
    ],
    "total": 100
  }
}
```

#### 2.7.3 获取优惠券列表

```
GET /api/v1/member/coupons

描述：获取用户优惠券列表

请求参数：
- merchantId: 商户ID
- status: 状态（0-未使用 1-已使用 2-已过期）
- pageNum: 页码
- pageSize: 每页条数

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "couponNo": "C202604010001",
        "couponName": "满100减10",
        "couponType": 1,
        "discountValue": 10.00,
        "minAmount": 100.00,
        "validStart": "2026-04-01",
        "validEnd": "2026-04-30",
        "status": 0,
        "applyScope": 1,
        "applyScopeName": "全场通用"
      }
    ],
    "total": 5,
    "availableCount": 3,
    "usedCount": 1,
    "expiredCount": 1
  }
}
```

---

## 3. 商户端API接口

### 3.1 仪表盘模块

#### 3.1.1 今日数据概览

```
GET /api/v1/merchant/dashboard/today

描述：获取今日经营数据

请求参数：
- storeId: 门店ID（可选）

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "gmv": 3580.00,          // 营业额
    "gmvGrowth": 12.5,       // 环比增长%
    "orderCount": 86,        // 订单数
    "orderGrowth": 8.2,
    "avgPrice": 41.6,        // 客单价
    "newCustomers": 12,      // 新客数
    "refundCount": 2,        // 退款数
    "refundAmount": 68.00,   // 退款金额
    "byChannel": [           // 分渠道数据
      {"channel": "外卖", "gmv": 2000.00, "count": 50},
      {"channel": "堂食", "gmv": 1000.00, "count": 20},
      {"channel": "自提", "gmv": 580.00, "count": 16}
    ]
  }
}
```

#### 3.1.2 待办事项

```
GET /api/v1/merchant/dashboard/todos

描述：获取待办事项数量

请求参数：
- storeId: 门店ID（可选）

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "pendingOrders": 3,      // 待接单
    "pendingDelivery": 5,    // 待配送
    "pendingPickup": 2,      // 待自提
    "pendingRefund": 1,      // 待退款
    "badReviews": 1,         // 差评
    "lowStock": 5,           // 库存预警
    "total": 17              // 总计
  }
}
```

#### 3.1.3 营业趋势

```
GET /api/v1/merchant/dashboard/trend

描述：获取营业趋势数据

请求参数：
- type: 类型（day-今日 week-近7天 month-近30天）
- storeId: 门店ID（可选）
- startDate: 开始日期（可选）
- endDate: 结束日期（可选）

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "chartData": [
      {"date": "2026-03-25", "gmv": 2800.00, "orderCount": 70},
      {"date": "2026-03-26", "gmv": 3200.00, "orderCount": 80},
      {"date": "2026-03-27", "gmv": 3580.00, "orderCount": 86}
    ],
    "summary": {
      "totalGmv": 9580.00,
      "avgGmv": 3193.33,
      "totalOrders": 236,
      "avgOrders": 78.67
    }
  }
}
```

#### 3.1.4 商品排行

```
GET /api/v1/merchant/dashboard/ranking

描述：获取商品排行榜

请求参数：
- type: 排序类型（sales-销量 amount-金额）
- storeId: 门店ID（可选）
- limit: 数量（默认10）

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "rank": 1,
        "productId": 1,
        "productName": "秘制红烧肉",
        "productImage": "https://...",
        "sales": 50,
        "amount": 1400.00
      }
    ]
  }
}
```

### 3.2 订单管理模块

#### 3.2.1 订单列表

```
GET /api/v1/merchant/orders

描述：获取订单列表

请求参数：
- status: 订单状态（多个逗号分隔）
- orderNo: 订单号
- phone: 手机号
- orderType: 订单类型
- startDate: 开始日期
- endDate: 结束日期
- storeId: 门店ID
- pageNum: 页码
- pageSize: 每页条数

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "orderNo": "O202604010001",
        "orderType": 1,
        "orderTypeName": "外卖",
        "status": 10,
        "statusName": "已支付",
        "userId": 10001,
        "userName": "张先生",
        "userPhone": "138****1234",
        "address": "北京市朝阳区某某街道",
        "distance": 1.2,
        "products": [
          {"name": "秘制红烧肉", "quantity": 2, "price": 28.00}
        ],
        "productAmount": 75.00,
        "deliveryFee": 3.00,
        "discountAmount": 10.00,
        "totalAmount": 68.00,
        "remark": "红烧肉多放葱花",
        "createTime": "2026-04-01 10:00:00",
        "payTime": "2026-04-01 10:01:00",
        "remainingTime": 300  // 剩余处理时间（秒）
      }
    ],
    "total": 100,
    "statusCount": {
      "pending": 3,
      "accepted": 5,
      "preparing": 2,
      "delivering": 3,
      "completed": 80
    }
  }
}
```

#### 3.2.2 订单详情

```
GET /api/v1/merchant/orders/{orderNo}

描述：获取订单详情

请求参数：无

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    // 同用户端订单详情，额外增加：
    "userRealPhone": "13800138000",  // 真实手机号
    "userRemark": "商家内部备注",
    "printCount": 1,  // 打印次数
    "canAccept": true,
    "canReject": true,
    "canPrepare": false,
    "canDeliver": false,
    "canComplete": false
  }
}
```

#### 3.2.3 接单

```
POST /api/v1/merchant/orders/{orderNo}/accept

描述：接单

请求参数：
{
  "estimatedTime": 30  // 预计完成时间（分钟）
}

响应：
{
  "code": 0,
  "message": "success"
}
```

#### 3.2.4 拒单

```
POST /api/v1/merchant/orders/{orderNo}/reject

描述：拒单

请求参数：
{
  "reasonId": 1,
  "reason": "库存不足",
  "remark": "备注说明"
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "refundAmount": 68.00
  }
}
```

#### 3.2.5 开始制作

```
POST /api/v1/merchant/orders/{orderNo}/prepare

描述：开始制作

请求参数：
{
  "estimatedTime": 15  // 预计完成时间（分钟）
}

响应：
{
  "code": 0,
  "message": "success"
}
```

#### 3.2.6 制作完成

```
POST /api/v1/merchant/orders/{orderNo}/ready

描述：制作完成

请求参数：无

响应：
{
  "code": 0,
  "message": "success"
}
```

#### 3.2.7 开始配送

```
POST /api/v1/merchant/orders/{orderNo}/deliver

描述：开始配送

请求参数：
{
  "riderId": 1,  // 骑手ID（自配送必填）
  "riderName": "张三",
  "riderPhone": "13800138000",
  "deliveryNo": "DN001"  // 配送单号（三方配送）
}

响应：
{
  "code": 0,
  "message": "success"
}
```

#### 3.2.8 订单完成

```
POST /api/v1/merchant/orders/{orderNo}/complete

描述：订单完成

请求参数：无

响应：
{
  "code": 0,
  "message": "success"
}
```

#### 3.2.9 商户取消订单

```
POST /api/v1/merchant/orders/{orderNo}/cancel

描述：商户取消订单

请求参数：
{
  "reasonId": 1,
  "reason": "无法配送",
  "remark": "备注说明"
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "refundAmount": 68.00
  }
}
```

#### 3.2.10 订单打印

```
POST /api/v1/merchant/orders/{orderNo}/print

描述：打印订单小票

请求参数：
{
  "printerId": 1,  // 打印机ID
  "type": 1  // 1-小票 2-厨房单 3-标签
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "printTaskId": "PT001"
  }
}
```

### 3.3 商品管理模块

#### 3.3.1 商品列表

```
GET /api/v1/merchant/products

描述：获取商户商品列表

请求参数：
- categoryId: 分类ID
- keyword: 搜索关键词
- status: 状态
- storeId: 门店ID
- pageNum: 页码
- pageSize: 每页条数

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [...],
    "total": 100
  }
}
```

#### 3.3.2 创建商品

```
POST /api/v1/merchant/products

描述：创建商品

请求参数：
{
  "storeId": 1,
  "categoryId": 1,
  "name": "秘制红烧肉",
  "subTitle": "软糯入味",
  "description": "精选五花肉...",
  "mainImage": "https://...",
  "images": ["https://..."],
  "video": "https://...",
  "productType": 1,
  "price": 28.00,
  "originalPrice": 35.00,
  "memberPrice": 26.00,
  "costPrice": 15.00,
  "stock": 100,
  "unit": "份",
  "weight": 0.5,
  "isMultiSpec": true,
  "specs": [
    {
      "name": "份量",
      "values": [
        {"value": "小份", "price": 25.00, "stock": 30, "image": "https://..."},
        {"value": "中份", "price": 28.00, "stock": 50},
        {"value": "大份", "price": 35.00, "stock": 20}
      ]
    }
  ],
  "addItems": [
    {"name": "加蛋", "price": 3.00},
    {"name": "加芝士", "price": 5.00}
  ],
  "detailContent": "<p>图文详情...</p>",
  "sort": 0,
  "isRecommend": true,
  "isNew": false,
  "isHot": true,
  "tags": ["招牌", "热销"],
  "saleTimeStart": null,
  "saleTimeEnd": null
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "productId": 1,
    "productNo": "P202604010001"
  }
}
```

#### 3.3.3 更新商品

```
PUT /api/v1/merchant/products/{id}

描述：更新商品

请求参数：
{
  // 同创建商品
}

响应：
{
  "code": 0,
  "message": "success"
}
```

#### 3.3.4 上架/下架商品

```
PUT /api/v1/merchant/products/{id}/status

描述：上架或下架商品

请求参数：
{
  "status": 1  // 0-下架 1-上架
}

响应：
{
  "code": 0,
  "message": "success"
}
```

#### 3.3.5 批量上架/下架

```
PUT /api/v1/merchant/products/batch/status

描述：批量上架或下架商品

请求参数：
{
  "ids": [1, 2, 3],
  "status": 0
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "successCount": 3,
    "failedCount": 0
  }
}
```

#### 3.3.6 删除商品

```
DELETE /api/v1/merchant/products/{id}

描述：删除商品

请求参数：无

响应：
{
  "code": 0,
  "message": "success"
}
```

#### 3.3.7 更新库存

```
PUT /api/v1/merchant/products/{id}/stock

描述：更新商品库存

请求参数：
{
  "skuId": 1,  // SKU ID（可选，不填则更新主库存）
  "stock": 100,
  "type": 1  // 1-设置 2-增加 3-减少
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "currentStock": 100
  }
}
```

### 3.4 库存管理模块

#### 3.4.1 库存列表

```
GET /api/v1/merchant/inventory

描述：获取库存列表

请求参数：
- keyword: 搜索关键词
- categoryId: 分类ID
- stockStatus: 库存状态（normal-正常 low-低库存 out-缺货）
- storeId: 门店ID
- pageNum: 页码
- pageSize: 每页条数

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "productId": 1,
        "productName": "秘制红烧肉",
        "productImage": "https://...",
        "skuId": 1,
        "skuSpecs": "中份/微辣",
        "totalStock": 100,
        "availableStock": 80,
        "lockedStock": 20,
        "safeStock": 10,  // 安全库存
        "status": "normal",
        "lastInTime": "2026-04-01 08:00:00",
        "lastOutTime": "2026-04-01 12:00:00"
      }
    ],
    "total": 100,
    "summary": {
      "normalCount": 80,
      "lowCount": 15,
      "outCount": 5
    }
  }
}
```

#### 3.4.2 库存变动记录

```
GET /api/v1/merchant/inventory/logs

描述：获取库存变动记录

请求参数：
- productId: 商品ID
- skuId: SKU ID
- type: 变动类型
- startDate: 开始日期
- endDate: 结束日期
- pageNum: 页码
- pageSize: 每页条数

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "productId": 1,
        "productName": "秘制红烧肉",
        "skuId": 1,
        "skuSpecs": "中份",
        "type": 1,
        "typeName": "入库",
        "quantity": 50,
        "beforeStock": 50,
        "afterStock": 100,
        "orderId": null,
        "reason": "采购入库",
        "operator": "张三",
        "createTime": "2026-04-01 08:00:00"
      }
    ],
    "total": 100
  }
}
```

### 3.5 营销管理模块

#### 3.5.1 优惠券模板列表

```
GET /api/v1/merchant/coupons/templates

描述：获取优惠券模板列表

请求参数：
- status: 状态
- couponType: 类型
- pageNum: 页码
- pageSize: 每页条数

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "name": "满100减10",
        "couponType": 1,
        "couponTypeName": "满减券",
        "discountValue": 10.00,
        "minAmount": 100.00,
        "totalCount": 1000,
        "receivedCount": 500,
        "usedCount": 100,
        "validType": 1,
        "validStart": "2026-04-01",
        "validEnd": "2026-04-30",
        "status": 1,
        "createTime": "2026-03-25 10:00:00"
      }
    ],
    "total": 10
  }
}
```

#### 3.5.2 创建优惠券模板

```
POST /api/v1/merchant/coupons/templates

描述：创建优惠券模板

请求参数：
{
  "name": "满100减10",
  "couponType": 1,
  "discountValue": 10.00,
  "minAmount": 100.00,
  "discountLimit": null,
  "totalCount": 1000,
  "validType": 1,
  "validStart": "2026-04-01",
  "validEnd": "2026-04-30",
  "validDays": null,
  "receiveLimit": 1,
  "applyScope": 1,
  "applyIds": null,
  "useScene": null,
  "startTime": "2026-04-01 00:00:00",
  "endTime": "2026-04-30 23:59:59"
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "templateId": 1
  }
}
```

#### 3.5.3 发放优惠券

```
POST /api/v1/merchant/coupons/send

描述：发放优惠券给指定用户

请求参数：
{
  "templateId": 1,
  "userIds": [10001, 10002, 10003],  // 用户ID列表
  "reason": "新用户注册奖励"
}

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "successCount": 3,
    "failedCount": 0
  }
}
```

---

## 4. 公共API接口

### 4.1 地区接口

#### 4.1.1 获取省市区列表

```
GET /api/v1/regions

描述：获取省市区列表

请求参数：
- parentId: 父级ID（不传获取省份）

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "code": "110000",
        "name": "北京市",
        "level": 1,
        "parentId": null
      }
    ]
  }
}
```

### 4.2 文件上传接口

#### 4.2.1 上传图片

```
POST /api/v1/upload/image

描述：上传图片

请求参数（multipart/form-data）：
- file: 图片文件
- type: 类型（product/avatar/banner等）
- maxWidth: 最大宽度（可选，默认1920）

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "url": "https://...",
    "thumbnailUrl": "https://...",
    "width": 800,
    "height": 600,
    "size": 102400
  }
}
```

#### 4.2.2 上传视频

```
POST /api/v1/upload/video

描述：上传视频

请求参数（multipart/form-data）：
- file: 视频文件

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "url": "https://...",
    "coverUrl": "https://...",
    "duration": 60,
    "width": 1920,
    "height": 1080,
    "size": 10485760
  }
}
```

### 4.3 消息通知接口

#### 4.3.1 获取消息列表

```
GET /api/v1/messages

描述：获取站内消息列表

请求参数：
- type: 消息类型（可选）
- isRead: 是否已读（可选）
- pageNum: 页码
- pageSize: 每页条数

响应：
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "type": "ORDER",
        "title": "订单支付成功",
        "content": "您的订单O202604010001已支付成功",
        "isRead": false,
        "data": {"orderNo": "O202604010001"},
        "createTime": "2026-04-01 10:01:00"
      }
    ],
    "total": 10,
    "unreadCount": 3
  }
}
```

---

## 5. 接口安全设计

### 5.1 认证机制

```
认证策略：

1. JWT Token认证
   - Token在Header中传递：Authorization: Bearer {token}
   - AccessToken有效期：2小时
   - RefreshToken有效期：7天
   - Token存储：Redis（支持主动失效）

2. 多端登录控制
   - 支持同一账号多端登录
   - 可配置单端登录（踢出其他设备）
   - 登录设备管理

3. Token刷新策略
   - AccessToken过期前10分钟自动刷新
   - RefreshToken过期需重新登录
```

### 5.2 接口限流

```
限流策略：

┌─────────────────────┬──────────────────┬──────────────────────────────────┐
│ 接口                │ 限流策略          │ 说明                              │
├─────────────────────┼──────────────────┼──────────────────────────────────┤
│ 短信验证码          │ 1次/60秒/手机号   │ 同一手机号每分钟最多1次           │
│                     │ 5次/小时/IP       │ 同一IP每小时最多5次               │
│ 登录                │ 5次/分钟/IP       │ 同一IP每分钟最多5次               │
│                     │ 5次/分钟/账号     │ 同一账号每分钟最多5次             │
│ 创建订单            │ 10次/分钟/用户    │ 同一用户每分钟最多10次            │
│ 支付                │ 5次/分钟/用户     │ 同一用户每分钟最多5次             │
│ 普通接口            │ 100次/分钟/用户   │ 同一用户每分钟最多100次           │
└─────────────────────┴──────────────────┴──────────────────────────────────┘

实现方式：Redis + Lua脚本
```

### 5.3 参数校验

```
参数校验规则：

1. 必填校验
   - 所有必填参数非空校验
   - 返回具体缺少的字段名

2. 格式校验
   - 手机号：正则表达式
   - 邮箱：正则表达式
   - 身份证：正则表达式 + 校验位
   - 日期格式：yyyy-MM-dd HH:mm:ss

3. 范围校验
   - 数值范围
   - 日期范围
   - 枚举值

4. 业务校验
   - 商品库存
   - 优惠券有效期
   - 会员等级权限
```

---

## 6. 错误码定义

### 6.1 错误码规范

```
错误码规范：5位数字编码

┌────────────┬─────────────────────────────────────────────────────┐
│ 错误码范围   │ 分类                                                 │
├────────────┼─────────────────────────────────────────────────────┤
│ 0          │ 成功                                                 │
│ 1xxxx      │ 系统级错误                                           │
│   10001    │ 系统繁忙                                             │
│   10002    │ 服务不可用                                           │
│   10003    │ 请求超时                                             │
│ 2xxxx      │ 参数错误                                             │
│   20001    │ 参数缺失                                             │
│   20002    │ 参数格式错误                                         │
│   20003    │ 参数值不合法                                         │
│ 3xxxx      │ 业务错误                                             │
│   30001    │ 资源不存在                                           │
│   30002    │ 资源已存在                                           │
│   30003    │ 操作不允许                                           │
│   30004    │ 业务规则冲突                                         │
│ 4xxxx      │ 认证授权错误                                         │
│   40001    │ 未登录                                               │
│   40002    │ Token无效                                            │
│   40003    │ Token过期                                            │
│   40004    │ 权限不足                                             │
│   40005    │ 账号密码错误                                         │
│   40006    │ 账号已禁用                                           │
│   40007    │ 验证码错误                                           │
│ 5xxxx      │ 第三方服务错误                                        │
│   50001    │ 短信发送失败                                         │
│   50002    │ 支付失败                                             │
│   50003    │ 第三方接口异常                                        │
└────────────┴─────────────────────────────────────────────────────┘
```

### 6.2 业务错误码详情

```
订单模块 (30xxx)：
│   30001    │ 订单不存在                                           │
│   30002    │ 订单状态不允许此操作                                  │
│   30003    │ 订单已支付                                           │
│   30004    │ 订单已取消                                           │
│   30005    │ 订单已过期                                           │
│   30006    │ 订单商品库存不足                                      │
│   30007    │ 订单金额不匹配                                       │

商品模块 (31xxx)：
│   31001    │ 商品不存在                                           │
│   31002    │ 商品已下架                                           │
│   31003    │ 商品已售罄                                           │
│   31004    │ 商品规格不存在                                       │
│   31005    │ 商品规格库存不足                                      │

支付模块 (32xxx)：
│   32001    │ 支付记录不存在                                       │
│   32002    │ 支付已超时                                           │
│   32003    │ 支付金额不匹配                                       │
│   32004    │ 支付失败                                             │
│   32005    │ 退款失败                                             │

优惠券模块 (33xxx)：
│   33001    │ 优惠券不存在                                         │
│   33002    │ 优惠券已领取                                         │
│   33003    │ 优惠券已使用                                         │
│   33004    │ 优惠券已过期                                         │
│   33005    │ 优惠券不满足使用条件                                  │
│   33006    │ 优惠券已发完                                         │
```

---

## 附录

### 附录A：接口版本管理

```
版本迭代规则：

1. 版本号格式
   - 主版本.次版本：v1, v2
   - 示例：/api/v1/products, /api/v2/products

2. 兼容性原则
   - 新增接口：无需升级版本
   - 新增可选参数：无需升级版本
   - 新增必填参数：需升级版本
   - 修改响应字段：需升级版本
   - 删除接口：需升级版本

3. 版本生命周期
   - 当前版本：正常维护
   - 旧版本：维护6个月后下线
   - 下线前1个月发送通知
```

### 附录B：接口测试规范

```
测试环境：
- 测试域名：https://api-test.example.com
- 文档地址：https://doc.example.com

测试账号：
- 用户端测试账号：13800138001 / 验证码任意
- 商户端测试账号：merchant@test.com / 123456

模拟支付：
- 微信支付：使用沙箱环境
- 支付宝：使用沙箱环境

接口调试：
- Swagger UI：/swagger-ui.html
- Postman集合：提供导入文件
```

### 附录C：文档修订记录

| 版本 | 日期 | 修订人 | 修订内容 |
|------|------|--------|---------|
| v1.0 | 2026-04-01 | 开发团队 | 初始版本 |

---

> **文档结束**
