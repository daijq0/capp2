# 社区商户自定义APP平台 — 测试策略文档

> **版本**: v1.0
> **日期**: 2026-04-01
> **文档状态**: 正式发布
> **编制依据**: RequirementsDocument.md、design.md

---

## 目录

- [1. 测试策略概述](#1-测试策略概述)
- [2. 测试类型与方法](#2-测试类型与方法)
- [3. 单元测试规范](#3-单元测试规范)
- [4. 集成测试规范](#4-集成测试规范)
- [5. 接口测试规范](#5-接口测试规范)
- [6. 端到端测试](#6-端到端测试)
- [7. 性能测试](#7-性能测试)
- [8. 安全测试](#8-安全测试)
- [9. 测试用例设计](#9-测试用例设计)
- [10. 测试环境管理](#10-测试环境管理)

---

## 1. 测试策略概述

### 1.1 测试金字塔

```
测试金字塔：

                    ┌─────────────┐
                    │   E2E测试   │  ← 少量：核心业务流程
                    │   (UI层)    │     自动化测试覆盖
                ┌───┴─────────────┴───┐
                │     集成测试        │  ← 中量：API接口测试
                │    (Service层)      │     服务间集成测试
            ┌───┴─────────────────────┴───┐
            │         单元测试            │  ← 大量：逻辑单元
            │       (Unit层)             │     代码级测试
            └─────────────────────────────┘

测试覆盖率目标：
├── 单元测试：代码覆盖率 ≥ 80%
├── 集成测试：核心接口覆盖率 100%
└── E2E测试：核心业务流程覆盖率 100%
```

### 1.2 测试范围矩阵

| 测试层级 | 测试类型 | 覆盖范围 | 执行频率 | 责任人 |
|---------|---------|---------|---------|--------|
| 单元测试 | 白盒测试 | 业务逻辑、工具类 | 每次提交 | 开发 |
| 集成测试 | 灰盒测试 | 服务集成、数据访问 | 每次构建 | 开发 |
| 接口测试 | 黑盒测试 | API接口 | 每次构建 | 测试 |
| E2E测试 | 黑盒测试 | 核心业务流程 | 每日构建 | 测试 |
| 性能测试 | 黑盒测试 | 系统性能 | 每周/发版前 | 测试 |
| 安全测试 | 黑盒测试 | 系统安全 | 每月/发版前 | 安全团队 |
| 兼容性测试 | 黑盒测试 | 多端兼容 | 发版前 | 测试 |

### 1.3 测试工具栈

| 类别 | 工具 | 用途 |
|------|------|------|
| 单元测试 | JUnit 5 + Mockito | Java单元测试 |
| 集成测试 | Spring Boot Test + Testcontainers | 集成测试 |
| 接口测试 | Postman + Newman | API测试 |
| E2E测试 | Playwright / Cypress | UI自动化测试 |
| 性能测试 | JMeter / Gatling | 压力测试 |
| 安全测试 | OWASP ZAP / Burp Suite | 安全扫描 |
| 代码覆盖 | JaCoCo | 代码覆盖率 |
| 测试报告 | Allure | 测试报告生成 |

---

## 2. 测试类型与方法

### 2.1 功能测试

```
功能测试范围：

1. 用户端功能测试
   ├── 用户注册/登录
   ├── 商品浏览/搜索
   ├── 购物车管理
   ├── 订单创建/支付
   ├── 订单查询/取消
   ├── 评价管理
   └── 会员中心

2. 商户端功能测试
   ├── 商户入驻/登录
   ├── 商品管理
   ├── 订单处理
   ├── 库存管理
   ├── 营销活动
   ├── 数据统计
   └── 财务管理

3. 多业态适配测试
   ├── 餐饮业态
   ├── 服饰业态
   └── 零售业态
```

### 2.2 非功能测试

```
非功能测试范围：

1. 性能测试
   ├── 负载测试
   ├── 压力测试
   ├── 并发测试
   └── 稳定性测试

2. 安全测试
   ├── 渗透测试
   ├── 漏洞扫描
   ├── 权限测试
   └── 数据安全测试

3. 兼容性测试
   ├── 浏览器兼容（Chrome/Firefox/Safari/Edge）
   ├── 移动端兼容（iOS 14+/Android 8+）
   └── 屏幕适配（不同分辨率）

4. 易用性测试
   ├── 界面友好性
   ├── 操作便捷性
   └── 错误提示准确性
```

---

## 3. 单元测试规范

### 3.1 测试命名规范

```java
/**
 * 单元测试命名规范
 *
 * 类命名: {被测类名}Test
 * 方法命名: {方法名}_{测试场景}_{预期结果}
 *
 * 示例:
 * - createOrder_success
 * - createOrder_stockNotEnough_throwException
 * - calculatePrice_withDiscount_returnDiscountedPrice
 */
@DisplayName("订单服务测试")
class OrderServiceTest {

    @Test
    @DisplayName("创建订单 - 成功场景")
    void createOrder_success() {
        // Given: 准备测试数据
        OrderDTO orderDTO = OrderDTO.builder()
            .merchantId(1L)
            .userId(1L)
            .items(List.of(new OrderItemDTO(1L, 2)))
            .build();

        when(productService.checkStock(any())).thenReturn(true);
        when(orderMapper.insert(any())).thenReturn(1);

        // When: 执行测试方法
        OrderVO result = orderService.createOrder(orderDTO);

        // Then: 验证结果
        assertThat(result).isNotNull();
        assertThat(result.getOrderNo()).isNotBlank();
        verify(orderMapper, times(1)).insert(any());
    }

    @Test
    @DisplayName("创建订单 - 库存不足 - 抛出异常")
    void createOrder_stockNotEnough_throwException() {
        // Given
        OrderDTO orderDTO = OrderDTO.builder()
            .merchantId(1L)
            .userId(1L)
            .items(List.of(new OrderItemDTO(1L, 100)))
            .build();

        when(productService.checkStock(any())).thenReturn(false);

        // When & Then
        assertThatThrownBy(() -> orderService.createOrder(orderDTO))
            .isInstanceOf(BusinessException.class)
            .hasMessageContaining("库存不足");
    }
}
```

### 3.2 测试数据准备

```java
/**
 * 测试数据构建器
 */
public class OrderTestDataBuilder {

    public static OrderDTO.OrderDTOBuilder defaultOrderDTO() {
        return OrderDTO.builder()
            .merchantId(1L)
            .storeId(1L)
            .userId(1L)
            .orderType(OrderType.DELIVERY)
            .items(List.of(defaultOrderItemDTO().build()))
            .addressId(1L);
    }

    public static OrderItemDTO.OrderItemDTOBuilder defaultOrderItemDTO() {
        return OrderItemDTO.builder()
            .productId(1L)
            .skuId(1L)
            .quantity(2)
            .price(new BigDecimal("28.00"));
    }

    public static Order defaultOrder() {
        Order order = new Order();
        order.setId(1L);
        order.setOrderNo("O202604010001");
        order.setMerchantId(1L);
        order.setUserId(1L);
        order.setStatus(OrderStatus.PENDING);
        order.setTotalAmount(new BigDecimal("56.00"));
        return order;
    }
}

// 使用示例
@Test
void testWithBuilder() {
    OrderDTO orderDTO = OrderTestDataBuilder.defaultOrderDTO()
        .userId(2L)  // 覆盖特定字段
        .build();
}
```

### 3.3 Mock规范

```java
/**
 * Mock使用规范
 */
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private OrderMapper orderMapper;

    @Mock
    private ProductService productService;

    @Mock
    private InventoryService inventoryService;

    @InjectMocks
    private OrderServiceImpl orderService;

    @Test
    @DisplayName("Mock返回值示例")
    void mockReturnValue() {
        // 单个返回值
        when(orderMapper.selectById(1L)).thenReturn(OrderTestDataBuilder.defaultOrder());

        // 多个返回值（按顺序）
        when(orderMapper.selectById(any()))
            .thenReturn(order1)
            .thenReturn(order2);

        // 抛出异常
        when(orderMapper.selectById(-1L))
            .thenThrow(new RuntimeException("数据库异常"));

        // 无返回值方法
        doNothing().when(orderMapper).deleteById(1L);

        // 验证调用
        verify(orderMapper, times(1)).selectById(1L);
        verify(orderMapper, never()).deleteById(any());
    }

    @Test
    @DisplayName("参数匹配器")
    void argumentMatchers() {
        // 任意参数
        when(orderMapper.selectById(any())).thenReturn(order);

        // 条件匹配
        when(orderMapper.selectById(argThat(id -> id > 0)))
            .thenReturn(order);

        // 多参数匹配
        when(orderMapper.selectByMerchantAndStatus(eq(1L), any()))
            .thenReturn(List.of(order));
    }
}
```

### 3.4 测试覆盖率配置

```xml
<!-- pom.xml - JaCoCo配置 -->
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.11</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
        <execution>
            <id>check</id>
            <goals>
                <goal>check</goal>
            </goals>
            <configuration>
                <rules>
                    <rule>
                        <element>PACKAGE</element>
                        <limits>
                            <limit>
                                <counter>LINE</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.80</minimum>
                            </limit>
                            <limit>
                                <counter>BRANCH</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.70</minimum>
                            </limit>
                        </limits>
                    </rule>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

---

## 4. 集成测试规范

### 4.1 Spring Boot集成测试

```java
/**
 * 集成测试基类
 */
@SpringBootTest(classes = CommunityApplication.class)
@AutoConfigureMockMvc
@Testcontainers
@ActiveProfiles("test")
public abstract class BaseIntegrationTest {

    @Container
    protected static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
        .withDatabaseName("community_test")
        .withUsername("test")
        .withPassword("test");

    @Container
    protected static GenericContainer<?> redis = new GenericContainer<>("redis:7.0-alpine")
        .withExposedPorts(6379);

    @Autowired
    protected MockMvc mockMvc;

    @Autowired
    protected ObjectMapper objectMapper;

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", mysql::getJdbcUrl);
        registry.add("spring.datasource.username", mysql::getUsername);
        registry.add("spring.datasource.password", mysql::getPassword);
        registry.add("spring.redis.host", redis::getHost);
        registry.add("spring.redis.port", redis::getFirstMappedPort);
    }

    protected String toJson(Object obj) throws JsonProcessingException {
        return objectMapper.writeValueAsString(obj);
    }

    protected <T> T fromJson(String json, Class<T> clazz) throws JsonProcessingException {
        return objectMapper.readValue(json, clazz);
    }
}
```

### 4.2 数据库集成测试

```java
/**
 * 订单数据访问层集成测试
 */
@DisplayName("订单数据访问层集成测试")
class OrderMapperIntegrationTest extends BaseIntegrationTest {

    @Autowired
    private OrderMapper orderMapper;

    @Test
    @DisplayName("插入订单 - 成功")
    @Sql(scripts = "/sql/init_order_data.sql")
    void insertOrder_success() {
        // Given
        Order order = new Order();
        order.setOrderNo("O202604010001");
        order.setMerchantId(1L);
        order.setUserId(1L);
        order.setStatus(OrderStatus.PENDING);
        order.setTotalAmount(new BigDecimal("100.00"));

        // When
        int result = orderMapper.insert(order);

        // Then
        assertThat(result).isEqualTo(1);
        assertThat(order.getId()).isNotNull();

        Order saved = orderMapper.selectById(order.getId());
        assertThat(saved.getOrderNo()).isEqualTo("O202604010001");
    }

    @Test
    @DisplayName("查询订单列表 - 按商户和状态")
    @Sql(scripts = "/sql/init_order_data.sql")
    void selectByMerchantAndStatus_success() {
        // When
        List<Order> orders = orderMapper.selectByMerchantAndStatus(
            1L, OrderStatus.PENDING, PageRequest.of(0, 10));

        // Then
        assertThat(orders).hasSize(2);
        assertThat(orders).allMatch(o -> o.getMerchantId().equals(1L));
    }
}
```

### 4.3 服务集成测试

```java
/**
 * 订单服务集成测试
 */
@DisplayName("订单服务集成测试")
class OrderServiceIntegrationTest extends BaseIntegrationTest {

    @Autowired
    private OrderService orderService;

    @Autowired
    private OrderMapper orderMapper;

    @Autowired
    private ProductMapper productMapper;

    @Autowired
    private InventoryService inventoryService;

    @Test
    @DisplayName("创建订单完整流程 - 成功")
    @Sql(scripts = "/sql/init_product_and_inventory.sql")
    void createOrder_fullProcess_success() {
        // Given
        OrderCreateDTO dto = OrderCreateDTO.builder()
            .merchantId(1L)
            .storeId(1L)
            .userId(1L)
            .orderType(OrderType.DELIVERY)
            .addressId(1L)
            .items(List.of(
                OrderItemCreateDTO.builder()
                    .productId(1L)
                    .skuId(1L)
                    .quantity(2)
                    .build()
            ))
            .build();

        // When
        OrderVO result = orderService.createOrder(dto);

        // Then
        assertThat(result).isNotNull();
        assertThat(result.getOrderNo()).isNotBlank();

        // 验证订单已保存
        Order order = orderMapper.selectByOrderNo(result.getOrderNo());
        assertThat(order).isNotNull();
        assertThat(order.getStatus()).isEqualTo(OrderStatus.PENDING);

        // 验证库存已扣减
        Inventory inventory = inventoryService.getBySkuId(1L);
        assertThat(inventory.getAvailableStock()).isEqualTo(98);
    }
}
```

---

## 5. 接口测试规范

### 5.1 Postman测试集合

```json
{
  "info": {
    "name": "Community API Tests",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "用户认证",
      "item": [
        {
          "name": "登录 - 成功",
          "event": [
            {
              "listen": "test",
              "script": {
                "exec": [
                  "pm.test('Status code is 200', function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test('Response has accessToken', function () {",
                  "    var jsonData = pm.response.json();",
                  "    pm.expect(jsonData.data.accessToken).to.exist;",
                  "    pm.environment.set('accessToken', jsonData.data.accessToken);",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"phone\": \"13800138000\",\n  \"code\": \"123456\"\n}"
            },
            "url": {
              "raw": "{{baseUrl}}/api/v1/auth/login/sms",
              "host": ["{{baseUrl}}"],
              "path": ["api", "v1", "auth", "login", "sms"]
            }
          }
        }
      ]
    },
    {
      "name": "商品模块",
      "item": [
        {
          "name": "获取商品列表",
          "event": [
            {
              "listen": "test",
              "script": {
                "exec": [
                  "pm.test('Status code is 200', function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test('Response has list', function () {",
                  "    var jsonData = pm.response.json();",
                  "    pm.expect(jsonData.data.list).to.be.an('array');",
                  "    pm.expect(jsonData.data.total).to.be.at.least(0);",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{accessToken}}"
              }
            ],
            "url": {
              "raw": "{{baseUrl}}/api/v1/products?merchantId=1&pageNum=1&pageSize=20",
              "host": ["{{baseUrl}}"],
              "path": ["api", "v1", "products"],
              "query": [
                {"key": "merchantId", "value": "1"},
                {"key": "pageNum", "value": "1"},
                {"key": "pageSize", "value": "20"}
              ]
            }
          }
        }
      ]
    }
  ],
  "variable": [
    {
      "key": "baseUrl",
      "value": "http://localhost:8080"
    }
  ]
}
```

### 5.2 Newman自动化测试

```bash
# 运行Postman集合
newman run collections/community-api-tests.postman_collection.json \
  --environment environments/test.postman_environment.json \
  --reporters cli,html \
  --reporter-html-export reports/api-test-report.html

# CI集成示例
pipeline {
    stage('API Test') {
        steps {
            sh '''
                newman run collections/community-api-tests.postman_collection.json \
                    --environment environments/${ENV}.postman_environment.json \
                    --bail \
                    --reporters junit \
                    --reporter-junit-export reports/api-test.xml
            '''
        }
        post {
            always {
                junit 'reports/api-test.xml'
            }
        }
    }
}
```

---

## 6. 端到端测试

### 6.1 Playwright测试示例

```typescript
// e2e/tests/order.spec.ts
import { test, expect } from '@playwright/test';

test.describe('订单流程测试', () => {
  test.beforeEach(async ({ page }) => {
    // 登录
    await page.goto('/login');
    await page.fill('[name="phone"]', '13800138000');
    await page.fill('[name="code"]', '123456');
    await page.click('button[type="submit"]');
    await expect(page).toHaveURL('/home');
  });

  test('完整下单流程', async ({ page }) => {
    // 1. 选择商户
    await page.click('text=鑫鑫餐馆');
    await expect(page.locator('.merchant-name')).toContainText('鑫鑫餐馆');

    // 2. 添加商品到购物车
    await page.click('text=秘制红烧肉');
    await page.click('.add-to-cart');
    await expect(page.locator('.cart-badge')).toContainText('1');

    // 3. 进入购物车
    await page.click('.cart-icon');
    await expect(page.locator('.cart-item')).toHaveCount(1);

    // 4. 结算
    await page.click('text=去结算');
    await expect(page).toHaveURL(/.*\/order\/confirm/);

    // 5. 选择地址
    await page.click('.address-item:first-child');

    // 6. 提交订单
    await page.click('text=提交订单');
    await expect(page).toHaveURL(/.*\/order\/pay/);

    // 7. 支付（模拟）
    await page.click('text=微信支付');
    // ... 等待支付结果

    // 8. 验证订单状态
    await expect(page.locator('.order-status')).toContainText('待接单');
  });

  test('商品搜索', async ({ page }) => {
    // 搜索商品
    await page.fill('.search-input', '红烧肉');
    await page.press('.search-input', 'Enter');

    // 验证搜索结果
    await expect(page.locator('.product-item')).toHaveCount(3);
    await expect(page.locator('.product-item:first-child .product-name'))
      .toContainText('红烧肉');
  });
});
```

### 6.2 E2E测试配置

```typescript
// e2e/playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',

  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'on-first-retry',
  },

  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
    {
      name: 'Mobile Safari',
      use: { ...devices['iPhone 12'] },
    },
  ],

  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

---

## 7. 性能测试

### 7.1 JMeter测试计划

```xml
<?xml version="1.0" encoding="UTF-8"?>
<jmeterTestPlan version="1.2">
  <hashTree>
    <TestPlan guiclass="TestPlanGui" testclass="TestPlan" testname="Community Performance Test">
      <elementProp name="TestPlan.user_defined_variables" elementType="Arguments">
        <collectionProp name="Arguments.arguments">
          <elementProp name="BASE_URL" elementType="Argument">
            <stringProp name="Argument.name">BASE_URL</stringProp>
            <stringProp name="Argument.value">http://localhost:8080</stringProp>
          </elementProp>
        </collectionProp>
      </elementProp>
    </TestPlan>
    <hashTree>
      <!-- 线程组 - 并发用户 -->
      <ThreadGroup guiclass="ThreadGroupGui" testclass="ThreadGroup" testname="Order API Test">
        <stringProp name="ThreadGroup.num_threads">100</stringProp>
        <stringProp name="ThreadGroup.ramp_time">60</stringProp>
        <boolProp name="ThreadGroup.scheduler">true</boolProp>
        <stringProp name="ThreadGroup.duration">300</stringProp>
        <elementProp name="ThreadGroup.main_controller" elementType="LoopController">
          <boolProp name="LoopController.continue_forever">false</boolProp>
          <intProp name="LoopController.loops">-1</intProp>
        </elementProp>
      </ThreadGroup>
      <hashTree>
        <!-- HTTP请求 - 创建订单 -->
        <HTTPSamplerProxy guiclass="HttpTestSampleGui" testclass="HTTPSamplerProxy" testname="Create Order">
          <stringProp name="HTTPSampler.domain">${BASE_URL}</stringProp>
          <stringProp name="HTTPSampler.path">/api/v1/orders</stringProp>
          <stringProp name="HTTPSampler.method">POST</stringProp>
          <boolProp name="HTTPSampler.postBodyRaw">true</boolProp>
          <elementProp name="HTTPsampler.Arguments" elementType="Arguments">
            <collectionProp name="Arguments.arguments">
              <elementProp name="" elementType="HTTPArgument">
                <stringProp name="Argument.value">{&#xd;
  &quot;merchantId&quot;: 1,&#xd;
  &quot;items&quot;: [{&quot;productId&quot;: 1, &quot;quantity&quot;: 1}]&#xd;
}</stringProp>
              </elementProp>
            </collectionProp>
          </elementProp>
        </HTTPSamplerProxy>
        <hashTree>
          <!-- 响应断言 -->
          <ResultAssertion guiclass="AssertionGui" testclass="ResultAssertion" testname="Response Assertion">
            <collectionProp name="Asserion.test_strings">
              <stringProp name="49586">200</stringProp>
            </collectionProp>
            <stringProp name="Assertion.test_field">Assertion.response_code</stringProp>
          </ResultAssertion>
          <hashTree/>
        </hashTree>
      </hashTree>
      <!-- 监听器 - 聚合报告 -->
      <ResultCollector guiclass="StatVisualizer" testclass="ResultCollector" testname="Aggregate Report"/>
      <hashTree/>
    </hashTree>
  </hashTree>
</jmeterTestPlan>
```

### 7.2 性能测试指标

| 指标 | 目标值 | 说明 |
|------|-------|------|
| 平均响应时间 | < 500ms | 90%请求响应时间 |
| P95响应时间 | < 1s | 95%请求响应时间 |
| P99响应时间 | < 2s | 99%请求响应时间 |
| 吞吐量 | > 1000 TPS | 每秒处理事务数 |
| 错误率 | < 0.1% | 失败请求比例 |
| CPU使用率 | < 70% | 平均CPU使用率 |
| 内存使用率 | < 80% | 平均内存使用率 |

### 7.3 性能测试场景

```
性能测试场景：

1. 基准测试
   ├── 单用户执行
   ├── 确定系统基准性能
   └── 识别性能瓶颈

2. 负载测试
   ├── 逐步增加并发用户
   ├── 验证系统在预期负载下的表现
   └── 目标：1000并发用户

3. 压力测试
   ├── 持续增加负载直到系统崩溃
   ├── 确定系统极限
   └── 找出系统瓶颈

4. 稳定性测试
   ├── 持续运行24-72小时
   ├── 验证系统稳定性
   └── 检测内存泄漏

5. 峰值测试
   ├── 模拟突发流量
   ├── 验证系统弹性
   └── 如秒杀场景
```

---

## 8. 安全测试

### 8.1 安全测试清单

```
安全测试清单：

1. 认证与授权测试
   □ 弱密码测试
   □ 暴力破解测试
   □ 会话管理测试
   □ 权限绕过测试
   □ 越权访问测试

2. 输入验证测试
   □ SQL注入测试
   □ XSS攻击测试
   □ CSRF攻击测试
   □ 命令注入测试
   □ 路径遍历测试

3. 数据安全测试
   □ 敏感数据加密测试
   □ 数据脱敏测试
   □ 数据泄露测试
   □ 备份安全测试

4. 接口安全测试
   □ 接口鉴权测试
   □ 参数篡改测试
   □ 重放攻击测试
   □ 限流测试

5. 业务逻辑测试
   □ 订单金额篡改
   □ 优惠券滥用
   □ 积分漏洞
   □ 库存超卖
```

### 8.2 SQL注入测试用例

```java
/**
 * SQL注入测试
 */
@SpringBootTest
@AutoConfigureMockMvc
class SqlInjectionTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    @DisplayName("登录接口 - SQL注入测试")
    void login_sqlInjection_shouldNotSucceed() throws Exception {
        // 常见SQL注入payload
        String[] payloads = {
            "' OR '1'='1",
            "' OR '1'='1' --",
            "' OR '1'='1' /*",
            "admin'--",
            "1; DROP TABLE users",
            "' UNION SELECT * FROM users --"
        };

        for (String payload : payloads) {
            mockMvc.perform(post("/api/v1/auth/login")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content("{\"account\":\"" + payload + "\",\"password\":\"123456\"}"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.code").value(400));
        }
    }

    @Test
    @DisplayName("商品搜索 - SQL注入测试")
    void search_sqlInjection_shouldNotSucceed() throws Exception {
        String payload = "'; DROP TABLE t_product; --";

        mockMvc.perform(get("/api/v1/products/search")
                .param("keyword", payload))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.list").isArray());

        // 验证数据未被删除
        mockMvc.perform(get("/api/v1/products"))
            .andExpect(status().isOk());
    }
}
```

### 8.3 XSS测试用例

```java
/**
 * XSS攻击测试
 */
@SpringBootTest
@AutoConfigureMockMvc
class XssTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    @DisplayName("商品名称 - XSS注入测试")
    void productName_xssInjection_shouldBeEscaped() throws Exception {
        String xssPayload = "<script>alert('xss')</script>";

        // 创建商品
        mockMvc.perform(post("/api/v1/merchant/products")
                .header("Authorization", "Bearer " + getAdminToken())
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"name\":\"" + xssPayload + "\",\"price\":100}"))
            .andExpect(status().isOk());

        // 查询商品，验证XSS已被转义
        mockMvc.perform(get("/api/v1/products/1"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.name").value(org.hamcrest.Matchers.not(containsString("<script>"))));
    }

    @Test
    @DisplayName("订单备注 - XSS注入测试")
    void orderRemark_xssInjection_shouldBeEscaped() throws Exception {
        String xssPayload = "<img src=x onerror=alert('xss')>";

        String requestBody = """
            {
              "merchantId": 1,
              "items": [{"productId": 1, "quantity": 1}],
              "remark": "%s"
            }
            """.formatted(xssPayload);

        mockMvc.perform(post("/api/v1/orders")
                .header("Authorization", "Bearer " + getUserToken())
                .contentType(MediaType.APPLICATION_JSON)
                .content(requestBody))
            .andExpect(status().isOk());
    }
}
```

---

## 9. 测试用例设计

### 9.1 测试用例模板

```
测试用例模板：

┌─────────────────────────────────────────────────────────────────────────────┐
│ 测试用例                                                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│ 用例编号: TC-ORD-001                                                        │
│ 用例名称: 创建订单-正常流程                                                  │
│ 模块: 订单管理                                                              │
│ 优先级: P0                                                                  │
│ 前置条件: 用户已登录，商品库存充足                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│ 测试步骤:                                                                   │
│ 1. 选择商户                                                                 │
│ 2. 添加商品到购物车                                                         │
│ 3. 进入结算页面                                                             │
│ 4. 选择收货地址                                                             │
│ 5. 选择配送时间                                                             │
│ 6. 提交订单                                                                 │
│ 7. 完成支付                                                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│ 测试数据:                                                                   │
│ - 商户ID: 1                                                                 │
│ - 商品ID: 1, 数量: 2                                                        │
│ - 地址ID: 1                                                                 │
│ - 支付方式: 微信支付                                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│ 预期结果:                                                                   │
│ 1. 订单创建成功，返回订单号                                                  │
│ 2. 订单状态为"待接单"                                                       │
│ 3. 库存扣减成功                                                             │
│ 4. 商户收到新订单通知                                                        │
│ 5. 用户收到订单确认通知                                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│ 实际结果: [待填写]                                                          │
│ 测试结果: [通过/失败]                                                       │
│ 测试人员: [待填写]                                                          │
│ 测试日期: [待填写]                                                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 9.2 核心业务测试用例

#### 订单模块测试用例

| 用例编号 | 用例名称 | 优先级 | 测试场景 |
|---------|---------|-------|---------|
| TC-ORD-001 | 创建订单-正常流程 | P0 | 库存充足、地址正确 |
| TC-ORD-002 | 创建订单-库存不足 | P0 | 商品库存不足 |
| TC-ORD-003 | 创建订单-未登录 | P0 | 未登录状态 |
| TC-ORD-004 | 创建订单-地址超范围 | P1 | 配送地址超出范围 |
| TC-ORD-005 | 取消订单-待支付状态 | P0 | 取消待支付订单 |
| TC-ORD-006 | 取消订单-已支付状态 | P0 | 取消已支付订单 |
| TC-ORD-007 | 支付超时-自动取消 | P0 | 支付超时场景 |
| TC-ORD-008 | 退款申请-正常流程 | P0 | 申请退款 |
| TC-ORD-009 | 部分退款 | P1 | 多商品部分退款 |
| TC-ORD-010 | 再来一单 | P1 | 重新购买 |

#### 商品模块测试用例

| 用例编号 | 用例名称 | 优先级 | 测试场景 |
|---------|---------|-------|---------|
| TC-PROD-001 | 创建商品-单规格 | P0 | 无规格商品 |
| TC-PROD-002 | 创建商品-多规格 | P0 | 多规格SKU |
| TC-PROD-003 | 商品上架 | P0 | 正常上架 |
| TC-PROD-004 | 商品下架 | P0 | 正常下架 |
| TC-PROD-005 | 商品售罄 | P0 | 库存为0 |
| TC-PROD-006 | 商品搜索-关键词 | P1 | 关键词搜索 |
| TC-PROD-007 | 商品搜索-无结果 | P1 | 无匹配结果 |

---

## 10. 测试环境管理

### 10.1 测试环境配置

```yaml
# application-test.yml
spring:
  datasource:
    url: jdbc:mysql://mysql-test:3306/community_test
    username: test
    password: test123

  redis:
    host: redis-test
    port: 6379

  rabbitmq:
    host: rabbitmq-test
    port: 5672
    username: test
    password: test123

# 测试专用配置
test:
  # 使用内存数据库
  database: h2

  # Mock第三方服务
  mock:
    wechat-pay: true
    alipay: true
    sms: true

# 日志级别
logging:
  level:
    com.community: DEBUG
```

### 10.2 测试数据管理

```sql
-- scripts/test-data/init_test_data.sql

-- 清理测试数据
TRUNCATE TABLE t_user;
TRUNCATE TABLE t_merchant;
TRUNCATE TABLE t_product;
TRUNCATE TABLE t_order;

-- 初始化测试用户
INSERT INTO t_user (id, user_no, phone, password, nickname, status)
VALUES
(1, 'U2026001', '13800138001', '$2a$12$xxx', '测试用户1', 1),
(2, 'U2026002', '13800138002', '$2a$12$xxx', '测试用户2', 1);

-- 初始化测试商户
INSERT INTO t_merchant (id, merchant_no, name, business_type, status)
VALUES
(1, 'M2026001', '测试餐馆', 'RESTAURANT', 1),
(2, 'M2026002', '测试服装店', 'FASHION', 1);

-- 初始化测试商品
INSERT INTO t_product (id, product_no, merchant_id, name, price, stock, status)
VALUES
(1, 'P2026001', 1, '测试商品1', 28.00, 100, 1),
(2, 'P2026002', 1, '测试商品2', 35.00, 50, 1);
```

### 10.3 测试报告模板

```html
<!DOCTYPE html>
<html>
<head>
    <title>测试报告</title>
</head>
<body>
    <h1>社区商户APP平台测试报告</h1>

    <h2>1. 测试概览</h2>
    <table>
        <tr><td>测试版本</td><td>v1.0.0</td></tr>
        <tr><td>测试时间</td><td>2026-04-01 ~ 2026-04-05</td></tr>
        <tr><td>测试人员</td><td>测试团队</td></tr>
    </table>

    <h2>2. 测试统计</h2>
    <table>
        <tr>
            <th>测试类型</th>
            <th>用例总数</th>
            <th>通过</th>
            <th>失败</th>
            <th>阻塞</th>
            <th>通过率</th>
        </tr>
        <tr>
            <td>功能测试</td>
            <td>200</td>
            <td>195</td>
            <td>3</td>
            <td>2</td>
            <td>97.5%</td>
        </tr>
        <tr>
            <td>接口测试</td>
            <td>150</td>
            <td>148</td>
            <td>2</td>
            <td>0</td>
            <td>98.7%</td>
        </tr>
    </table>

    <h2>3. 缺陷统计</h2>
    <table>
        <tr>
            <th>严重级别</th>
            <th>数量</th>
            <th>已修复</th>
            <th>待修复</th>
        </tr>
        <tr><td>致命</td><td>0</td><td>0</td><td>0</td></tr>
        <tr><td>严重</td><td>2</td><td>1</td><td>1</td></tr>
        <tr><td>一般</td><td>15</td><td>12</td><td>3</td></tr>
        <tr><td>轻微</td><td>8</td><td>5</td><td>3</td></tr>
    </table>

    <h2>4. 测试结论</h2>
    <p>本次测试覆盖了系统的核心功能，整体质量良好。主要发现的问题已修复，遗留问题为非阻塞问题，不影响上线。</p>
    <p><strong>建议：允许发布上线</strong></p>
</body>
</html>
```

---

## 附录

### 附录A：测试工具安装

```bash
# 安装Playwright
npm install -D @playwright/test

# 安装JMeter
# 下载: https://jmeter.apache.org/download_jmeter.cgi

# 安装Newman
npm install -g newman

# 安装Allure
# 下载: https://github.com/allure-framework/allure2/releases
```

### 附录B：测试命令速查

```bash
# 后端单元测试
cd backend && mvn test

# 后端集成测试
cd backend && mvn verify -Pintegration-test

# 前端单元测试
cd frontend/admin && pnpm test

# 前端E2E测试
cd frontend/admin && pnpm test:e2e

# 生成覆盖率报告
cd backend && mvn jacoco:report

# 运行性能测试
jmeter -n -t tests/performance/order-api.jmx -l results.jtl

# 运行安全扫描
./scripts/security-scan.sh
```

### 附录C：文档修订记录

| 版本 | 日期 | 修订人 | 修订内容 |
|------|------|--------|---------|
| v1.0 | 2026-04-01 | 测试团队 | 初始版本 |

---

> **文档结束**
