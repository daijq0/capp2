# 社区商户自定义APP平台 — 安全设计文档

> **版本**: v1.0
> **日期**: 2026-04-01
> **文档状态**: 正式发布
> **编制依据**: RequirementsDocument.md、design.md

---

## 目录

- [1. 安全架构概述](#1-安全架构概述)
- [2. 网络安全](#2-网络安全)
- [3. 应用安全](#3-应用安全)
- [4. 数据安全](#4-数据安全)
- [5. 认证与授权](#5-认证与授权)
- [6. 接口安全](#6-接口安全)
- [7. 安全审计](#7-安全审计)
- [8. 安全合规](#8-安全合规)
- [9. 应急响应](#9-应急响应)

---

## 1. 安全架构概述

### 1.1 安全防护体系

```
安全架构全景图：

┌─────────────────────────────────────────────────────────────────────────────┐
│                              安全防护体系                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                           网络安全                                  │   │
│  ├── DDoS防护（高防IP）                                                 │   │
│  ├── WAF防护（Web应用防火墙）                                           │   │
│  ├── HTTPS加密传输                                                       │   │
│  └── 安全组/防火墙规则                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                           应用安全                                  │   │
│  ├── 身份认证（JWT/OAuth2.0）                                           │   │
│  ├── 访问控制（RBAC）                                                    │   │
│  ├── 接口限流防刷                                                        │   │
│  ├── 参数校验/XSS/SQL注入防护                                           │   │
│  └── 安全审计日志                                                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                           数据安全                                  │   │
│  ├── 敏感数据加密存储                                                    │   │
│  ├── 数据脱敏展示                                                        │   │
│  ├── 数据库访问控制                                                      │   │
│  └── 数据备份加密                                                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                           运维安全                                  │   │
│  ├── VPN/堡垒机访问                                                      │   │
│  ├── 操作审计                                                            │   │
│  ├── 密钥管理（KMS）                                                      │   │
│  └── 安全漏洞扫描                                                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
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

### 2.1 DDoS防护

```
DDoS防护架构：

┌─────────────────────────────────────────────────────────────────────────────┐
│                              DDoS防护                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   用户请求 ──> 高防IP ──> 流量清洗 ──> WAF ──> 源站                         │
│                   │           │         │                                   │
│                   │           │         ├── SQL注入防护                     │
│                   │           │         ├── XSS攻击防护                     │
│                   │           │         ├── CSRF防护                        │
│                   │           │         └── CC攻击防护                      │
│                   │           │                                             │
│                   │           └── 异常流量清洗                              │
│                   │                   ├── SYN Flood                        │
│                   │                   ├── UDP Flood                        │
│                   │                   └── ICMP Flood                       │
│                   │                                                         │
│                   └── 隐藏源站IP                                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

防护配置：
├── 防护带宽: 100Gbps
├── 清洗中心: 多地域部署
├── 触发阈值: 流量超过50Mbps自动触发
└── 源站保护: 只允许高防IP回源
```

### 2.2 WAF配置

```yaml
# WAF规则配置示例
waf:
  # 防护模式: block-拦截 monitor-观察
  mode: block

  # SQL注入防护
  sql_injection:
    enabled: true
    action: block

  # XSS防护
  xss:
    enabled: true
    action: block

  # CSRF防护
  csrf:
    enabled: true
    action: block

  # 敏感信息泄露防护
  sensitive_info:
    enabled: true
    patterns:
      - id_card      # 身份证号
      - phone        # 手机号
      - bank_card    # 银行卡号
      - password     # 密码
    action: mask

  # 地理位置访问控制
  geo_access:
    enabled: true
    whitelist:
      - CN  # 中国

  # IP黑白名单
  ip_control:
    enabled: true
    blacklist:
      - 1.2.3.4
    whitelist:
      - 10.0.0.0/8
```

### 2.3 HTTPS配置

```nginx
# Nginx HTTPS配置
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
    ssl_session_tickets off;

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # 安全头
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Content-Security-Policy "default-src 'self'" always;

    # 强制HTTPS
    if ($scheme != "https") {
        return 301 https://$host$request_uri;
    }
}
```

### 2.4 安全组配置

```
安全组规则：

入站规则：
┌─────────────┬───────────┬─────────────────┬──────────────────────────────┐
│ 协议        │ 端口       │ 来源            │ 说明                          │
├─────────────┼───────────┼─────────────────┼──────────────────────────────┤
│ TCP         │ 443       │ 0.0.0.0/0       │ HTTPS访问                     │
│ TCP         │ 80        │ 0.0.0.0/0       │ HTTP访问(重定向HTTPS)         │
│ TCP         │ 22        │ 堡垒机IP        │ SSH访问(仅限堡垒机)           │
│ TCP         │ 3306      │ 应用服务器IP    │ MySQL(仅限应用服务器)         │
│ TCP         │ 6379      │ 应用服务器IP    │ Redis(仅限应用服务器)         │
│ TCP         │ 5672      │ 应用服务器IP    │ RabbitMQ(仅限应用服务器)      │
│ ICMP        │ -         │ 监控服务器IP    │ 健康检查                      │
└─────────────┴───────────┴─────────────────┴──────────────────────────────┘

出站规则：
┌─────────────┬───────────┬─────────────────┬──────────────────────────────┐
│ 协议        │ 端口       │ 目标            │ 说明                          │
├─────────────┼───────────┼─────────────────┼──────────────────────────────┤
│ TCP         │ 443       │ 0.0.0.0/0       │ 外部API调用                   │
│ TCP         │ 3306      │ 数据库服务器    │ MySQL连接                     │
│ TCP         │ 6379      │ Redis服务器     │ Redis连接                     │
└─────────────┴───────────┴─────────────────┴──────────────────────────────┘
```

---

## 3. 应用安全

### 3.1 输入验证

```java
/**
 * 输入验证工具类
 */
public class ValidationUtil {

    // 手机号正则
    private static final Pattern PHONE_PATTERN =
        Pattern.compile("^1[3-9]\\d{9}$");

    // 邮箱正则
    private static final Pattern EMAIL_PATTERN =
        Pattern.compile("^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$");

    // 身份证正则
    private static final Pattern ID_CARD_PATTERN =
        Pattern.compile("^[1-9]\\d{5}(19|20)\\d{2}(0[1-9]|1[0-2])(0[1-9]|[12]\\d|3[01])\\d{3}[\\dXx]$");

    /**
     * 验证手机号
     */
    public static boolean isValidPhone(String phone) {
        return phone != null && PHONE_PATTERN.matcher(phone).matches();
    }

    /**
     * 验证邮箱
     */
    public static boolean isValidEmail(String email) {
        return email != null && EMAIL_PATTERN.matcher(email).matches();
    }

    /**
     * 验证身份证号
     */
    public static boolean isValidIdCard(String idCard) {
        if (idCard == null || !ID_CARD_PATTERN.matcher(idCard).matches()) {
            return false;
        }
        // 校验位验证
        return validateIdCardChecksum(idCard);
    }

    /**
     * 验证金额（最多2位小数）
     */
    public static boolean isValidAmount(BigDecimal amount) {
        if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
            return false;
        }
        return amount.scale() <= 2;
    }

    /**
     * 验证字符串长度
     */
    public static boolean isValidLength(String str, int min, int max) {
        if (str == null) return false;
        int len = str.length();
        return len >= min && len <= max;
    }

    /**
     * 验证枚举值
     */
    public static <T extends Enum<T>> boolean isValidEnum(Class<T> enumClass, String value) {
        if (value == null) return false;
        try {
            Enum.valueOf(enumClass, value);
            return true;
        } catch (IllegalArgumentException e) {
            return false;
        }
    }
}
```

### 3.2 XSS防护

```java
/**
 * XSS防护工具类
 */
public class XssUtil {

    private static final Map<String, String> HTML_ENTITIES = new HashMap<>();

    static {
        HTML_ENTITIES.put("&", "&amp;");
        HTML_ENTITIES.put("<", "&lt;");
        HTML_ENTITIES.put(">", "&gt;");
        HTML_ENTITIES.put("\"", "&quot;");
        HTML_ENTITIES.put("'", "&#x27;");
        HTML_ENTITIES.put("/", "&#x2F;");
    }

    /**
     * HTML转义
     */
    public static String escape(String input) {
        if (input == null) return null;
        String result = input;
        for (Map.Entry<String, String> entry : HTML_ENTITIES.entrySet()) {
            result = result.replace(entry.getKey(), entry.getValue());
        }
        return result;
    }

    /**
     * 过滤危险字符
     */
    public static String filter(String input) {
        if (input == null) return null;
        // 移除危险标签
        String result = input.replaceAll("<script[^>]*?>.*?</script>", "");
        result = result.replaceAll("javascript:", "");
        result = result.replaceAll("on\\w+\\s*=", "");
        return result;
    }
}

/**
 * XSS过滤器
 */
@Component
@WebFilter(urlPatterns = "/*")
public class XssFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response,
            FilterChain chain) throws IOException, ServletException {
        HttpServletRequest httpRequest = (HttpServletRequest) request;
        XssHttpServletRequestWrapper wrappedRequest =
            new XssHttpServletRequestWrapper(httpRequest);
        chain.doFilter(wrappedRequest, response);
    }
}
```

### 3.3 SQL注入防护

```java
/**
 * SQL注入防护 - 使用预编译语句
 * 正确示例：
 */

// ✅ 正确：使用预编译语句
@Repository
public class UserRepository {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    public User findByUsername(String username) {
        String sql = "SELECT * FROM t_user WHERE username = ?";
        return jdbcTemplate.queryForObject(sql,
            new BeanPropertyRowMapper<>(User.class), username);
    }

    public List<User> search(String keyword) {
        String sql = "SELECT * FROM t_user WHERE nickname LIKE ?";
        return jdbcTemplate.query(sql,
            new BeanPropertyRowMapper<>(User.class),
            "%" + keyword + "%");
    }
}

// ❌ 错误：字符串拼接（禁止使用）
public User findByUsernameUnsafe(String username) {
    String sql = "SELECT * FROM t_user WHERE username = '" + username + "'";
    // 危险！可能导致SQL注入
    return jdbcTemplate.queryForObject(sql, new BeanPropertyRowMapper<>(User.class));
}

/**
 * SQL注入检测工具
 */
public class SqlInjectionUtil {

    private static final Pattern[] SQL_INJECTION_PATTERNS = {
        Pattern.compile("(?i)(\\b(select|insert|update|delete|drop|truncate|exec)\\b)"),
        Pattern.compile("(?i)(\\b(union|join|into|outfile|load_file)\\b)"),
        Pattern.compile("(?i)(--|;|'|\"|\\|\\||&&)"),
        Pattern.compile("(?i)(\\b(or|and)\\s+\\d+\\s*=\\s*\\d+)")
    };

    /**
     * 检测SQL注入
     */
    public static boolean hasSqlInjection(String input) {
        if (input == null) return false;
        for (Pattern pattern : SQL_INJECTION_PATTERNS) {
            if (pattern.matcher(input).find()) {
                return true;
            }
        }
        return false;
    }
}
```

### 3.4 CSRF防护

```java
/**
 * CSRF防护配置
 */
@Configuration
@EnableWebSecurity
public class CsrfConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf
                .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
                .ignoringRequestMatchers("/api/v1/webhook/**")  // Webhook排除
            );
        return http.build();
    }
}

/**
 * CSRF Token过滤器
 */
@Component
public class CsrfTokenFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
            HttpServletResponse response, FilterChain filterChain)
            throws ServletException, IOException {

        CsrfToken csrfToken = (CsrfToken) request.getAttribute(CsrfToken.class.getName());

        if (csrfToken != null) {
            // 将CSRF Token放入响应头
            response.setHeader("X-CSRF-TOKEN", csrfToken.getToken());
        }

        filterChain.doFilter(request, response);
    }
}
```

---

## 4. 数据安全

### 4.1 敏感数据分类

```
敏感数据分类：

┌─────────────────────────────────────────────────────────────────────────────┐
│                           敏感数据分类                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   高敏感数据（必须加密存储）：                                              │
│   ├── 用户密码：BCrypt 单向加密，不可逆                                     │
│   ├── 银行卡号：AES-256 加密存储，脱敏展示                                  │
│   ├── 身份证号：AES-256 加密存储，脱敏展示                                  │
│   ├── 支付密钥：加密机存储                                                 │
│   └── API密钥：加密存储，禁止明文传输                                       │
│                                                                             │
│   中敏感数据（脱敏展示）：                                                  │
│   ├── 手机号：展示 138****1234                                             │
│   ├── 真实姓名：展示 张*                                                   │
│   ├── 收货地址：部分隐藏                                                   │
│   └── 邮箱：展示 u***@example.com                                          │
│                                                                             │
│   一般敏感数据（权限控制）：                                                │
│   ├── 订单金额：权限控制                                                   │
│   ├── 消费记录：权限控制                                                   │
│   └── 用户行为：权限控制                                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 加密算法选择

```java
/**
 * 加密工具类
 */
public class EncryptUtil {

    private static final String AES_ALGORITHM = "AES/GCM/NoPadding";
    private static final int AES_KEY_SIZE = 256;
    private static final int GCM_IV_LENGTH = 12;
    private static final int GCM_TAG_LENGTH = 128;

    /**
     * AES-GCM 加密
     */
    public static String encrypt(String plaintext, String key) throws Exception {
        byte[] keyBytes = Base64.getDecoder().decode(key);
        SecretKeySpec secretKey = new SecretKeySpec(keyBytes, "AES");

        // 生成随机IV
        byte[] iv = new byte[GCM_IV_LENGTH];
        SecureRandom random = new SecureRandom();
        random.nextBytes(iv);

        Cipher cipher = Cipher.getInstance(AES_ALGORITHM);
        GCMParameterSpec parameterSpec = new GCMParameterSpec(GCM_TAG_LENGTH, iv);
        cipher.init(Cipher.ENCRYPT_MODE, secretKey, parameterSpec);

        byte[] ciphertext = cipher.doFinal(plaintext.getBytes(StandardCharsets.UTF_8));

        // IV + Ciphertext 组合
        ByteBuffer byteBuffer = ByteBuffer.allocate(iv.length + ciphertext.length);
        byteBuffer.put(iv);
        byteBuffer.put(ciphertext);

        return Base64.getEncoder().encodeToString(byteBuffer.array());
    }

    /**
     * AES-GCM 解密
     */
    public static String decrypt(String ciphertext, String key) throws Exception {
        byte[] keyBytes = Base64.getDecoder().decode(key);
        SecretKeySpec secretKey = new SecretKeySpec(keyBytes, "AES");

        byte[] decoded = Base64.getDecoder().decode(ciphertext);
        ByteBuffer byteBuffer = ByteBuffer.wrap(decoded);

        // 提取IV和密文
        byte[] iv = new byte[GCM_IV_LENGTH];
        byte[] ciphertextBytes = new byte[decoded.length - GCM_IV_LENGTH];
        byteBuffer.get(iv);
        byteBuffer.get(ciphertextBytes);

        Cipher cipher = Cipher.getInstance(AES_ALGORITHM);
        GCMParameterSpec parameterSpec = new GCMParameterSpec(GCM_TAG_LENGTH, iv);
        cipher.init(Cipher.DECRYPT_MODE, secretKey, parameterSpec);

        byte[] plaintext = cipher.doFinal(ciphertextBytes);
        return new String(plaintext, StandardCharsets.UTF_8);
    }

    /**
     * BCrypt 密码加密
     */
    public static String hashPassword(String password) {
        return BCrypt.hashpw(password, BCrypt.gensalt(12));
    }

    /**
     * BCrypt 密码验证
     */
    public static boolean verifyPassword(String password, String hash) {
        return BCrypt.checkpw(password, hash);
    }
}
```

### 4.3 数据脱敏

```java
/**
 * 数据脱敏工具类
 */
public class MaskUtil {

    /**
     * 手机号脱敏：138****1234
     */
    public static String maskPhone(String phone) {
        if (phone == null || phone.length() != 11) {
            return phone;
        }
        return phone.substring(0, 3) + "****" + phone.substring(7);
    }

    /**
     * 身份证号脱敏：110***********1234
     */
    public static String maskIdCard(String idCard) {
        if (idCard == null || (idCard.length() != 15 && idCard.length() != 18)) {
            return idCard;
        }
        return idCard.substring(0, 3) + "***********" + idCard.substring(idCard.length() - 4);
    }

    /**
     * 银行卡号脱敏：6222 **** **** 1234
     */
    public static String maskBankCard(String bankCard) {
        if (bankCard == null || bankCard.length() < 8) {
            return bankCard;
        }
        int length = bankCard.length();
        return bankCard.substring(0, 4) + " **** **** " + bankCard.substring(length - 4);
    }

    /**
     * 姓名脱敏：张*
     */
    public static String maskName(String name) {
        if (name == null || name.length() == 0) {
            return name;
        }
        return name.charAt(0) + "*".repeat(name.length() - 1);
    }

    /**
     * 邮箱脱敏：u***@example.com
     */
    public static String maskEmail(String email) {
        if (email == null || !email.contains("@")) {
            return email;
        }
        int atIndex = email.indexOf("@");
        if (atIndex <= 1) {
            return email;
        }
        return email.charAt(0) + "***" + email.substring(atIndex);
    }

    /**
     * 地址脱敏
     */
    public static String maskAddress(String address) {
        if (address == null || address.length() < 10) {
            return address;
        }
        return address.substring(0, 6) + "****" + address.substring(address.length() - 4);
    }
}
```

---

## 5. 认证与授权

### 5.1 JWT认证实现

```java
/**
 * JWT工具类
 */
@Component
public class JwtUtil {

    @Value("${jwt.secret}")
    private String secret;

    @Value("${jwt.access-token-expiration:7200}")
    private long accessTokenExpiration;

    @Value("${jwt.refresh-token-expiration:604800}")
    private long refreshTokenExpiration;

    private Key getSigningKey() {
        byte[] keyBytes = Decoders.BASE64.decode(secret);
        return Keys.hmacShaKeyFor(keyBytes);
    }

    /**
     * 生成Access Token
     */
    public String generateAccessToken(UserPrincipal user) {
        Map<String, Object> claims = new HashMap<>();
        claims.put("userId", user.getUserId());
        claims.put("merchantId", user.getMerchantId());
        claims.put("storeId", user.getStoreId());
        claims.put("roles", user.getRoles());
        claims.put("permissions", user.getPermissions());

        return Jwts.builder()
            .setClaims(claims)
            .setSubject(user.getUsername())
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + accessTokenExpiration * 1000))
            .signWith(getSigningKey(), SignatureAlgorithm.HS256)
            .compact();
    }

    /**
     * 生成Refresh Token
     */
    public String generateRefreshToken(UserPrincipal user) {
        return Jwts.builder()
            .setSubject(user.getUsername())
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + refreshTokenExpiration * 1000))
            .signWith(getSigningKey(), SignatureAlgorithm.HS256)
            .compact();
    }

    /**
     * 解析Token
     */
    public Claims parseToken(String token) {
        return Jwts.parserBuilder()
            .setSigningKey(getSigningKey())
            .build()
            .parseClaimsJws(token)
            .getBody();
    }

    /**
     * 验证Token
     */
    public boolean validateToken(String token) {
        try {
            Claims claims = parseToken(token);
            return !claims.getExpiration().before(new Date());
        } catch (Exception e) {
            return false;
        }
    }

    /**
     * 从Token获取用户名
     */
    public String getUsernameFromToken(String token) {
        return parseToken(token).getSubject();
    }
}
```

### 5.2 RBAC权限控制

```java
/**
 * 权限注解
 */
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@PreAuthorize("hasAuthority(@permissionService.getPermission(authentication, #id))")
public @interface RequirePermission {
    String value();
}

/**
 * 角色注解
 */
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
public @interface RequireRole {
    String[] value();
}

/**
 * 权限拦截器
 */
@Component
public class PermissionInterceptor implements HandlerInterceptor {

    @Autowired
    private PermissionService permissionService;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
            Object handler) throws Exception {

        if (!(handler instanceof HandlerMethod)) {
            return true;
        }

        HandlerMethod handlerMethod = (HandlerMethod) handler;
        Method method = handlerMethod.getMethod();

        // 检查角色注解
        RequireRole requireRole = method.getAnnotation(RequireRole.class);
        if (requireRole != null) {
            UserPrincipal user = SecurityUtil.getCurrentUser();
            if (user == null || !hasAnyRole(user, requireRole.value())) {
                throw new AccessDeniedException("权限不足");
            }
        }

        // 检查权限注解
        RequirePermission requirePermission = method.getAnnotation(RequirePermission.class);
        if (requirePermission != null) {
            UserPrincipal user = SecurityUtil.getCurrentUser();
            if (user == null || !hasPermission(user, requirePermission.value())) {
                throw new AccessDeniedException("权限不足");
            }
        }

        return true;
    }

    private boolean hasAnyRole(UserPrincipal user, String[] roles) {
        return Arrays.stream(roles)
            .anyMatch(role -> user.getRoles().contains(role));
    }

    private boolean hasPermission(UserPrincipal user, String permission) {
        return user.getPermissions().contains(permission);
    }
}
```

### 5.3 数据权限控制

```java
/**
 * 数据权限拦截器（MyBatis-Plus）
 */
@Component
public class DataPermissionInterceptor implements InnerInterceptor {

    @Override
    public void beforeQuery(Executor executor, MappedStatement ms,
            Object parameter, RowBounds rowBounds, ResultHandler resultHandler,
            BoundSql boundSql) {

        // 获取当前用户
        UserPrincipal user = SecurityUtil.getCurrentUser();
        if (user == null) {
            return;
        }

        // 获取数据权限范围
        DataScope dataScope = user.getDataScope();
        if (dataScope == null) {
            return;
        }

        // 构建数据权限SQL
        String originalSql = boundSql.getSql();
        String dataPermissionSql = buildDataPermissionSql(originalSql, dataScope, user);

        // 替换SQL
        PluginUtils.MPBoundSql mpBoundSql = PluginUtils.mpBoundSql(boundSql);
        mpBoundSql.sql(dataPermissionSql);
    }

    private String buildDataPermissionSql(String sql, DataScope dataScope, UserPrincipal user) {
        switch (dataScope) {
            case ALL:
                // 全部数据，不过滤
                return sql;
            case MERCHANT:
                // 本商户数据
                return sql.replaceAll("(?i)where",
                    "WHERE merchant_id = " + user.getMerchantId() + " AND ");
            case STORE:
                // 本门店数据
                return sql.replaceAll("(?i)where",
                    "WHERE store_id = " + user.getStoreId() + " AND ");
            case SELF:
                // 仅本人数据
                return sql.replaceAll("(?i)where",
                    "WHERE created_by = " + user.getUserId() + " AND ");
            default:
                return sql;
        }
    }
}
```

---

## 6. 接口安全

### 6.1 接口限流

```java
/**
 * 限流注解
 */
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RateLimit {
    /**
     * 限流key前缀
     */
    String key() default "";

    /**
     * 时间窗口（秒）
     */
    int time() default 60;

    /**
     * 限制次数
     */
    int count() default 100;

    /**
     * 限流类型
     */
    LimitType limitType() default LimitType.DEFAULT;

    enum LimitType {
        DEFAULT,    // 默认全局限流
        IP,         // 按IP限流
        USER        // 按用户限流
    }
}

/**
 * 限流切面
 */
@Aspect
@Component
public class RateLimitAspect {

    @Autowired
    private RedisTemplate<String, Object> redisTemplate;

    @Around("@annotation(rateLimit)")
    public Object around(ProceedingJoinPoint point, RateLimit rateLimit) throws Throwable {
        String key = buildKey(rateLimit);

        Long count = redisTemplate.opsForValue().increment(key, 1);
        if (count == 1) {
            redisTemplate.expire(key, rateLimit.time(), TimeUnit.SECONDS);
        }

        if (count > rateLimit.count()) {
            throw new RateLimitException("请求过于频繁，请稍后再试");
        }

        return point.proceed();
    }

    private String buildKey(RateLimit rateLimit) {
        StringBuilder sb = new StringBuilder("rate_limit:");
        sb.append(rateLimit.key());

        switch (rateLimit.limitType()) {
            case IP:
                sb.append(":ip:").append(ServletUtil.getClientIP());
                break;
            case USER:
                UserPrincipal user = SecurityUtil.getCurrentUser();
                sb.append(":user:").append(user != null ? user.getUserId() : "anonymous");
                break;
            default:
                break;
        }

        return sb.toString();
    }
}

// 使用示例
@RestController
@RequestMapping("/api/v1/auth")
public class AuthController {

    @PostMapping("/sms/send")
    @RateLimit(key = "sms_send", time = 60, count = 1, limitType = LimitType.IP)
    public Result<Void> sendSms(@RequestBody SmsRequest request) {
        // 发送短信验证码
    }
}
```

### 6.2 接口签名

```java
/**
 * 签名验证工具
 */
public class SignatureUtil {

    /**
     * 生成签名
     */
    public static String generateSign(Map<String, String> params, String secret) {
        // 1. 参数排序
        List<String> sortedKeys = new ArrayList<>(params.keySet());
        Collections.sort(sortedKeys);

        // 2. 拼接字符串
        StringBuilder sb = new StringBuilder();
        for (String key : sortedKeys) {
            String value = params.get(key);
            if (value != null && !value.isEmpty()) {
                sb.append(key).append("=").append(value).append("&");
            }
        }

        // 3. 追加密钥
        sb.append("secret=").append(secret);

        // 4. MD5/SHA256加密
        return DigestUtils.sha256Hex(sb.toString());
    }

    /**
     * 验证签名
     */
    public static boolean verifySign(Map<String, String> params, String secret, String sign) {
        String calculatedSign = generateSign(params, secret);
        return calculatedSign.equals(sign);
    }
}

/**
 * 签名拦截器
 */
@Component
public class SignatureInterceptor implements HandlerInterceptor {

    @Value("${api.sign.enabled:true}")
    private boolean signEnabled;

    @Value("${api.sign.timeout:300000}")
    private long timeout; // 5分钟

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
            Object handler) throws Exception {

        if (!signEnabled) {
            return true;
        }

        // 获取签名参数
        String timestamp = request.getHeader("X-Timestamp");
        String nonce = request.getHeader("X-Nonce");
        String sign = request.getHeader("X-Sign");
        String appId = request.getHeader("X-App-Id");

        // 验证时间戳
        long now = System.currentTimeMillis();
        if (Math.abs(now - Long.parseLong(timestamp)) > timeout) {
            throw new SignatureException("请求已过期");
        }

        // 验证Nonce防重放
        String nonceKey = "api:nonce:" + nonce;
        if (redisTemplate.hasKey(nonceKey)) {
            throw new SignatureException("重复请求");
        }
        redisTemplate.opsForValue().set(nonceKey, "1", timeout, TimeUnit.MILLISECONDS);

        // 获取密钥
        String secret = getAppSecret(appId);

        // 构建签名参数
        Map<String, String> params = new HashMap<>();
        params.put("timestamp", timestamp);
        params.put("nonce", nonce);
        // ... 添加其他参数

        // 验证签名
        if (!SignatureUtil.verifySign(params, secret, sign)) {
            throw new SignatureException("签名验证失败");
        }

        return true;
    }
}
```

---

## 7. 安全审计

### 7.1 操作日志

```java
/**
 * 操作日志注解
 */
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface OperationLog {
    /**
     * 操作模块
     */
    String module();

    /**
     * 操作类型
     */
    OperationType type();

    /**
     * 操作描述
     */
    String description();

    enum OperationType {
        CREATE, UPDATE, DELETE, QUERY, EXPORT, IMPORT, LOGIN, LOGOUT
    }
}

/**
 * 操作日志切面
 */
@Aspect
@Component
public class OperationLogAspect {

    @Autowired
    private OperationLogService operationLogService;

    @Around("@annotation(operationLog)")
    public Object around(ProceedingJoinPoint point, OperationLog operationLog) throws Throwable {
        long startTime = System.currentTimeMillis();
        Object result = null;
        Throwable exception = null;

        try {
            result = point.proceed();
            return result;
        } catch (Throwable e) {
            exception = e;
            throw e;
        } finally {
            // 异步保存日志
            saveLogAsync(point, operationLog, result, exception, startTime);
        }
    }

    @Async
    protected void saveLogAsync(ProceedingJoinPoint point, OperationLog operationLog,
            Object result, Throwable exception, long startTime) {

        HttpServletRequest request = ServletUtil.getRequest();

        OperationLogEntity log = new OperationLogEntity();
        log.setModule(operationLog.module());
        log.setType(operationLog.type().name());
        log.setDescription(operationLog.description());
        log.setMethod(point.getSignature().getName());
        log.setRequestUrl(request.getRequestURI());
        log.setRequestMethod(request.getMethod());
        log.setRequestParams(getRequestParams(point));
        log.setResponseData(result != null ? JsonUtil.toJson(result) : null);
        log.setIp(ServletUtil.getClientIP());
        log.setUserAgent(request.getHeader("User-Agent"));
        log.setStatus(exception == null ? 1 : 0);
        log.setErrorMsg(exception != null ? exception.getMessage() : null);
        log.setExecutionTime(System.currentTimeMillis() - startTime);

        // 获取当前用户
        UserPrincipal user = SecurityUtil.getCurrentUser();
        if (user != null) {
            log.setUserId(user.getUserId());
            log.setUsername(user.getUsername());
            log.setMerchantId(user.getMerchantId());
        }

        operationLogService.save(log);
    }
}
```

### 7.2 登录审计

```java
/**
 * 登录审计服务
 */
@Service
public class LoginAuditService {

    @Autowired
    private LoginLogService loginLogService;

    /**
     * 记录登录成功
     */
    public void recordLoginSuccess(Long userId, String username, HttpServletRequest request) {
        LoginLogEntity log = new LoginLogEntity();
        log.setUserId(userId);
        log.setUsername(username);
        log.setLoginType(getLoginType(request));
        log.setLoginIp(ServletUtil.getClientIP(request));
        log.setLoginLocation(getLocation(log.getLoginIp()));
        log.setLoginDevice(getDeviceInfo(request));
        log.setLoginStatus(1);
        log.setLoginTime(LocalDateTime.now());

        loginLogService.save(log);

        // 更新用户最后登录信息
        updateUserLastLogin(userId, log);
    }

    /**
     * 记录登录失败
     */
    public void recordLoginFailure(String username, String reason, HttpServletRequest request) {
        LoginLogEntity log = new LoginLogEntity();
        log.setUsername(username);
        log.setLoginType(getLoginType(request));
        log.setLoginIp(ServletUtil.getClientIP(request));
        log.setLoginLocation(getLocation(log.getLoginIp()));
        log.setLoginDevice(getDeviceInfo(request));
        log.setLoginStatus(0);
        log.setFailReason(reason);
        log.setLoginTime(LocalDateTime.now());

        loginLogService.save(log);

        // 检查是否需要锁定账号
        checkAndLockAccount(username);
    }

    /**
     * 检查并锁定账号
     */
    private void checkAndLockAccount(String username) {
        // 统计最近30分钟内失败次数
        int failCount = loginLogService.countRecentFailures(username, 30);

        if (failCount >= 5) {
            // 锁定账号30分钟
            userService.lockAccount(username, 30);

            // 发送告警通知
            alertService.sendAccountLockAlert(username);
        }
    }
}
```

---

## 8. 安全合规

### 8.1 数据安全法合规

```
数据安全法合规要点：

1. 数据分类分级
   ├── 建立数据分类分级制度
   ├── 对不同级别数据采取不同保护措施
   └── 定期评估数据安全风险

2. 数据收集最小化
   ├── 只收集必要的数据
   ├── 明确告知收集目的
   └── 获得用户同意

3. 用户数据删除权
   ├── 支持用户申请删除数据
   ├── 15个工作日内处理完成
   └── 删除后不可恢复

4. 数据跨境传输
   ├── 通过安全评估
   ├── 获得用户同意
   └── 签订标准合同
```

### 8.2 个人信息保护法合规

```java
/**
 * 隐私政策同意服务
 */
@Service
public class PrivacyConsentService {

    /**
     * 记录用户同意
     */
    public void recordConsent(Long userId, String consentType, String version) {
        PrivacyConsent consent = new PrivacyConsent();
        consent.setUserId(userId);
        consent.setConsentType(consentType);  // PRIVACY_POLICY, USER_AGREEMENT, MARKETING
        consent.setVersion(version);
        consent.setConsentTime(LocalDateTime.now());
        consent.setIp(ServletUtil.getClientIP());
        consent.setUserAgent(ServletUtil.getRequest().getHeader("User-Agent"));

        privacyConsentRepository.save(consent);
    }

    /**
     * 检查是否已同意
     */
    public boolean hasConsented(Long userId, String consentType) {
        return privacyConsentRepository.existsByUserIdAndConsentType(userId, consentType);
    }

    /**
     * 用户撤回同意
     */
    public void withdrawConsent(Long userId, String consentType) {
        privacyConsentRepository.updateStatus(userId, consentType, ConsentStatus.WITHDRAWN);

        // 如果是营销同意，停止营销推送
        if ("MARKETING".equals(consentType)) {
            marketingService.stopMarketing(userId);
        }
    }
}
```

### 8.3 等级保护

```
等保二级合规要求：

1. 安全物理环境
   ├── 机房物理访问控制
   ├── 防盗窃、防破坏
   ├── 防雷击、防火、防水
   └── 温湿度控制

2. 安全通信网络
   ├── 网络架构安全
   ├── 通信传输加密
   └── 网络边界防护

3. 安全区域边界
   ├── 边界防护
   ├── 访问控制
   ├── 入侵防范
   └── 安全审计

4. 安全计算环境
   ├── 身份鉴别
   ├── 访问控制
   ├── 安全审计
   ├── 入侵防范
   └── 数据完整性、保密性

5. 安全管理中心
   ├── 系统管理
   ├── 审计管理
   └── 安全管理
```

---

## 9. 应急响应

### 9.1 安全事件分类

| 级别 | 类型 | 响应时间 | 影响范围 |
|------|------|---------|---------|
| P0 | 数据泄露、系统被入侵 | 15分钟 | 全系统 |
| P1 | DDoS攻击、服务不可用 | 30分钟 | 核心业务 |
| P2 | 漏洞利用、异常访问 | 1小时 | 部分功能 |
| P3 | 可疑行为、安全告警 | 4小时 | 单点 |

### 9.2 应急响应流程

```
安全事件响应流程：

┌─────────────┐
│ 1. 事件发现 │ ──> 监控告警 / 用户报告 / 安全扫描
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 2. 初步评估 │ ──> 确定事件级别 / 影响范围
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 3. 应急处置 │ ──> 隔离 / 限制 / 修复
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 4. 根因分析 │ ──> 溯源 / 分析 / 定位
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 5. 恢复加固 │ ──> 修复漏洞 / 加固防护
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 6. 总结报告 │ ──> 事件报告 / 改进措施
└─────────────┘
```

### 9.3 应急处置脚本

```bash
#!/bin/bash
# scripts/security-incident-response.sh

# 封禁恶意IP
block_ip() {
    local ip=$1
    iptables -A INPUT -s $ip -j DROP
    echo "[$(date)] Blocked IP: $ip" >> /var/log/security-response.log
}

# 限制访问频率
rate_limit() {
    local port=$1
    local limit=$2
    iptables -A INPUT -p tcp --dport $port -m limit --limit $limit -j ACCEPT
    iptables -A INPUT -p tcp --dport $port -j DROP
}

# 紧急下线服务
take_down_service() {
    local service=$1
    kubectl scale deployment $service -n community --replicas=0
    echo "[$(date)] Service taken down: $service" >> /var/log/security-response.log
}

# 隔离Pod
isolate_pod() {
    local pod=$1
    kubectl exec $pod -n community -- /bin/sh -c "iptables -A INPUT -j DROP; iptables -A OUTPUT -j DROP"
    echo "[$(date)] Pod isolated: $pod" >> /var/log/security-response.log
}

# 导出日志
export_logs() {
    local incident_id=$1
    mkdir -p /data/incidents/$incident_id
    kubectl logs --all-containers -n community --since=24h > /data/incidents/$incident_id/all-logs.txt
    kubectl get events -n community > /data/incidents/$incident_id/events.txt
}

# 主流程
case "$1" in
    block-ip)
        block_ip $2
        ;;
    rate-limit)
        rate_limit $2 $3
        ;;
    take-down)
        take_down_service $2
        ;;
    isolate)
        isolate_pod $2
        ;;
    export-logs)
        export_logs $2
        ;;
    *)
        echo "Usage: $0 {block-ip|rate-limit|take-down|isolate|export-logs} [args]"
        exit 1
        ;;
esac
```

---

## 附录

### 附录A：安全检查清单

```
上线前安全检查：

□ 代码安全扫描（SonarQube）
□ 依赖漏洞检查（OWASP Dependency-Check）
□ 敏感信息扫描（GitLeaks）
□ SQL注入测试
□ XSS漏洞测试
□ CSRF防护验证
□ 接口权限验证
□ 数据加密验证
□ 日志脱敏验证
□ 安全头配置验证
```

### 附录B：安全文档修订记录

| 版本 | 日期 | 修订人 | 修订内容 |
|------|------|--------|---------|
| v1.0 | 2026-04-01 | 安全团队 | 初始版本 |

---

> **文档结束**
