# 江西师范大学校园购物商城 - Spring Boot 后端详细设计文档

## 1. 项目概述

### 1.1 项目简介

本项目是江西师范大学校园购物商城平台的后端服务系统，基于 **Spring Boot 3.3.1** 框架构建，采用 **Java 21** 作为开发语言。系统提供 RESTful API 接口，支持用户管理、商品管理、订单处理、购物车、支付充值等核心业务功能。

### 1.2 技术选型

| 技术类别 | 技术栈 | 版本 | 说明 |
|---------|--------|------|------|
| 开发语言 | Java | 21 | LTS 长期支持版本 |
| 核心框架 | Spring Boot | 3.3.1 | 快速开发框架 |
| ORM 框架 | MyBatis | 3.0.3 | 数据持久层 |
| 数据库 | MySQL | 8.0+ | 关系型数据库 |
| 工具类库 | Hutool | 5.8.25 | Java 工具集合 |
| 分页插件 | PageHelper | 1.4.6 | 物理分页支持 |
| 构建工具 | Maven | 3.x+ | 项目依赖管理 |

### 1.3 项目结构

```
springboot/
├── src/main/java/com/example/
│   ├── SpringbootApplication.java      # 启动类
│   ├── common/                          # 公共模块
│   │   ├── Result.java                  # 统一返回结果
│   │   └── CorsConfig.java             # 跨域配置
│   ├── controller/                      # 控制层（12个Controller）
│   │   ├── WebController.java          # 通用接口（登录、统计）
│   │   ├── UserController.java         # 用户管理
│   │   ├── AdminController.java        # 管理员管理
│   │   ├── GoodsController.java        # 商品管理
│   │   ├── OrdersController.java       # 订单管理
│   │   ├── CartController.java         # 购物车管理
│   │   ├── CategoryController.java     # 分类管理
│   │   ├── CarouselController.java     # 轮播图管理
│   │   ├── CommentController.java      # 评论管理
│   │   ├── CollectController.java      # 收藏管理
│   │   ├── RechargeController.java     # 充值管理
│   │   └── FileController.java         # 文件上传下载
│   ├── service/                         # 业务层（11个Service）
│   │   ├── UserService.java
│   │   ├── AdminService.java
│   │   ├── GoodsService.java
│   │   ├── OrdersService.java
│   │   ├── CartService.java
│   │   ├── CategoryService.java
│   │   ├── CarouselService.java
│   │   ├── CommentService.java
│   │   ├── CollectService.java
│   │   ├── RechargeService.java
│   │   └── ...
│   ├── mapper/                          # 数据访问层（11个Mapper接口）
│   │   ├── UserMapper.java
│   │   ├── AdminMapper.java
│   │   ├── GoodsMapper.java
│   │   ├── OrdersMapper.java
│   │   └── ...
│   ├── entity/                          # 实体类（12个Entity）
│   │   ├── Account.java                # 账户基类
│   │   ├── User.java                   # 用户实体
│   │   ├── Admin.java                  # 管理员实体
│   │   ├── Goods.java                  # 商品实体
│   │   ├── Orders.java                 # 订单实体
│   │   ├── OrderDetail.java            # 订单明细
│   │   ├── Cart.java                   # 购物车
│   │   ├── Category.java               # 分类
│   │   ├── Carousel.java               # 轮播图
│   │   ├── Comment.java                # 评论
│   │   ├── Collect.java                # 收藏
│   │   └── Recharge.java               # 充值记录
│   ├── exception/                       # 异常处理
│   │   ├── CustomException.java        # 自定义异常
│   │   ├── BusinessException.java      # 业务异常
│   │   └── GlobalExceptionHandler.java # 全局异常处理器
│   └── utils/                           # 工具类
│       └── CopyUtils.java              # 代码生成工具
├── src/main/resources/
│   ├── application.yml                  # 配置文件
│   └── mapper/                          # MyBatis XML 映射文件（11个）
│       ├── UserMapper.xml
│       ├── AdminMapper.xml
│       ├── GoodsMapper.xml
│       └── ...
└── pom.xml                              # Maven 配置
```

---

## 2. 系统架构设计

### 2.1 分层架构

系统采用经典的三层架构模式：

```
┌─────────────────────────────────────┐
│       Controller Layer (控制层)      │
│  - 接收 HTTP 请求                    │
│  - 参数验证                          │
│  - 调用 Service                      │
│  - 返回统一响应                      │
└─────────────────────────────────────┘
              ↓ 依赖注入
┌─────────────────────────────────────┐
│       Service Layer (业务层)         │
│  - 业务逻辑处理                      │
│  - 事务管理                          │
│  - 数据校验                          │
│  - 调用 Mapper                       │
└─────────────────────────────────────┘
              ↓ 依赖注入
┌─────────────────────────────────────┐
│       Mapper Layer (数据层)          │
│  - SQL 语句执行                      │
│  - 结果集映射                        │
│  - 动态 SQL                          │
└─────────────────────────────────────┘
              ↓ JDBC
┌─────────────────────────────────────┐
│       Database (MySQL)               │
│  - 数据存储                          │
│  - 索引优化                          │
└─────────────────────────────────────┘
```

### 2.2 设计模式应用

#### 2.2.1 MVC 模式
- **Model**: Entity 实体类
- **View**: 前端 Vue 页面（前后端分离）
- **Controller**: RESTful API 控制器

#### 2.2.2 单例模式
- Spring Bean 默认单例
- Service、Controller、Mapper 均由 Spring 容器管理

#### 2.2.3 工厂模式
- Spring IOC 容器作为对象工厂
- 通过 `@Resource` 注解实现依赖注入

#### 2.2.4 模板方法模式
- 所有 Controller 遵循统一的 CRUD 接口规范
- 所有 Service 提供标准的业务处理方法

#### 2.2.5 代理模式
- Spring AOP 实现事务管理
- `@Transactional` 注解声明式事务

### 2.3 关键技术实现

#### 2.3.1 统一响应封装

**Result.java** 提供统一的 API 响应格式：

```java
public class Result {
    private String code;    // 状态码：200成功，500失败
    private String msg;     // 响应消息
    private Object data;    // 响应数据
    
    // 静态工厂方法
    public static Result success()           // 成功无数据
    public static Result success(Object data) // 成功有数据
    public static Result error()             // 失败无消息
    public static Result error(String msg)   // 失败有消息
}
```

**响应示例**：
```json
{
  "code": "200",
  "msg": "请求成功",
  "data": {
    "id": 1,
    "name": "商品名称"
  }
}
```

#### 2.3.2 全局异常处理

**GlobalExceptionHandler.java** 使用 `@ControllerAdvice` 实现全局异常捕获：

```java
@ControllerAdvice(basePackages = "com.example.controller")
public class GlobalExceptionHandler {
    
    // 捕获所有异常
    @ExceptionHandler(Exception.class)
    public Result error(Exception e) {
        log.error("异常信息：", e);
        return Result.error();
    }
    
    // 捕获自定义异常
    @ExceptionHandler(CustomException.class)
    public Result customError(CustomException e) {
        return Result.error(e.getMsg());
    }
}
```

**优势**：
- 统一异常处理逻辑
- 避免重复的 try-catch
- 友好的错误提示
- 完整的异常日志

#### 2.3.3 跨域配置

**CorsConfig.java** 配置 CORS 允许跨域访问：

```java
@Configuration
public class CorsConfig {
    @Bean
    public CorsFilter corsFilter() {
        CorsConfiguration config = new CorsConfiguration();
        config.addAllowedOrigin("*");      // 允许所有来源
        config.addAllowedHeader("*");      // 允许所有请求头
        config.addAllowedMethod("*");      // 允许所有HTTP方法
        // ...
    }
}
```

#### 2.3.4 分页查询

使用 **PageHelper** 插件实现物理分页：

```java
public PageInfo<Goods> selectPage(Goods goods, Integer pageNum, Integer pageSize) {
    PageHelper.startPage(pageNum, pageSize);  // 开启分页
    List<Goods> list = goodsMapper.selectAll(goods);
    return PageInfo.of(list);  // 封装分页结果
}
```

**PageInfo 包含**：
- 当前页数据列表
- 总记录数
- 总页数
- 当前页码
- 每页大小

---

## 3. 核心模块详细设计

### 3.1 用户认证模块

#### 3.1.1 功能描述
- 用户和管理员登录
- 用户注册
- 密码修改
- 身份验证

#### 3.1.2 核心代码

**WebController.java - 登录接口**：
```java
@PostMapping("/login")
public Result login(@RequestBody Account account) {
    Account ac = null;
    if ("管理员".equals(account.getRole())) {
        ac = adminService.login(account);
    }
    if ("普通用户".equals(account.getRole())) {
        ac = userService.login(account);
    }
    if (ac == null) {
        return Result.error("登录失败，用户不存在");
    }
    return Result.success(ac);
}
```

**UserService.java - 用户登录逻辑**：
```java
public Account login(Account account) {
    User user = new User();
    user.setUsername(account.getUsername());
    user.setPassword(account.getPassword());
    User dbUser = userMapper.selectByUsernameAndPassword(user);
    if (dbUser == null) {
        throw new CustomException("用户名或密码错误");
    }
    return dbUser;
}
```

#### 3.1.3 业务流程
```
1. 前端提交登录表单（username, password, role）
2. 后端根据角色选择对应的 Service
3. 查询数据库验证用户名和密码
4. 返回用户信息（不包含密码）
5. 前端存储到 localStorage
```

### 3.2 商品管理模块

#### 3.2.1 功能描述
- 商品的增删改查
- 商品上下架
- 推荐商品设置
- 库存管理
- 浏览量和销量统计

#### 3.2.2 核心代码

**GoodsService.java - 添加商品**：
```java
public void add(Goods goods) {
    goods.setViews(0);           // 初始化浏览量
    goods.setSaleCount(0);       // 初始化销量
    goods.setTime(DateUtil.now()); // 设置创建时间
    goodsMapper.insert(goods);
}
```

**GoodsService.java - 删除商品（事务）**：
```java
@Transactional
public void deleteById(Integer id) {
    goodsMapper.deleteById(id);
    // 级联删除购物车中的对应商品
    cartMapper.deleteByGoodsId(id);
}
```

**GoodsService.java - 更新商品**：
```java
public void updateById(Goods goods) {
    goodsMapper.updateById(goods);
    if ("下架".equals(goods.getStatus())) {
        // 下架时删除购物车中的商品
        cartMapper.deleteByGoodsId(goods.getId());
    }
}
```

#### 3.2.3 数据库操作

**GoodsMapper.xml - 动态查询**：
```xml
<select id="selectAll" resultType="com.example.entity.Goods">
    select `goods`.*, category.name as categoryName 
    from `goods`
    left join category on `goods`.category_id = category.id
    <where>
        <if test="name != null">
            and `goods`.name like concat('%', #{name}, '%')
        </if>
        <if test="categoryId != null">
            and `goods`.category_id = #{categoryId}
        </if>
        <if test="status != null">
            and `goods`.status = #{status}
        </if>
    </where>
    order by `goods`.id desc
</select>
```

**特点**：
- 多表关联查询（商品 + 分类）
- 动态 SQL（根据条件拼接）
- 模糊搜索支持
- 按 ID 倒序排列

### 3.3 订单管理模块（核心业务）

#### 3.3.1 功能描述
- 订单创建（支持单个和批量）
- 订单状态流转
- 库存扣减
- 余额扣除
- 订单取消（回滚库存和余额）

#### 3.3.2 核心代码

**OrdersService.java - 创建订单（事务）**：
```java
@Transactional
public void add(Orders orders) {
    // 1. 设置订单基本信息
    orders.setStatus("待接单");
    orders.setTime(DateUtil.now());
    String orderNo = DateUtil.format(new Date(), "yyyyMMdd") 
                   + System.currentTimeMillis() 
                   + RandomUtil.randomNumbers(4);
    orders.setOrderNo(orderNo);
    ordersMapper.insert(orders);
    
    Integer orderId = orders.getId();
    List<Cart> cartList = orders.getCartList();
    User user = userMapper.selectById(orders.getUserId());
    BigDecimal totalPrice = BigDecimal.ZERO;
    
    // 2. 遍历购物车商品
    for (Cart cart : cartList) {
        Integer goodsId = cart.getGoodsId();
        Goods goods = goodsMapper.selectById(goodsId);
        
        // 3. 检查库存
        if (goods.getStore() < cart.getNum()) {
            throw new CustomException(goods.getName() + "商品库存不足");
        }
        
        // 4. 扣减库存，增加销量
        goods.setStore(goods.getStore() - cart.getNum());
        goods.setSaleCount(goods.getSaleCount() + cart.getNum());
        goodsMapper.updateById(goods);
        
        // 5. 创建订单明细
        OrderDetail orderDetail = new OrderDetail();
        orderDetail.setNum(cart.getNum());
        orderDetail.setGoodsId(goodsId);
        orderDetail.setGoodsImg(goods.getImg());
        orderDetail.setGoodsName(goods.getName());
        orderDetail.setGoodsPrice(goods.getPrice());
        orderDetail.setOrderId(orderId);
        orderDetailMapper.insert(orderDetail);
        
        // 6. 删除购物车记录
        if (cart.getId() != null) {
            cartMapper.deleteById(cart.getId());
        }
        
        // 7. 累计总价
        totalPrice = totalPrice.add(
            goods.getPrice().multiply(BigDecimal.valueOf(cart.getNum()))
        );
    }
    
    // 8. 检查余额
    if (user.getAccount().compareTo(totalPrice) < 0) {
        throw new CustomException("对不起，您的账户余额不足，请充值！");
    }
    
    // 9. 扣除余额
    user.setAccount(user.getAccount().subtract(totalPrice));
    userMapper.updateById(user);
    
    // 10. 更新订单总额
    orders.setTotal(totalPrice);
    ordersMapper.updateById(orders);
}
```

**OrdersService.java - 取消订单（回滚）**：
```java
@Transactional
public void updateById(Orders orders) {
    if ("已取消".equals(orders.getStatus())) {
        Integer userId = orders.getUserId();
        User user = userMapper.selectById(userId);
        
        // 1. 退回余额
        user.setAccount(user.getAccount().add(orders.getTotal()));
        userMapper.updateById(user);
        
        // 2. 恢复库存，减少销量
        OrderDetail query = new OrderDetail();
        query.setOrderId(orders.getId());
        List<OrderDetail> detailList = orderDetailMapper.selectAll(query);
        
        for (OrderDetail detail : detailList) {
            Integer goodsId = detail.getGoodsId();
            Goods goods = goodsMapper.selectById(goodsId);
            if (goods != null) {
                goods.setStore(goods.getStore() + detail.getNum());
                goods.setSaleCount(goods.getSaleCount() - detail.getNum());
                goodsMapper.updateById(goods);
            }
        }
    }
    ordersMapper.updateById(orders);
}
```

#### 3.3.3 业务流程

**下单流程**：
```
用户提交订单
    ↓
生成订单号（日期+时间戳+随机数）
    ↓
插入订单记录（状态：待接单）
    ↓
遍历购物车商品
    ├→ 检查库存是否充足
    ├→ 扣减库存
    ├→ 增加销量
    ├→ 创建订单明细
    └→ 删除购物车记录
    ↓
计算订单总额
    ↓
检查用户余额
    ↓
扣除余额
    ↓
更新订单总额
    ↓
提交事务
```

**取消订单流程**：
```
用户取消订单
    ↓
退回用户余额
    ↓
遍历订单明细
    ├→ 恢复商品库存
    └→ 减少商品销量
    ↓
更新订单状态为"已取消"
    ↓
提交事务
```

#### 3.3.4 事务管理

**@Transactional 注解保证**：
- 原子性：所有操作要么全部成功，要么全部失败
- 一致性：库存、余额、订单数据保持一致
- 隔离性：防止并发问题
- 持久性：事务提交后数据永久保存

**事务边界**：
- 订单创建：整个下单过程在一个事务中
- 订单取消：余额退回和库存恢复在一个事务中
- 商品删除：删除商品和清理购物车在一个事务中

### 3.4 购物车模块

#### 3.4.1 功能描述
- 添加商品到购物车
- 修改商品数量
- 删除购物车项
- 查询用户购物车

#### 3.4.2 核心逻辑

**CartService.java - 添加到购物车**：
```java
public void add(Cart cart) {
    // 检查是否已存在
    Cart existCart = cartMapper.selectByUserIdAndGoodsId(
        cart.getUserId(), cart.getGoodsId()
    );
    
    if (existCart != null) {
        // 已存在则累加数量
        existCart.setNum(existCart.getNum() + cart.getNum());
        cartMapper.updateById(existCart);
    } else {
        // 不存在则新增
        cart.setTime(DateUtil.now());
        cartMapper.insert(cart);
    }
}
```

### 3.5 数据统计模块

#### 3.5.1 功能描述
- 总体统计数据
- 近7天销售趋势（折线图）
- 分类销售占比（饼图）

#### 3.5.2 核心代码

**WebController.java - 总体统计**：
```java
@GetMapping("/count")
public Result count() {
    // 1. 查询所有未取消的订单
    List<Orders> ordersList = ordersService.selectAll(null)
        .stream()
        .filter(o -> !o.getStatus().equals("已取消"))
        .toList();
    
    // 2. 计算总收入
    BigDecimal total = ordersList.stream()
        .map(Orders::getTotal)
        .reduce(BigDecimal::add)
        .orElse(BigDecimal.ZERO);
    
    // 3. 计算今日收入
    String todayDate = DateUtil.today();
    BigDecimal today = ordersList.stream()
        .filter(o -> o.getTime().contains(todayDate))
        .map(Orders::getTotal)
        .reduce(BigDecimal::add)
        .orElse(BigDecimal.ZERO);
    
    // 4. 统计商品数和用户数
    Integer goods = goodsService.selectAll(null).size();
    Integer user = userService.selectByAll(null).size();
    
    // 5. 封装结果
    Map<String, Object> map = new HashMap<>();
    map.put("total", total);    // 总收入
    map.put("today", today);    // 今日收入
    map.put("goods", goods);    // 商品总数
    map.put("user", user);      // 用户总数
    
    return Result.success(map);
}
```

**WebController.java - 折线图数据**：
```java
@GetMapping("/selectLine")
public Result selectLine() {
    // 1. 获取近7天日期
    Date date = new Date();
    DateTime start = DateUtil.offsetDay(date, -6);
    List<DateTime> dateTimes = DateUtil.rangeToList(
        start, date, DateField.DAY_OF_YEAR
    );
    List<String> dateStrList = dateTimes.stream()
        .map(dt -> DateUtil.format(dt, "MM-dd"))
        .sorted()
        .toList();
    
    // 2. 查询所有有效订单
    List<Orders> ordersList = ordersService.selectAll(null)
        .stream()
        .filter(o -> !o.getStatus().equals("已取消"))
        .toList();
    
    int year = DateUtil.year(date);
    ArrayList<BigDecimal> countList = new ArrayList<>();
    
    // 3. 按日期分组统计销售额
    for (String day : dateStrList) {
        BigDecimal total = ordersList.stream()
            .filter(o -> o.getTime().contains(String.valueOf(year)) 
                      && o.getTime().contains(day))
            .map(Orders::getTotal)
            .reduce(BigDecimal::add)
            .orElse(BigDecimal.ZERO);
        countList.add(total);
    }
    
    Map<String, Object> map = new HashMap<>();
    map.put("date", dateStrList);   // 日期数组
    map.put("count", countList);    // 销售额数组
    
    return Result.success(map);
}
```

**WebController.java - 饼图数据**：
```java
@GetMapping("/selectPie")
public Result selectPie() {
    List<Map<String, Object>> list = new ArrayList<>();
    List<Category> categoryList = categoryService.selectAll(null);
    
    for (Category category : categoryList) {
        Map<String, Object> map = new HashMap<>();
        map.put("name", category.getName());
        
        BigDecimal total = BigDecimal.ZERO;
        List<OrderDetail> detailList = orderDetailMapper.selectAll(null);
        
        // 统计该分类下所有订单的销售额
        for (OrderDetail detail : detailList) {
            Integer orderId = detail.getOrderId();
            Orders orders = ordersService.selectById(orderId);
            
            if (!orders.getStatus().equals("已取消")) {
                Integer goodsId = detail.getGoodsId();
                Goods goods = goodsService.selectById(goodsId);
                
                if (goods.getCategoryId().equals(category.getId())) {
                    total = total.add(orders.getTotal());
                }
            }
        }
        
        map.put("value", total);
        if (total.compareTo(BigDecimal.ZERO) > 0) {
            list.add(map);
        }
    }
    
    return Result.success(list);
}
```

### 3.6 文件上传模块

#### 3.6.1 功能描述
- 图片上传（商品图片、头像等）
- 文件下载
- WangEditor 富文本编辑器图片上传

#### 3.6.2 核心代码

**FileController.java - 文件上传**：
```java
@PostMapping("/upload")
public Result upload(MultipartFile file) {
    // 1. 生成唯一文件名（时间戳-原文件名）
    String fileName = System.currentTimeMillis() + "-" + file.getOriginalFilename();
    String realFilePath = filePath + fileName;
    
    // 2. 确保目录存在
    if (!FileUtil.isDirectory(filePath)) {
        FileUtil.mkdir(filePath);
    }
    
    // 3. 保存文件
    FileUtil.writeBytes(file.getBytes(), realFilePath);
    
    // 4. 返回访问URL
    String url = fileBaseUrl + ":" + port + "/files/download/" + fileName;
    return Result.success(url);
}
```

**FileController.java - 文件下载**：
```java
@GetMapping("/download/{fileName}")
public void download(@PathVariable String fileName, HttpServletResponse response) {
    // 1. 设置响应头
    response.setHeader("Content-Disposition", 
        "attachment;filename=" + URLEncoder.encode(fileName, StandardCharsets.UTF_8));
    
    // 2. 读取文件
    String realFilePath = filePath + fileName;
    byte[] bytes = FileUtil.readBytes(realFilePath);
    
    // 3. 输出到响应流
    ServletOutputStream os = response.getOutputStream();
    os.write(bytes);
    os.flush();
    os.close();
}
```

**存储路径**：
```
项目根目录/files/
├── 1762848285522-商品图片.jpg
├── 1762848430235-头像.png
└── ...
```

---

## 4. 数据库设计

### 4.1 数据库配置

**application.yml**：
```yaml
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    username: root
    password: syk123456
    url: jdbc:mysql://localhost:3306/code2026?useUnicode=true&characterEncoding=utf-8&allowMultiQueries=true&useSSL=false&serverTimezone=GMT%2b8&allowPublicKeyRetrieval=true
  
  servlet:
    multipart:
      max-file-size: 100MB      # 单个文件最大100MB
      max-request-size: 100MB   # 请求最大100MB

mybatis:
  mapper-locations: classpath:mapper/*.xml
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl  # SQL日志
    map-underscore-to-camel-case: true  # 下划线转驼峰
```

### 4.2 数据表清单

| 表名 | 说明 | 记录数估算 |
|------|------|-----------|
| user | 用户表 | 1000+ |
| admin | 管理员表 | 10+ |
| goods | 商品表 | 500+ |
| category | 分类表 | 20+ |
| orders | 订单表 | 5000+ |
| order_detail | 订单明细表 | 10000+ |
| cart | 购物车表 | 2000+ |
| collect | 收藏表 | 3000+ |
| comment | 评论表 | 2000+ |
| carousel | 轮播图表 | 10+ |
| recharge | 充值记录表 | 1000+ |

### 4.3 关键表结构

#### 4.3.1 商品表（goods）

```sql
CREATE TABLE `goods` (
  `id` INT PRIMARY KEY AUTO_INCREMENT COMMENT '商品ID',
  `name` VARCHAR(100) NOT NULL COMMENT '商品名称',
  `img` VARCHAR(255) COMMENT '商品图片URL',
  `price` DECIMAL(10,2) NOT NULL COMMENT '商品价格',
  `description` VARCHAR(500) COMMENT '商品简介',
  `content` TEXT COMMENT '商品详情',
  `store` INT DEFAULT 0 COMMENT '库存数量',
  `category_id` INT COMMENT '分类ID（外键）',
  `status` VARCHAR(20) DEFAULT '上架' COMMENT '上架状态',
  `views` INT DEFAULT 0 COMMENT '浏览量',
  `sale_count` INT DEFAULT 0 COMMENT '销量',
  `recommend` VARCHAR(10) DEFAULT '否' COMMENT '是否推荐',
  `time` VARCHAR(50) COMMENT '创建时间'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**索引设计**：
- PRIMARY KEY: `id`
- INDEX: `category_id`（分类查询优化）
- INDEX: `status`（上下架筛选）

#### 4.3.2 订单表（orders）

```sql
CREATE TABLE `orders` (
  `id` INT PRIMARY KEY AUTO_INCREMENT COMMENT '订单ID',
  `order_no` VARCHAR(50) UNIQUE NOT NULL COMMENT '订单编号',
  `total` DECIMAL(10,2) NOT NULL COMMENT '订单总额',
  `user_id` INT NOT NULL COMMENT '用户ID（外键）',
  `status` VARCHAR(20) DEFAULT '待接单' COMMENT '订单状态',
  `time` VARCHAR(50) COMMENT '下单时间',
  `deliver_type` VARCHAR(50) COMMENT '配送类型',
  `address` VARCHAR(255) COMMENT '收货地址',
  `deliver` VARCHAR(50) COMMENT '配送人'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**订单状态**：
- 待接单
- 已接单
- 配送中
- 已完成
- 已取消

**索引设计**：
- PRIMARY KEY: `id`
- UNIQUE: `order_no`（订单号唯一）
- INDEX: `user_id`（用户订单查询）
- INDEX: `status`（状态筛选）

#### 4.3.3 订单明细表（order_detail）

```sql
CREATE TABLE `order_detail` (
  `id` INT PRIMARY KEY AUTO_INCREMENT COMMENT '明细ID',
  `order_id` INT NOT NULL COMMENT '订单ID（外键）',
  `goods_id` INT NOT NULL COMMENT '商品ID（外键）',
  `goods_name` VARCHAR(100) COMMENT '商品名称（冗余）',
  `goods_img` VARCHAR(255) COMMENT '商品图片（冗余）',
  `goods_price` DECIMAL(10,2) COMMENT '商品单价（冗余）',
  `num` INT NOT NULL COMMENT '购买数量'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**设计说明**：
- 冗余商品名称、图片、价格字段
- 避免商品修改后影响历史订单显示
- 保证订单数据的完整性和不可变性

**索引设计**：
- PRIMARY KEY: `id`
- INDEX: `order_id`（订单明细查询）
- INDEX: `goods_id`（商品销售统计）

---

## 5. 接口设计规范

### 5.1 RESTful API 规范

#### 5.1.1 URL 命名规范

| 操作 | HTTP 方法 | URL 示例 | 说明 |
|------|----------|---------|------|
| 查询列表 | GET | `/goods/selectAll` | 查询所有商品 |
| 分页查询 | GET | `/goods/selectPage?pageNum=1&pageSize=10` | 分页查询 |
| 详情查询 | GET | `/goods/selectById/{id}` | 根据ID查询 |
| 新增 | POST | `/goods/add` | 添加商品 |
| 修改 | PUT | `/goods/update` | 更新商品 |
| 删除 | DELETE | `/goods/delete/{id}` | 删除商品 |

#### 5.1.2 请求参数规范

**GET 请求**：
- 查询参数通过 URL 传递
- 支持动态条件查询

```java
@GetMapping("/selectAll")
public Result selectAll(Goods goods) {
    // goods 对象自动接收查询参数
    List<Goods> list = goodsService.selectAll(goods);
    return Result.success(list);
}
```

**POST/PUT 请求**：
- JSON 格式请求体
- 使用 `@RequestBody` 接收

```java
@PostMapping("/add")
public Result add(@RequestBody Goods goods) {
    goodsService.add(goods);
    return Result.success();
}
```

**DELETE 请求**：
- 路径参数传递 ID

```java
@DeleteMapping("/delete/{id}")
public Result deleteById(@PathVariable Integer id) {
    goodsService.deleteById(id);
    return Result.success();
}
```

### 5.2 接口清单

#### 5.2.1 通用接口（WebController）

| 接口 | 方法 | 说明 |
|------|------|------|
| `/` | GET | 默认接口（健康检查） |
| `/login` | POST | 用户登录 |
| `/register` | POST | 用户注册 |
| `/updatePassword` | PUT | 修改密码 |
| `/count` | GET | 总体统计 |
| `/selectLine` | GET | 折线图数据 |
| `/selectPie` | GET | 饼图数据 |

#### 5.2.2 商品接口（GoodsController）

| 接口 | 方法 | 说明 |
|------|------|------|
| `/goods/add` | POST | 添加商品 |
| `/goods/delete/{id}` | DELETE | 删除商品 |
| `/goods/update` | PUT | 更新商品 |
| `/goods/selectById/{id}` | GET | 查询商品详情 |
| `/goods/selectAll` | GET | 查询商品列表 |
| `/goods/selectPage` | GET | 分页查询商品 |

#### 5.2.3 订单接口（OrdersController）

| 接口 | 方法 | 说明 |
|------|------|------|
| `/orders/add` | POST | 创建订单 |
| `/orders/delete/{id}` | DELETE | 删除订单 |
| `/orders/update` | PUT | 更新订单状态 |
| `/orders/selectById/{id}` | GET | 查询订单详情 |
| `/orders/selectAll` | GET | 查询订单列表 |
| `/orders/selectPage` | GET | 分页查询订单 |

#### 5.2.4 其他接口

类似的商品管理接口适用于：
- 用户管理（UserController）
- 管理员管理（AdminController）
- 购物车管理（CartController）
- 分类管理（CategoryController）
- 轮播图管理（CarouselController）
- 评论管理（CommentController）
- 收藏管理（CollectController）
- 充值管理（RechargeController）

### 5.3 文件接口（FileController）

| 接口 | 方法 | 说明 |
|------|------|------|
| `/files/upload` | POST | 文件上传 |
| `/files/download/{fileName}` | GET | 文件下载 |
| `/files/wang/upload` | POST | WangEditor 上传 |

---

## 6. 安全性设计

### 6.1 身份认证

**当前实现**：
- 基于角色的简单认证
- 前端 localStorage 存储用户信息
- 每次请求携带用户信息进行验证

**局限性**：
- 无 Token 机制
- 无会话超时
- 无刷新 Token

**改进建议**：
- 引入 JWT（JSON Web Token）
- 实现 Token 过期和刷新机制
- 添加拦截器验证 Token

### 6.2 权限控制

**角色划分**：
- **普通用户**：只能访问用户相关接口
- **管理员**：可以访问所有管理接口

**当前实现**：
- 前端路由守卫
- 后端无强制权限验证

**改进建议**：
- 添加 Spring Security
- 实现基于角色的访问控制（RBAC）
- 接口级别权限验证

### 6.3 数据安全

#### 6.3.1 SQL 注入防护

**MyBatis 参数化查询**：
```xml
<!-- 安全：使用 #{ } -->
<select id="selectById">
    select * from goods where id = #{id}
</select>

<!-- 危险：使用 ${ } -->
<select id="selectById">
    select * from goods where id = ${id}  <!-- SQL注入风险 -->
</select>
```

#### 6.3.2 XSS 防护

**前端输入验证**：
- Element Plus 表单验证
- 特殊字符转义

**后端数据过滤**：
- 建议添加 HTML 过滤
- 使用 Jsoup 清理 HTML 标签

#### 6.3.3 密码安全

**当前实现**：
- 明文存储（⚠️ 安全风险）

**改进建议**：
```java
// 使用 BCrypt 加密
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;

BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
String encodedPassword = encoder.encode(rawPassword);
boolean matches = encoder.matches(rawPassword, encodedPassword);
```

### 6.4 文件上传安全

**当前实现**：
- 文件大小限制：100MB
- 文件名使用时间戳 + 原文件名

**改进建议**：
- 文件类型白名单验证
- 病毒扫描
- 文件内容检测
- 存储到 OSS（阿里云、腾讯云）

---

## 7. 性能优化

### 7.1 数据库优化

#### 7.1.1 索引优化

**已建立的索引**：
- 主键索引：所有表的 `id` 字段
- 外键索引：`category_id`, `user_id`, `order_id`, `goods_id`
- 唯一索引：`order_no`, `username`

**优化建议**：
```sql
-- 商品搜索优化
CREATE INDEX idx_goods_name ON goods(name);

-- 订单时间查询优化
CREATE INDEX idx_orders_time ON orders(time);

-- 联合索引（常用查询组合）
CREATE INDEX idx_user_status ON orders(user_id, status);
```

#### 7.1.2 查询优化

**N+1 问题**：
```java
// ❌ 不良实践：循环查询
for (Orders order : ordersList) {
    List<OrderDetail> details = orderDetailMapper.selectByOrderId(order.getId());
    order.setOrderDetailList(details);
}

// ✅ 优化方案：批量查询
List<Integer> orderIds = ordersList.stream()
    .map(Orders::getId)
    .collect(Collectors.toList());
Map<Integer, List<OrderDetail>> detailMap = orderDetailMapper
    .selectByOrderIds(orderIds)
    .stream()
    .collect(Collectors.groupingBy(OrderDetail::getOrderId));
```

**分页查询**：
- 使用 PageHelper 物理分页
- 避免一次性加载大量数据

### 7.2 缓存优化

**当前实现**：
- 无缓存机制

**改进建议**：

#### 7.2.1 Redis 缓存

```java
@Service
public class GoodsService {
    
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
    
    public Goods selectById(Integer id) {
        String key = "goods:" + id;
        
        // 1. 先查缓存
        Goods goods = (Goods) redisTemplate.opsForValue().get(key);
        if (goods != null) {
            return goods;
        }
        
        // 2. 缓存未命中，查数据库
        goods = goodsMapper.selectById(id);
        
        // 3. 写入缓存（过期时间 1 小时）
        redisTemplate.opsForValue().set(key, goods, 1, TimeUnit.HOURS);
        
        return goods;
    }
    
    public void updateById(Goods goods) {
        goodsMapper.updateById(goods);
        
        // 删除缓存
        String key = "goods:" + goods.getId();
        redisTemplate.delete(key);
    }
}
```

#### 7.2.2 缓存策略

**适合缓存的数据**：
- 商品信息（读多写少）
- 分类列表（几乎不变）
- 轮播图（变化频率低）
- 首页推荐商品

**不适合缓存的数据**：
- 订单状态（实时性要求高）
- 库存数量（频繁变化）
- 用户余额（准确性要求高）

### 7.3 代码优化

#### 7.3.1 Stream API 优化

```java
// ❌ 传统方式
List<Orders> validOrders = new ArrayList<>();
for (Orders order : allOrders) {
    if (!"已取消".equals(order.getStatus())) {
        validOrders.add(order);
    }
}

// ✅ Stream 方式
List<Orders> validOrders = allOrders.stream()
    .filter(o -> !"已取消".equals(o.getStatus()))
    .collect(Collectors.toList());
```

#### 7.3.2 批量操作

```java
// ❌ 逐条插入
for (OrderDetail detail : detailList) {
    orderDetailMapper.insert(detail);
}

// ✅ 批量插入（MyBatis 批量）
orderDetailMapper.batchInsert(detailList);
```

### 7.4 连接池优化

**HikariCP 配置**（Spring Boot 默认）：
```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20        # 最大连接数
      minimum-idle: 5              # 最小空闲连接
      connection-timeout: 30000    # 连接超时时间
      idle-timeout: 600000         # 空闲超时时间
      max-lifetime: 1800000        # 连接最大生命周期
```

---

## 8. 异常处理机制

### 8.1 异常分类

#### 8.1.1 自定义异常

**CustomException.java**：
```java
public class CustomException extends RuntimeException {
    private String msg;
    
    public CustomException(String msg) {
        this.msg = msg;
    }
    
    public String getMsg() {
        return msg;
    }
}
```

**使用场景**：
- 业务逻辑错误（库存不足、余额不足）
- 参数验证失败
- 权限不足

#### 8.1.2 业务异常

**BusinessException.java**：
```java
public class BusinessException extends RuntimeException {
    // 用于区分业务层面的异常
}
```

### 8.2 全局异常处理

**GlobalExceptionHandler.java**：
```java
@ControllerAdvice(basePackages = "com.example.controller")
public class GlobalExceptionHandler {
    
    private static final Log log = LogFactory.get();
    
    // 捕获所有未处理的异常
    @ExceptionHandler(Exception.class)
    @ResponseBody
    public Result error(HttpServletRequest request, Exception e) {
        log.error("异常信息：", e);
        return Result.error();  // 返回通用错误消息
    }
    
    // 捕获自定义异常
    @ExceptionHandler(CustomException.class)
    @ResponseBody
    public Result customError(HttpServletRequest request, CustomException e) {
        return Result.error(e.getMsg());  // 返回具体错误消息
    }
}
```

### 8.3 异常使用示例

**OrdersService.java**：
```java
@Transactional
public void add(Orders orders) {
    // ...
    
    // 检查库存
    if (goods.getStore() < cart.getNum()) {
        throw new CustomException(goods.getName() + "商品库存不足");
    }
    
    // 检查余额
    if (user.getAccount().compareTo(totalPrice) < 0) {
        throw new CustomException("对不起，您的账户余额不足，请充值！");
    }
    
    // ...
}
```

**前端接收**：
```javascript
request.post('/orders/add', orderData).then(res => {
  if (res.code === '200') {
    ElMessage.success('下单成功')
  } else {
    ElMessage.error(res.msg)  // 显示具体错误消息
  }
})
```

### 8.4 日志记录

**Hutool Log**：
```java
private static final Log log = LogFactory.get();

// 错误日志
log.error("异常信息：", e);

// 信息日志
log.info("订单创建成功，订单号：{}", orderNo);

// 调试日志
log.debug("查询参数：{}", goods);
```

**日志级别**：
- ERROR：错误信息（必须记录）
- WARN：警告信息
- INFO：重要业务流程
- DEBUG：调试信息（生产环境关闭）

---

## 9. 工具类设计

### 9.1 CopyUtils - 代码生成工具

**功能**：快速生成 CRUD 代码

**使用方法**：
```java
public static void main(String[] args) {
    // 从 Category 复制生成 Comment 的代码
    copyMapperXml("Category", "Comment");
    copyMapper("Category", "Comment");
    copyService("Category", "Comment");
    copyController("Category", "Comment");
    copyVue("Category", "Comment");
}
```

**生成文件**：
- CommentMapper.xml
- CommentMapper.java
- CommentService.java
- CommentController.java
- Comment.vue

**优势**：
- 提高开发效率
- 保持代码风格一致
- 减少重复劳动

### 9.2 Hutool 工具库

**常用工具**：

**日期工具**：
```java
import cn.hutool.core.date.DateUtil;

String now = DateUtil.now();              // 2025-12-02 16:20:00
String today = DateUtil.today();          // 2025-12-02
DateTime date = DateUtil.parse("2025-12-02");
```

**随机数工具**：
```java
import cn.hutool.core.util.RandomUtil;

String randomNum = RandomUtil.randomNumbers(4);  // 4位随机数字
```

**文件工具**：
```java
import cn.hutool.core.io.FileUtil;

FileUtil.writeBytes(bytes, filePath);     // 写入文件
byte[] bytes = FileUtil.readBytes(filePath); // 读取文件
FileUtil.mkdir(path);                     // 创建目录
```

**字符串工具**：
```java
import cn.hutool.core.util.StrUtil;

StrUtil.replace(str, old, new);           // 替换字符串
StrUtil.lowerFirst(str);                  // 首字母小写
StrUtil.isBlank(str);                     // 判断空字符串
```

---

## 10. 部署与运维

### 10.1 开发环境

**环境要求**：
- JDK 21+
- Maven 3.6+
- MySQL 8.0+
- IDE：IntelliJ IDEA

**启动步骤**：
```bash
# 1. 克隆项目
git clone <repository-url>

# 2. 导入数据库
mysql -u root -p < code2026.sql

# 3. 修改配置
# 编辑 application.yml 中的数据库密码

# 4. 启动项目
cd springboot
mvn spring-boot:run

# 或使用 IDEA 直接运行 SpringbootApplication.java
```

**访问地址**：
- 后端 API：http://localhost:9090
- 文件访问：http://localhost:9090/files/download/{fileName}

### 10.2 生产环境部署

#### 10.2.1 打包

```bash
# Maven 打包
mvn clean package -DskipTests

# 生成 target/springboot-0.0.1-SNAPSHOT.jar
```

#### 10.2.2 运行

```bash
# 后台运行
nohup java -jar springboot-0.0.1-SNAPSHOT.jar > app.log 2>&1 &

# 指定端口
java -jar springboot-0.0.1-SNAPSHOT.jar --server.port=8080

# 指定配置文件
java -jar springboot-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

#### 10.2.3 Nginx 反向代理

```nginx
server {
    listen 80;
    server_name api.yourdomain.com;
    
    location / {
        proxy_pass http://localhost:9090;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### 10.3 监控与维护

#### 10.3.1 日志管理

**日志文件位置**：
```
项目根目录/
├── app.log          # 应用日志
└── files/           # 上传文件
```

**日志轮转**（使用 logrotate）：
```bash
/var/log/springboot/*.log {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    create 0644 root root
}
```

#### 10.3.2 数据库备份

**定时备份脚本**：
```bash
#!/bin/bash
BACKUP_DIR="/backup/mysql"
DATE=$(date +%Y%m%d_%H%M%S)
mysqldump -u root -psyk123456 code2026 > $BACKUP_DIR/code2026_$DATE.sql

# 保留最近30天的备份
find $BACKUP_DIR -name "*.sql" -mtime +30 -delete
```

**Crontab 定时任务**：
```bash
# 每天凌晨2点备份
0 2 * * * /path/to/backup.sh
```

#### 10.3.3 性能监控

**JVM 监控**：
```bash
# 查看 JVM 参数
jinfo <pid>

# 查看内存使用
jstat -gc <pid> 1000

# 线程dump
jstack <pid> > thread_dump.txt
```

**建议使用工具**：
- VisualVM
- JConsole
- Arthas（阿里开源诊断工具）

---

## 11. 扩展性与维护

### 11.1 代码规范

#### 11.1.1 命名规范

**类名**：大驼峰命名法（PascalCase）
```java
public class GoodsService { }
public class OrdersController { }
```

**方法名**：小驼峰命名法（camelCase）
```java
public void selectAll() { }
public void deleteById() { }
```

**变量名**：小驼峰命名法
```java
private Integer categoryId;
private String categoryName;
```

**常量名**：全大写 + 下划线
```java
private static final String UPLOAD_PATH = "/files";
```

#### 11.1.2 注释规范

**类注释**：
```java
/**
 * 商品业务处理
 * @author Your Name
 * @date 2025-12-02
 */
@Service
public class GoodsService { }
```

**方法注释**：
```java
/**
 * 新增商品
 * @param goods 商品对象
 */
public void add(Goods goods) { }
```

### 11.2 模块化扩展

#### 11.2.1 新增业务模块步骤

1. **创建实体类**（entity）
2. **创建 Mapper 接口**（mapper）
3. **创建 Mapper.xml**（resources/mapper）
4. **创建 Service**（service）
5. **创建 Controller**（controller）
6. **使用 CopyUtils 快速生成**

#### 11.2.2 示例：添加优惠券模块

```java
// 1. 实体类
public class Coupon {
    private Integer id;
    private String name;
    private BigDecimal amount;
    // ...
}

// 2. Mapper
public interface CouponMapper {
    List<Coupon> selectAll(Coupon coupon);
    // ...
}

// 3. Service
@Service
public class CouponService {
    @Resource
    private CouponMapper couponMapper;
    
    public void add(Coupon coupon) { }
    // ...
}

// 4. Controller
@RestController
@RequestMapping("/coupon")
public class CouponController {
    @Resource
    private CouponService couponService;
    
    @PostMapping("/add")
    public Result add(@RequestBody Coupon coupon) { }
    // ...
}
```

### 11.3 版本管理

**Git 工作流**：
```bash
# 开发分支
git checkout -b feature/coupon-module

# 提交代码
git add .
git commit -m "feat: 添加优惠券模块"

# 合并到主分支
git checkout main
git merge feature/coupon-module
```

**版本号规范**（Semantic Versioning）：
- v1.0.0：初始版本
- v1.1.0：新增功能
- v1.0.1：Bug 修复

---

## 12. 总结与展望

### 12.1 项目亮点

✅ **技术栈先进**：Spring Boot 3.3.1 + Java 21  
✅ **架构清晰**：经典三层架构，职责分明  
✅ **代码规范**：统一的编码风格和接口规范  
✅ **事务管理**：关键业务使用事务保证数据一致性  
✅ **异常处理**：全局异常处理，友好的错误提示  
✅ **工具完善**：Hutool 工具库，代码生成工具  

### 12.2 不足之处

⚠️ **安全性**：缺少 JWT、Spring Security  
⚠️ **缓存**：未使用 Redis 缓存  
⚠️ **密码**：明文存储，应使用 BCrypt 加密  
⚠️ **测试**：缺少单元测试和集成测试  
⚠️ **文档**：缺少 Swagger API 文档  
⚠️ **监控**：缺少 Actuator 监控端点  

### 12.3 改进建议

#### 短期优化（1-2周）
1. 添加 JWT 身份认证
2. 引入 Redis 缓存热点数据
3. 密码 BCrypt 加密
4. 添加 Swagger 文档
5. 完善单元测试

#### 中期优化（1-2月）
1. 引入 Spring Security
2. 实现 RBAC 权限控制
3. 添加 Actuator 监控
4. 集成日志系统（ELK）
5. 数据库读写分离

#### 长期规划（3-6月）
1. 微服务架构改造
2. 消息队列（RabbitMQ/Kafka）
3. 分布式缓存（Redis Cluster）
4. 容器化部署（Docker + K8s）
5. CI/CD 自动化部署

### 12.4 学习价值

本项目适合作为：
- 🎓 **毕业设计**：完整的前后端分离项目
- 📚 **学习案例**：Spring Boot 最佳实践
- 💼 **求职作品**：展示全栈开发能力
- 🔧 **二次开发**：良好的扩展性基础

---

## 附录

### A. 常见问题（FAQ）

**Q1: 如何修改数据库密码？**  
A: 编辑 `application.yml` 中的 `spring.datasource.password`

**Q2: 文件上传路径在哪里？**  
A: 项目根目录下的 `/files` 文件夹

**Q3: 如何查看 SQL 日志？**  
A: 已在 `application.yml` 中配置 `StdOutImpl`，控制台会打印 SQL

**Q4: 分页参数如何传递？**  
A: GET 请求添加 `pageNum` 和 `pageSize` 参数

**Q5: 如何处理跨域问题？**  
A: 已配置 `CorsConfig`，允许所有来源跨域

### B. 参考资料

- [Spring Boot 官方文档](https://spring.io/projects/spring-boot)
- [MyBatis 官方文档](https://mybatis.org/mybatis-3/)
- [Hutool 工具库文档](https://www.hutool.cn/)
- [PageHelper 分页插件](https://github.com/pagehelper/Mybatis-PageHelper)

### C. 联系方式

如有问题，请联系项目维护者或参考项目 README。

---

**文档版本**：v1.0  
**最后更新**：2025-12-02  
**作者**：AI Assistant  
**适用项目**：江西师范大学校园购物商城 - Spring Boot 后端
