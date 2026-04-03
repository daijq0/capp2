# Java 编码规范

> 适用范围：后端服务（Spring Boot + MyBatis-Plus / JPA）
> Java版本：17+
> 构建工具：Maven / Gradle

---

## 1. 命名规范

### 1.1 包命名
```
全部小写，以反域名开头，单词间不使用分隔符
com.community.app.模块名.层级名

示例：
com.community.app.order.controller
com.community.app.order.service
com.community.app.order.service.impl
com.community.app.order.mapper
com.community.app.order.entity
com.community.app.order.dto
com.community.app.order.vo
com.community.app.order.enums
com.community.app.order.config
com.community.app.order.util
com.community.app.order.exception
com.community.app.order.constant
```

### 1.2 类命名
```
大驼峰（PascalCase），使用名词或名词短语

Controller类    → XxxController        如 OrderController
Service接口     → XxxService           如 OrderService
Service实现     → XxxServiceImpl       如 OrderServiceImpl
Mapper接口      → XxxMapper            如 OrderMapper
实体类          → Xxx                  如 Order, OrderItem
DTO类           → XxxDTO               如 OrderCreateDTO
VO类            → XxxVO                如 OrderDetailVO
Query类         → XxxQuery             如 OrderPageQuery
枚举类          → XxxEnum              如 OrderStatusEnum
常量类          → XxxConstant          如 OrderConstant
工具类          → XxxUtil / XxxUtils   如 DateUtil, StringUtils
异常类          → XxxException         如 BusinessException
配置类          → XxxConfig            如 RedisConfig
拦截器          → XxxInterceptor       如 AuthInterceptor
过滤器          → XxxFilter            如 CorsFilter
监听器          → XxxListener          如 OrderEventListener
切面类          → XxxAspect            如 LogAspect
```

### 1.3 方法命名
```
小驼峰（camelCase），使用动词或动词短语

获取单个对象    → getXxx / findXxx      如 getOrderById
获取列表        → listXxx / findXxxList  如 listOrdersByUserId
分页查询        → pageXxx               如 pageOrders
获取数量        → countXxx              如 countPendingOrders
判断布尔        → isXxx / hasXxx        如 isExpired, hasPermission
新增            → createXxx / addXxx    如 createOrder
修改            → updateXxx             如 updateOrderStatus
删除            → deleteXxx / removeXxx 如 deleteOrder
保存(增或改)    → saveXxx               如 saveOrder
转换            → convertToXxx / toXxx  如 convertToVO
验证            → validateXxx           如 validateOrderParams
处理            → handleXxx / processXxx 如 handlePayCallback
发送            → sendXxx               如 sendNotification
```

### 1.4 变量命名
```
小驼峰（camelCase）

普通变量        → 有意义的描述性名称      如 orderCount, userName
布尔变量        → is/has/can/should前缀   如 isValid, hasPermission
集合变量        → 复数或List/Map/Set后缀  如 orders, orderList, orderMap
常量            → 全大写，下划线分隔       如 MAX_RETRY_COUNT, DEFAULT_PAGE_SIZE
```

### 1.5 数据库相关命名
```
表名            → 小写下划线，t_ 前缀可选   如 t_order, t_order_item, user
字段名          → 小写下划线               如 order_id, create_time, is_deleted
索引            → idx_表名_字段名          如 idx_order_user_id
唯一索引        → uk_表名_字段名           如 uk_user_phone
```

---

## 2. 代码格式

### 2.1 基本格式
```java
// 缩进：4个空格，禁止使用Tab
// 行宽：不超过120个字符
// 大括号：K&R风格（左括号不换行）

public class OrderService {

    public Order createOrder(OrderCreateDTO dto) {
        if (dto == null) {
            throw new IllegalArgumentException("参数不能为空");
        }
        // 业务逻辑
    }
}
```

### 2.2 空行规则
```java
// 类的第一个成员前不空行
// 方法之间空一行
// 逻辑段落之间空一行
// import分组之间空一行（java → javax → third-party → project）

import java.util.List;
import java.util.Map;

import javax.validation.Valid;

import org.springframework.web.bind.annotation.*;

import com.community.app.order.dto.OrderCreateDTO;
```

### 2.3 注释规范
```java
/**
 * 订单服务 — 处理订单的创建、查询、状态变更等核心业务
 *
 * @author zhangsan
 * @since 2026-03-31
 */
public class OrderServiceImpl implements OrderService {

    /**
     * 创建订单
     *
     * @param dto 订单创建参数
     * @return 订单ID
     * @throws BusinessException 库存不足时抛出
     */
    public Long createOrder(OrderCreateDTO dto) {
        // 1. 校验商品库存
        validateStock(dto.getItems());

        // 2. 计算价格（原价 - 优惠 + 配送费）
        OrderPriceResult price = calculatePrice(dto);

        // TODO: 后续接入风控系统
        // FIXME: 高并发下存在超卖风险，需加分布式锁
    }
}
```

---

## 3. 项目分层架构

### 3.1 标准分层
```
controller  → 接收请求，参数校验，调用service，返回结果
service     → 业务逻辑层（接口 + impl实现）
mapper      → 数据访问层（MyBatis接口）
entity      → 数据库实体（与表一一对应）
dto         → 数据传输对象（接收前端参数）
vo          → 视图对象（返回前端数据）
query       → 查询参数对象（分页/筛选条件）
enums       → 枚举类
constant    → 常量类
config      → 配置类
util        → 工具类
exception   → 异常类
```

### 3.2 层级调用规则
```
Controller → Service → Mapper
                    → 其他Service（允许Service间相互调用）
                    → 外部API Client

禁止：
- Controller 直接调用 Mapper
- Controller 包含业务逻辑
- Entity 直接暴露给前端（必须通过VO/DTO转换）
- 循环依赖（A→B→A）
```

---

## 4. Controller 规范

```java
@RestController
@RequestMapping("/api/v1/orders")
@RequiredArgsConstructor
@Tag(name = "订单管理", description = "订单相关接口")
public class OrderController {

    private final OrderService orderService;

    /**
     * 创建订单
     */
    @PostMapping
    @Operation(summary = "创建订单")
    public Result<Long> createOrder(@RequestBody @Valid OrderCreateDTO dto) {
        Long orderId = orderService.createOrder(dto);
        return Result.success(orderId);
    }

    /**
     * 分页查询订单
     */
    @GetMapping
    @Operation(summary = "分页查询订单列表")
    public Result<PageResult<OrderVO>> pageOrders(@Valid OrderPageQuery query) {
        return Result.success(orderService.pageOrders(query));
    }

    /**
     * 获取订单详情
     */
    @GetMapping("/{id}")
    @Operation(summary = "获取订单详情")
    public Result<OrderDetailVO> getOrderDetail(@PathVariable Long id) {
        return Result.success(orderService.getOrderDetail(id));
    }

    /**
     * 取消订单
     */
    @PutMapping("/{id}/cancel")
    @Operation(summary = "取消订单")
    public Result<Void> cancelOrder(@PathVariable Long id) {
        orderService.cancelOrder(id);
        return Result.success();
    }

    /**
     * 删除订单
     */
    @DeleteMapping("/{id}")
    @Operation(summary = "删除订单")
    public Result<Void> deleteOrder(@PathVariable Long id) {
        orderService.deleteOrder(id);
        return Result.success();
    }
}
```

### 4.1 Controller 规则
```
1. 使用 @RestController，不使用 @Controller + @ResponseBody
2. 统一路径前缀 /api/v1/模块名（RESTful风格）
3. 使用 @RequiredArgsConstructor 构造器注入，不使用 @Autowired
4. 参数使用 @Valid 校验，不在Controller中手写校验逻辑
5. 返回统一响应包装类 Result<T>
6. 不包含业务逻辑，仅做参数接收/转发/返回
7. HTTP方法语义正确：GET查询、POST创建、PUT更新、DELETE删除
```

---

## 5. Service 规范

```java
// 接口定义
public interface OrderService {
    Long createOrder(OrderCreateDTO dto);
    PageResult<OrderVO> pageOrders(OrderPageQuery query);
    OrderDetailVO getOrderDetail(Long id);
    void cancelOrder(Long id);
}

// 实现类
@Service
@RequiredArgsConstructor
@Slf4j
public class OrderServiceImpl implements OrderService {

    private final OrderMapper orderMapper;
    private final OrderItemMapper orderItemMapper;
    private final ProductService productService;
    private final CouponService couponService;

    @Override
    @Transactional(rollbackFor = Exception.class)
    public Long createOrder(OrderCreateDTO dto) {
        // 1. 校验商品库存
        List<ProductStock> stocks = productService.checkStock(dto.getItems());

        // 2. 计算价格
        OrderPriceResult priceResult = calculatePrice(dto, stocks);

        // 3. 创建订单主表
        Order order = buildOrder(dto, priceResult);
        orderMapper.insert(order);

        // 4. 创建订单明细
        List<OrderItem> items = buildOrderItems(order.getId(), dto.getItems(), stocks);
        orderItemMapper.insertBatch(items);

        // 5. 扣减库存
        productService.deductStock(dto.getItems());

        // 6. 使用优惠券
        if (dto.getCouponId() != null) {
            couponService.useCoupon(dto.getCouponId(), order.getId());
        }

        log.info("订单创建成功, orderId={}, userId={}, amount={}",
                order.getId(), dto.getUserId(), order.getPayAmount());

        return order.getId();
    }

    private OrderPriceResult calculatePrice(OrderCreateDTO dto, List<ProductStock> stocks) {
        // 价格计算逻辑
    }
}
```

### 5.1 Service 规则
```
1. 定义接口，提供impl实现
2. 使用 @Transactional(rollbackFor = Exception.class)，显式声明回滚异常
3. 只读方法使用 @Transactional(readOnly = true)
4. Service间允许调用，但避免循环依赖
5. 核心业务方法添加日志（方法入口参数、关键分支、执行结果）
6. 私有方法抽取复杂逻辑，保持主方法清晰
7. 不在Service层拼SQL，复杂查询交给Mapper层
```

---

## 6. Entity / DTO / VO 规范

### 6.1 Entity（数据库实体）
```java
@Data
@TableName("t_order")
public class Order {

    @TableId(type = IdType.ASSIGN_ID)
    private Long id;

    private Long userId;

    private String orderNo;

    private Integer status;

    private BigDecimal totalAmount;

    private BigDecimal payAmount;

    private BigDecimal deliveryFee;

    private String remark;

    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;

    @TableLogic
    private Integer deleted;
}
```

### 6.2 DTO（接收前端参数）
```java
@Data
public class OrderCreateDTO {

    @NotNull(message = "用户ID不能为空")
    private Long userId;

    @NotNull(message = "门店ID不能为空")
    private Long storeId;

    @NotEmpty(message = "商品列表不能为空")
    @Size(max = 50, message = "单次最多下单50个商品")
    @Valid
    private List<OrderItemDTO> items;

    private Long couponId;

    @NotNull(message = "配送方式不能为空")
    private Integer deliveryType;

    private Long addressId;

    @Size(max = 200, message = "备注不超过200字")
    private String remark;
}
```

### 6.3 VO（返回前端数据）
```java
@Data
public class OrderDetailVO {

    private Long id;

    private String orderNo;

    private String statusName;

    private Integer status;

    private BigDecimal totalAmount;

    private BigDecimal payAmount;

    private BigDecimal discountAmount;

    private BigDecimal deliveryFee;

    private String remark;

    private List<OrderItemVO> items;

    private AddressVO address;

    private DeliveryVO delivery;

    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")
    private LocalDateTime createTime;
}
```

### 6.4 规则
```
1. Entity 与数据库表一一对应，字段名与列名映射（驼峰 ↔ 下划线自动转换）
2. DTO 用于接收前端参数，添加 @Valid 校验注解
3. VO 用于返回前端数据，只包含前端需要的字段
4. 禁止 Entity 直接作为API的请求/响应参数
5. 使用 @Data (Lombok) 简化 getter/setter
6. 金额字段统一使用 BigDecimal，禁止使用 float/double
7. 时间字段统一使用 LocalDateTime/LocalDate
8. 日期格式化使用 @JsonFormat
9. 枚举值在VO中同时返回code和name
```

---

## 7. Mapper 规范

```java
@Mapper
public interface OrderMapper extends BaseMapper<Order> {

    /**
     * 按用户分页查询订单（自定义SQL）
     */
    @Select("""
        SELECT o.*, s.store_name
        FROM t_order o
        LEFT JOIN t_store s ON o.store_id = s.id
        WHERE o.user_id = #{userId}
          AND o.deleted = 0
        ORDER BY o.create_time DESC
    """)
    IPage<OrderVO> pageByUserId(IPage<?> page, @Param("userId") Long userId);
}
```

### 7.1 XML方式（复杂查询推荐）
```xml
<!-- OrderMapper.xml -->
<mapper namespace="com.community.app.order.mapper.OrderMapper">

    <resultMap id="orderDetailMap" type="OrderDetailVO">
        <id column="id" property="id"/>
        <result column="order_no" property="orderNo"/>
        <collection property="items" ofType="OrderItemVO">
            <id column="item_id" property="id"/>
            <result column="product_name" property="productName"/>
        </collection>
    </resultMap>

    <select id="getOrderDetail" resultMap="orderDetailMap">
        SELECT o.id, o.order_no, o.status, o.pay_amount,
               oi.id AS item_id, oi.product_name, oi.quantity, oi.price
        FROM t_order o
        LEFT JOIN t_order_item oi ON o.id = oi.order_id
        WHERE o.id = #{id} AND o.deleted = 0
    </select>

    <!-- 动态条件查询 -->
    <select id="pageOrders" resultType="OrderVO">
        SELECT id, order_no, status, pay_amount, create_time
        FROM t_order
        <where>
            deleted = 0
            <if test="query.userId != null">
                AND user_id = #{query.userId}
            </if>
            <if test="query.status != null">
                AND status = #{query.status}
            </if>
            <if test="query.startTime != null">
                AND create_time &gt;= #{query.startTime}
            </if>
            <if test="query.endTime != null">
                AND create_time &lt;= #{query.endTime}
            </if>
        </where>
        ORDER BY create_time DESC
    </select>

</mapper>
```

### 7.2 规则
```
1. 继承 BaseMapper<T>（MyBatis-Plus），单表CRUD直接使用内置方法
2. 简单查询使用注解SQL，复杂查询使用XML
3. 禁止在Mapper方法中编写业务逻辑
4. 参数超过1个时使用 @Param 注解
5. 禁止 SELECT *，明确指定需要的列
6. 必须添加 deleted = 0 条件（逻辑删除）
7. 批量操作使用 insertBatch / updateBatch，避免循环单条操作
8. 大数据量查询必须分页，禁止全表扫描
```

---

## 8. 统一响应与异常处理

### 8.1 统一响应类
```java
@Data
public class Result<T> {

    private int code;
    private String message;
    private T data;
    private long timestamp;

    public static <T> Result<T> success() {
        return success(null);
    }

    public static <T> Result<T> success(T data) {
        Result<T> result = new Result<>();
        result.setCode(200);
        result.setMessage("success");
        result.setData(data);
        result.setTimestamp(System.currentTimeMillis());
        return result;
    }

    public static <T> Result<T> fail(int code, String message) {
        Result<T> result = new Result<>();
        result.setCode(code);
        result.setMessage(message);
        result.setTimestamp(System.currentTimeMillis());
        return result;
    }
}
```

### 8.2 业务异常
```java
@Getter
public class BusinessException extends RuntimeException {

    private final int code;

    public BusinessException(String message) {
        super(message);
        this.code = 400;
    }

    public BusinessException(int code, String message) {
        super(message);
        this.code = code;
    }

    public BusinessException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.code = errorCode.getCode();
    }
}
```

### 8.3 错误码枚举
```java
@Getter
@AllArgsConstructor
public enum ErrorCode {

    // 通用错误 1000-1999
    PARAM_ERROR(1001, "参数错误"),
    UNAUTHORIZED(1002, "未登录"),
    FORBIDDEN(1003, "无权限"),
    NOT_FOUND(1004, "资源不存在"),

    // 订单错误 2000-2999
    ORDER_NOT_FOUND(2001, "订单不存在"),
    ORDER_STATUS_ERROR(2002, "订单状态异常"),
    ORDER_CANCEL_TIMEOUT(2003, "超过可取消时间"),

    // 商品错误 3000-3999
    PRODUCT_NOT_FOUND(3001, "商品不存在"),
    PRODUCT_OFF_SHELF(3002, "商品已下架"),
    STOCK_NOT_ENOUGH(3003, "库存不足"),

    // 支付错误 4000-4999
    PAY_FAILED(4001, "支付失败"),
    PAY_TIMEOUT(4002, "支付超时");

    private final int code;
    private final String message;
}
```

### 8.4 全局异常处理
```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public Result<Void> handleBusinessException(BusinessException e) {
        log.warn("业务异常: code={}, message={}", e.getCode(), e.getMessage());
        return Result.fail(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Result<Void> handleValidException(MethodArgumentNotValidException e) {
        String message = e.getBindingResult().getFieldErrors().stream()
                .map(FieldError::getDefaultMessage)
                .collect(Collectors.joining("; "));
        log.warn("参数校验失败: {}", message);
        return Result.fail(1001, message);
    }

    @ExceptionHandler(Exception.class)
    public Result<Void> handleException(Exception e) {
        log.error("系统异常", e);
        return Result.fail(500, "系统繁忙，请稍后重试");
    }
}
```

---

## 9. 枚举规范

```java
@Getter
@AllArgsConstructor
public enum OrderStatusEnum {

    PENDING_PAY(0, "待支付"),
    PENDING_ACCEPT(1, "待接单"),
    PREPARING(2, "制作中"),
    DELIVERING(3, "配送中"),
    COMPLETED(4, "已完成"),
    CANCELLED(5, "已取消"),
    REFUNDING(6, "退款中"),
    REFUNDED(7, "已退款");

    private final int code;
    private final String desc;

    public static OrderStatusEnum of(int code) {
        for (OrderStatusEnum status : values()) {
            if (status.code == code) {
                return status;
            }
        }
        throw new IllegalArgumentException("未知订单状态: " + code);
    }
}
```

---

## 10. 日志规范

```java
@Slf4j
public class OrderServiceImpl {

    public Long createOrder(OrderCreateDTO dto) {
        log.info("[创建订单] 开始, userId={}, itemCount={}", dto.getUserId(), dto.getItems().size());

        try {
            // 业务逻辑...
            log.info("[创建订单] 成功, orderId={}, amount={}", order.getId(), order.getPayAmount());
            return order.getId();

        } catch (BusinessException e) {
            log.warn("[创建订单] 业务异常, userId={}, error={}", dto.getUserId(), e.getMessage());
            throw e;

        } catch (Exception e) {
            log.error("[创建订单] 系统异常, userId={}", dto.getUserId(), e);
            throw new BusinessException("创建订单失败");
        }
    }
}
```

### 10.1 日志规则
```
1. 使用 @Slf4j (Lombok)，不直接创建 Logger
2. 使用占位符 {}，不使用字符串拼接
3. 日志级别正确使用：
   - ERROR：系统异常、不可预期的错误
   - WARN：业务异常、可预期的告警
   - INFO：关键业务流程、方法入口出口
   - DEBUG：调试信息（生产环境关闭）
4. 禁止打印敏感信息（密码、身份证、银行卡号等）
5. 异常日志必须包含堆栈：log.error("msg", e) 而不是 log.error("msg: " + e.getMessage())
6. 每条日志包含业务标识（如 orderId, userId）便于排查
```

---

## 11. 安全规范

```
1. SQL注入防护：
   - 使用参数化查询（#{} 占位符），禁止使用 ${} 拼接SQL
   - 动态排序字段使用白名单校验

2. XSS防护：
   - 使用 @JsonDeserialize 或过滤器统一转义HTML特殊字符
   - 富文本内容使用白名单过滤（如 jsoup）

3. 接口安全：
   - 使用 JWT Token 认证
   - 敏感接口添加权限注解 @PreAuthorize / 自定义权限注解
   - 接口限流（使用 @RateLimiter 或 Redis + Lua）
   - 幂等性保证（使用唯一请求ID或Token机制）

4. 数据安全：
   - 密码使用 BCrypt 加密存储
   - 手机号/身份证等敏感字段加密存储
   - 返回前端时脱敏处理（手机号中间4位用****替换）
   - 数据库连接信息使用配置中心/环境变量，不硬编码

5. 文件上传：
   - 校验文件类型（白名单校验MIME类型和后缀名）
   - 限制文件大小
   - 文件存储使用随机文件名，禁止使用原始文件名
   - 图片文件上传后进行压缩/重生成
```

---

## 12. 数据库规范

```
1. 建表规范：
   - 每张表必须有主键（推荐雪花算法ID）
   - 必须有 create_time, update_time 字段
   - 使用逻辑删除 deleted 字段（0未删除/1已删除）
   - 字段使用 NOT NULL + DEFAULT 值，减少 NULL 值
   - 金额使用 DECIMAL(10,2)，禁止使用 FLOAT/DOUBLE
   - 字符串字段使用 VARCHAR 并指定合理长度
   - 添加适当索引（查询条件字段、外键关联字段、排序字段）
   - 表名和字段名添加 COMMENT 注释

2. 查询规范：
   - 禁止 SELECT *
   - 分页查询必须指定 LIMIT
   - IN 查询列表不超过 1000 个
   - 避免在 WHERE 条件字段上使用函数
   - JOIN 不超过 3 张表
   - 大表查询必须走索引

3. 事务规范：
   - 事务尽量小（只包含必须的数据库操作）
   - 避免在事务中调用外部服务（HTTP/MQ等）
   - 分布式事务使用 Seata 或消息最终一致性
```

---

## 13. 接口版本与RESTful规范

```
URL格式：/api/v{版本号}/{资源名}

GET    /api/v1/orders          → 查询订单列表
GET    /api/v1/orders/{id}     → 查询订单详情
POST   /api/v1/orders          → 创建订单
PUT    /api/v1/orders/{id}     → 更新订单
DELETE /api/v1/orders/{id}     → 删除订单
PUT    /api/v1/orders/{id}/cancel  → 取消订单（状态变更用动词子路径）

HTTP状态码：
200 → 成功
201 → 创建成功
400 → 参数错误
401 → 未认证
403 → 无权限
404 → 资源不存在
500 → 服务器内部错误
```

---

## 14. 配置文件规范

```yaml
# application.yml 结构
spring:
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}

---
# application-dev.yml   → 开发环境
# application-test.yml  → 测试环境
# application-prod.yml  → 生产环境

# 配置规则：
# 1. 敏感配置使用环境变量或配置中心（Nacos/Apollo）
# 2. 不同环境的配置通过 profile 隔离
# 3. 自定义配置统一前缀：app.xxx
# 4. 配置项添加注释说明
app:
  order:
    cancel-timeout: 30m         # 未支付自动取消时间
    max-items-per-order: 50     # 单笔订单最大商品数
  upload:
    max-file-size: 10MB         # 单文件最大大小
    allowed-types: jpg,jpeg,png,gif,mp4  # 允许的文件类型
```

---

## 15. 单元测试规范

```java
@SpringBootTest
@Transactional  // 测试完自动回滚
class OrderServiceImplTest {

    @Autowired
    private OrderService orderService;

    @MockBean
    private ProductService productService;

    @Test
    @DisplayName("创建订单 - 正常流程")
    void createOrder_success() {
        // Given
        OrderCreateDTO dto = buildCreateDTO();
        when(productService.checkStock(anyList()))
                .thenReturn(buildStockList());

        // When
        Long orderId = orderService.createOrder(dto);

        // Then
        assertNotNull(orderId);
        verify(productService).deductStock(anyList());
    }

    @Test
    @DisplayName("创建订单 - 库存不足抛出异常")
    void createOrder_stockNotEnough() {
        // Given
        OrderCreateDTO dto = buildCreateDTO();
        when(productService.checkStock(anyList()))
                .thenThrow(new BusinessException(ErrorCode.STOCK_NOT_ENOUGH));

        // When & Then
        assertThrows(BusinessException.class, () -> orderService.createOrder(dto));
    }

    private OrderCreateDTO buildCreateDTO() {
        // 构建测试数据
    }
}
```

### 15.1 测试规则
```
1. 测试类名：被测类名 + Test
2. 测试方法命名：被测方法名_测试场景（如 createOrder_stockNotEnough）
3. 使用 @DisplayName 添加中文描述
4. 遵循 Given-When-Then 模式
5. 每个测试方法只测一种场景
6. 使用 @MockBean 模拟外部依赖
7. 关键业务方法必须有单元测试覆盖
8. 测试覆盖率目标：核心业务代码 ≥ 80%
```
