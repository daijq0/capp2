# 社区商户自定义APP平台 — 安全设计文档

> **版本**: v1.0
> **日期**: 2026-03-31
> **文档状态**: 正式发布
> **编制依据**: RequirementsDocument.md

---

## 目录

- [1. 安全架构](#1-安全架构)
- [2. 网络安全](#2-网络安全)
- [3. 应用安全](#3-应用安全)
- [4. 数据安全](#4-数据安全)
- [5. 认证授权](#5-认证授权)

---

## 1. 安全架构

### 1.1 安全防护体系

```
安全防护体系：
├── 网络安全层
│   ├── DDoS防护（高防IP）
│   ├── WAF防护（Web应用防火墙）
│   └── HTTPS加密传输
│
├── 应用安全层
│   ├── 身份认证（JWT/OAuth2.0）
│   ├── 访问控制（RBAC）
│   ├── 接口限流防刷
│   ├── 参数校验/XSS/SQL注入防护
│   └── 安全审计日志
│
├── 数据安全层
│   ├── 敏感数据加密存储
│   ├── 数据脱敏展示
│   ├── 数据库访问控制
│   └── 数据备份加密
│
└── 运维安全层
    ├── VPN/堡垒机访问
    ├── 操作审计
    ├── 密钥管理（KMS）
    └── 安全漏洞扫描
```

### 1.2 安全设计原则

| 原则 | 说明 |
|------|------|
| 最小权限原则 | 用户和程序只拥有完成工作所需的最小权限 |
| 纵深防御 | 多层安全防护，避免单点失效 |
| 安全默认 | 默认配置为安全状态，无需额外设置 |
| 失效安全 | 系统失效时进入安全状态，而非开放状态 |
| 完全调解 | 每次访问请求都必须经过权限检查 |
| 审计追溯 | 所有关键操作都有日志记录 |

---

## 2. 网络安全

### 2.1 安全组规则

```
安全组规则：
├── 入站规则
│   ├── TCP 443: 0.0.0.0/0 → HTTPS访问
│   ├── TCP 80: 0.0.0.0/0 → HTTP访问（重定向）
│   ├── TCP 22: 堡垒机IP → SSH访问
│   ├── TCP 3306: 应用服务器IP → MySQL
│   ├── TCP 6379: 应用服务器IP → Redis
│   └── ICMP: 监控服务器IP → 健康检查
│
└── 出站规则
    ├── TCP 443: 0.0.0.0/0 → 外部API调用
    ├── TCP 3306: 数据库服务器 → MySQL连接
    └── TCP 6379: Redis服务器 → Redis连接
```

### 2.2 HTTPS配置

```nginx
server {
    listen 443 ssl http2;
    server_name api.example.com;

    # SSL证书
    ssl_certificate /etc/nginx/ssl/api.example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/api.example.com.key;

    # SSL配置
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # 安全头
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Content-Security-Policy "default-src 'self'" always;
}
```

---

## 3. 应用安全

### 3.1 输入验证

```
输入验证规范：
├── 必填字段校验
├── 字段长度校验
├── 字段格式校验（手机号/邮箱/身份证）
├── 字段取值范围校验
└── 特殊字符过滤
```

### 3.2 XSS防护

```java
// XSS防护工具类
public class XssUtil {
    private static final Map<String, String> HTML_ENTITIES = new HashMap<>();

    static {
        HTML_ENTITIES.put("&", "&amp;");
        HTML_ENTITIES.put("<", "&lt;");
        HTML_ENTITIES.put(">", "&gt;");
        HTML_ENTITIES.put("\"", "&quot;");
        HTML_ENTITIES.put("'", "&#x27;");
    }

    public static String escape(String input) {
        if (input == null) return null;
        String result = input;
        for (Map.Entry<String, String> entry : HTML_ENTITIES.entrySet()) {
            result = result.replace(entry.getKey(), entry.getValue());
        }
        return result;
    }
}
```

### 3.3 SQL注入防护

```
SQL注入防护：
├── 使用预编译语句
├── 禁止字符串拼接SQL
├── 参数化查询
└── SQL注入检测工具
```

---

## 4. 数据安全

### 4.1 敏感数据分类

```
敏感数据分类：
├── 高敏感数据（必须加密存储）
│   ├── 用户密码：BCrypt单向加密
│   ├── 银行卡号：AES-256加密
│   ├── 身份证号：AES-256加密
│   ├── 支付密钥：加密机存储
│   └── API密钥：禁止明文传输
│
├── 中敏感数据（脱敏展示）
│   ├── 手机号：138****1234
│   ├── 真实姓名：张*
│   ├── 收货地址：部分隐藏
│   └── 邮箱：u***@example.com
│
└── 一般敏感数据（权限控制）
    ├── 订单金额：权限控制
    ├── 消费记录：权限控制
    └── 用户行为：权限控制
```

### 4.2 加密算法

```
加密算法选择：
├── 对称加密
│   └── AES-256-GCM：敏感数据加密
│
├── 非对称加密
│   └── RSA-2048：密钥交换
│
└── 单向加密
    └── BCrypt：密码加密
```

---

## 5. 认证授权

### 5.1 JWT认证

```
JWT认证流程：
├── 登录时生成Token
│   ├── Access Token：2小时有效
│   └── Refresh Token：7天有效
│
├── 请求时携带Token
│   └── Header: Authorization: Bearer {token}
│
├── 服务端验证Token
│   ├── 验证签名
│   ├── 验证有效期
│   └── 验证权限
│
└── Token刷新
    └── Refresh Token换取新Token
```

### 5.2 RBAC权限控制

```
权限模型：
├── 用户（User）
├── 角色（Role）
├── 权限（Permission）
├── 菜单权限（Menu Permission）
├── 操作权限（Operation Permission）
└── 数据权限（Data Permission）
    ├── 全部数据
    ├── 本部门数据
    ├── 本门店数据
    └── 仅本人数据
```

---

## 附录

### 附录A：文档修订记录

| 版本 | 日期 | 修订人 | 修订内容 |
|------|------|--------|---------|
| v1.0 | 2026-03-31 | 安全团队 | 初始版本，从design.md拆分 |

---

> **文档结束**
