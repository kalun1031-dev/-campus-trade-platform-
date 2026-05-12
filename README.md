# -campus-trade-platform-
以Node.js、Express和MongoDB的核心打造一个三层“校园二手交易平台”。 它配备了教育邮件认证、微信/支付支付、AI集成以及多层安全，打造安全实用的学生对学生交易环境。
# 校园二手交易平台 - Code Wiki

## 📋 文档概述

本文档为校园二手交易平台（campus-trade-platform）的完整代码文档，涵盖项目架构、核心模块、关键实现、依赖关系及运行指南。

**项目名称**: campus-trade-platform  
**版本**: 1.0.0  
**技术栈**: Node.js + Express + MongoDB + MySQL + 微信支付 + 支付宝

---

## 🏗️ 一、项目整体架构

### 1.1 架构设计

本项目采用经典的**三层架构设计**：

```
┌─────────────────────────────────────────────────────────┐
│                    表现层 (Routes)                       │
│  用户路由、管理路由、商品路由、订单路由、支付路由等         │
├─────────────────────────────────────────────────────────┤
│                    业务逻辑层 (Services)                  │
│  用户服务、订单服务、支付服务、商品服务、通知服务等         │
├─────────────────────────────────────────────────────────┤
│                    数据访问层 (Models)                    │
│  MongoDB模型：User、Product、Order、Payment等             │
├─────────────────────────────────────────────────────────┤
│                    中间件层 (Middlewares)                 │
│  认证、验证、内容过滤、安全检查、CSRF保护等                │
├─────────────────────────────────────────────────────────┤
│                    基础设施层                             │
│  数据库配置、工具函数、静态资源                            │
└─────────────────────────────────────────────────────────┘
```

### 1.2 技术栈

- **运行时**: Node.js
- **Web框架**: Express.js 4.18.2
- **数据库**: MongoDB 8.1.1（主数据库）+ MySQL（辅助）
- **认证**: JWT (jsonwebtoken 9.0.2)
- **密码加密**: bcryptjs
- **安全**: helmet、xss-clean、express-rate-limit、mongo-sanitize
- **支付集成**: 微信支付(wechatpay-node-v3)、支付宝(alipay-sdk)
- **文件上传**: multer
- **二维码生成**: qrcode

---

## 📁 二、项目目录结构

```
交易demo/
├── config/                    # 配置文件
│   ├── db.js                 # MySQL数据库连接配置
│   └── init.sql              # MySQL初始化SQL脚本
├── middlewares/               # 中间件
│   ├── auth.js               # JWT认证中间件
│   ├── banCheck.js           # 封禁检查中间件
│   ├── contentFilter.js       # 内容过滤中间件（违禁词检测）
│   ├── csrf.js               # CSRF保护中间件
│   ├── enhancedValidation.js  # 增强验证中间件
│   ├── paymentSecurity.js     # 支付安全中间件
│   └── validation.js          # 通用验证中间件
├── models/                     # 数据模型
│   ├── User.js               # 用户模型
│   ├── Product.js            # 商品模型
│   ├── Order.js              # 订单模型
│   ├── Payment.js            # 支付记录模型
│   ├── TransactionRecord.js   # 交易记录模型
│   ├── Cart.js               # 购物车模型
│   ├── Address.js            # 收货地址模型
│   ├── Category.js           # 商品分类模型
│   ├── Coupon.js             # 优惠券模型
│   ├── Review.js             # 评价模型
│   ├── AfterSale.js          # 售后模型
│   ├── Notification.js       # 通知模型
│   ├── Message.js            # 消息模型
│   ├── Conversation.js       # 对话模型
│   ├── Complaint.js          # 投诉模型
│   ├── CustomerServiceChat.js # 客服聊天模型
│   ├── Bargain.js            # 议价模型
│   ├── Favorite.js          # 收藏模型
│   ├── AdminRole.js          # 管理员角色模型
│   ├── AuditLog.js           # 审计日志模型
│   ├── School.js             # 学校模型
│   ├── Settlement.js        # 结算模型
│   ├── Ad.js                 # 广告模型
│   ├── AdStats.js            # 广告统计模型
│   ├── ProductStats.js       # 商品统计模型
│   ├── ProhibitedWord.js     # 违禁词模型
│   └── UserAuth.js           # 用户认证模型
├── public/                     # 静态资源
│   ├── index.html            # 首页
│   ├── app.js                # 前端JavaScript
│   └── styles.css            # 样式文件
├── routes/                     # 路由定义
│   ├── users.js              # 用户路由
│   ├── products.js           # 商品路由
│   ├── orders.js             # 订单路由
│   ├── payment.js            # 支付路由
│   ├── paymentAccounts.js    # 支付账户路由
│   ├── paymentStats.js       # 支付统计路由
│   ├── reviews.js            # 评价路由
│   ├── afterSales.js         # 售后路由
│   ├── admin.js             # 管理员路由
│   ├── adminPermissions.js   # 权限管理路由
│   ├── customerService.js    # 客服路由
│   ├── complaints.js         # 投诉路由
│   ├── notifications.js      # 通知路由
│   ├── favorites.js          # 收藏路由
│   ├── bargains.js           # 议价路由
│   ├── conversations.js      # 对话路由
│   ├── messages.js           # 消息路由
│   ├── comments.js           # 评论路由
│   ├── cart.js               # 购物车路由
│   ├── ads.js                # 广告路由
│   ├── stats.js              # 统计路由
│   ├── settlement.js         # 结算路由
│   ├── prohibitedWords.js    # 违禁词管理路由
│   ├── auth.js               # 认证路由
│   ├── socialAuth.js         # 社交登录路由
│   └── deepseek.js           # AI服务路由
├── services/                  # 业务逻辑层
│   ├── userService.js        # 用户服务
│   ├── productService.js     # 商品服务
│   ├── orderService.js       # 订单服务
│   ├── paymentService.js     # 支付服务
│   ├── paymentAccountService.js # 支付账户服务
│   ├── paymentStatsService.js # 支付统计服务
│   ├── alipayPaymentService.js # 支付宝支付服务
│   ├── wechatPaymentService.js # 微信支付服务
│   ├── reviewService.js      # 评价服务
│   ├── afterSaleService.js   # 售后服务
│   ├── adminService.js       # 管理员服务
│   ├── customerService.js    # 客服服务
│   ├── complaintService.js   # 投诉服务
│   ├── conversationService.js # 对话服务
│   ├── cartService.js        # 购物车服务
│   ├── favoriteService.js    # 收藏服务
│   ├── bargainService.js     # 议价服务
│   ├── commentService.js     # 评论服务
│   ├── adService.js          # 广告服务
│   ├── statsService.js       # 统计服务
│   ├── settlementService.js  # 结算服务
│   ├── notificationQueue.js  # 通知队列服务
│   ├── hotScoreService.js     # 热度评分服务
│   ├── deepseekService.js    # DeepSeek AI服务
│   └── xuexinService.js      # 学信网认证服务
├── scripts/                    # 脚本文件
│   └── seedWords.js          # 违禁词初始化脚本
├── tests/                      # 测试文件
│   ├── security-filter.test.js
│   └── security-utils.test.js
├── utils/                      # 工具函数
│   ├── security.js           # 安全工具类
│   ├── response.js           # 响应封装
│   └── cache.js              # 缓存工具
├── server.js                   # 应用入口文件
├── package.json               # 项目配置文件
├── .env.social.example         # 社交登录环境变量示例
├── DEVELOPER_GUIDE.md         # 开发者指南
├── SOCIAL_AUTH_GUIDE.md       # 社交登录指南
└── OPTIMIZATION_REPORT.md     # 优化报告
```

---

## 🎯 三、核心模块详解

### 3.1 用户模块 (User)

**模型文件**: [models/User.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\models\User.js)

#### 用户模型结构

```javascript
{
  userId: String,           // 用户唯一标识（UUID）
  account: String,          // 账号
  name: String,             // 姓名
  email: String,            // 邮箱（.edu.cn结尾）
  phone: String,            // 手机号
  password: String,         // 密码（bcrypt加密）
  schoolId: ObjectId,       // 学校ID
  schoolName: String,       // 学校名称
  campus: String,           // 校区
  studentId: String,        // 学号
  xuexinImage: String,      // 学信网认证图片
  xuexinStatus: String,     // 学信网认证状态
  roles: [String],          // 角色数组
  avatar: String,          // 头像URL
  gender: String,          // 性别
  wechatOpenId: String,     // 微信OpenId
  qqOpenId: String,         // QQ OpenId
  isActive: Boolean,        // 是否激活
  securityQuestion: String, // 安全问题
  securityAnswer: String,   // 安全答案（加密）
  lastLoginAt: Date,        // 最后登录时间
  createdAt: Date,          // 创建时间
  updatedAt: Date           // 更新时间
}
```

#### 关键方法

| 方法名 | 功能说明 | 位置 |
|--------|---------|------|
| `comparePassword()` | 密码验证 | User.js:L41-43 |
| `findByPhone()` | 通过手机号查找用户 | User.js:L51-53 |
| `findByStudentId()` | 通过学号查找用户 | User.js:L55-57 |
| `register()` | 用户注册 | userService.js:L14-68 |
| `login()` | 用户登录 | userService.js:L90-128 |
| `loginWithWechat()` | 微信登录 | userService.js:L187-230 |
| `loginWithQQ()` | QQ登录 | userService.js:L232-275 |
| `updateUser()` | 更新用户信息 | userService.js:L282-313 |
| `resetPassword()` | 重置密码 | userService.js:L315-330 |

#### 密码强度要求

- 长度至少8位
- 必须包含小写字母
- 必须包含大写字母
- 必须包含数字

---

### 3.2 商品模块 (Product)

**模型文件**: [models/Product.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\models\Product.js)

#### 商品模型结构

```javascript
{
  productId: String,        // 商品唯一标识
  name: String,             // 商品名称
  category: String,         // 商品分类
  categoryId: ObjectId,     // 分类ID
  price: Number,            // 现价
  originalPrice: Number,    // 原价
  description: String,      // 商品描述
  specs: Array,             // 规格列表
  images: Array,            // 商品图片列表
  stock: Number,            // 库存
  stockWarning: Number,     // 库存预警值
  sales: Number,            // 销量
  location: String,         // 交易位置
  visibility: String,       // 可见性（public/school/private）
  schoolId: ObjectId,       // 所属学校
  schoolName: String,       // 学校名称
  sellerId: String,         // 卖家ID
  sellerName: String,       // 卖家名称
  sellerStudentId: String,  // 卖家学号
  isActive: Boolean,        // 是否上架
  isDeleted: Boolean,       // 是否删除
  hotScore: Number,         // 热度评分
  tradeMethod: {            // 交易方式
    type: String,           // shipping/offline/both
    offlineLocation: String,
    shippingFee: Number
  },
  priceHistory: [{          // 价格历史
    oldPrice: Number,
    newPrice: Number,
    modifiedAt: Date,
    modifiedBy: String
  }],
  hasPriceUpdate: Boolean,  // 是否有价格更新
  createdAt: Date,
  updatedAt: Date
}
```

#### 商品分类

| 分类代码 | 分类名称 | 图标 |
|---------|---------|------|
| textbook | 教材 | 📚 |
| digital | 数码 | 📱 |
| dorm | 宿舍用品 | 🛏️ |
| electric_vehicle | 电动车 | 🛵 |
| study_materials | 考研资料 | 📖 |

#### 关键方法

| 方法名 | 功能说明 | 位置 |
|--------|---------|------|
| `createProduct()` | 创建商品 | productService.js:L12-75 |
| `getProducts()` | 获取商品列表 | productService.js:L77-164 |
| `getProductById()` | 获取商品详情 | productService.js:L166-168 |
| `updateProduct()` | 更新商品 | productService.js:L170-210 |
| `deleteProduct()` | 删除商品 | productService.js:L228-240 |
| `getProductsBySeller()` | 获取卖家商品 | productService.js:L242-245 |
| `decreaseStock()` | 扣减库存 | productService.js:L247-263 |

---

### 3.3 订单模块 (Order)

**模型文件**: [models/Order.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\models\Order.js)

#### 订单模型结构

```javascript
{
  orderId: String,          // 订单号
  items: [{                 // 订单项
    productId: String,
    productName: String,
    productPrice: Number,
    productImage: String,
    quantity: Number,
    specs: Array
  }],
  totalAmount: Number,      // 订单总价
  discountAmount: Number,   // 折扣金额
  actualAmount: Number,      // 实际支付金额
  buyerId: String,           // 买家ID
  buyerName: String,         // 买家名称
  sellerId: String,          // 卖家ID
  sellerName: String,        // 卖家名称
  contactInfo: {             // 联系信息
    primaryPhone: String,
    backupPhone: String,
    wechat: String,
    qq: String
  },
  tradeMethod: String,       // 交易方式（shipping/offline）
  shippingAddress: {        // 收货地址
    name: String,
    phone: String,
    province: String,
    city: String,
    district: String,
    detail: String
  },
  offlineTrade: {           // 线下交易信息
    location: String,
    confirmedAt: Date,
    notes: String
  },
  shippingFee: Number,       // 运费
  status: String,           // 订单状态
  paymentStatus: String,     // 支付状态
  paymentMethod: String,    // 支付方式
  paymentTime: Date,         // 支付时间
  shippingTime: Date,       // 发货时间
  deliveredTime: Date,      // 收货时间
  completedTime: Date,      // 完成时间
  cancelledTime: Date,      // 取消时间
  refundReason: String,     // 退款原因
  couponId: String,         // 优惠券ID
  pointsUsed: Number,       // 使用积分
  createdAt: Date,
  updatedAt: Date
}
```

#### 订单状态流转

```
pending → paid → shipped → delivered → completed
   ↓        ↓
cancelled  refunded
```

**状态说明**:

| 状态 | 说明 | 可转换到 |
|-----|------|---------|
| pending | 待支付 | paid, cancelled |
| paid | 已支付 | shipped, cancelled |
| shipped | 已发货 | delivered |
| delivered | 已收货 | completed |
| completed | 已完成 | - |
| cancelled | 已取消 | - |
| refunded | 已退款 | - |

#### 关键方法

| 方法名 | 功能说明 | 位置 |
|--------|---------|------|
| `createOrder()` | 创建订单 | orderService.js:L9-141 |
| `getOrders()` | 获取订单列表 | orderService.js:L143-170 |
| `getOrderById()` | 获取订单详情 | orderService.js:L172-184 |
| `updateOrderStatus()` | 更新订单状态 | orderService.js:L186-236 |
| `getSellerOrders()` | 获取卖家订单 | orderService.js:L238-265 |
| `shipOrder()` | 发货 | orderService.js:L267-289 |
| `cancelOrder()` | 取消订单 | orderService.js:L291-293 |
| `completeOrder()` | 完成订单 | orderService.js:L295-297 |

---

### 3.4 支付模块 (Payment)

**模型文件**: [models/Payment.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\models\Payment.js)

#### 支付模型结构

```javascript
{
  paymentId: String,        // 支付单号
  orderId: String,           // 关联订单号
  userId: String,            // 用户ID
  amount: Number,            // 支付金额
  method: String,            // 支付方式（wechat/alipay）
  status: String,            // 支付状态
  transactionId: String,     // 第三方交易号
  qrCodeUrl: String,         // 二维码URL
  qrCodeContent: String,     // 二维码内容
  description: String,       // 描述
  subject: String,           // 订单主题
  paidAt: Date,             // 支付时间
  refundedAt: Date,         // 退款时间
  refundAmount: Number,      // 退款金额
  refundReason: String,     // 退款原因
  clientIp: String,         // 客户端IP
  deviceInfo: String,       // 设备信息
  errorMessage: String,      // 错误信息
  metadata: Mixed,          // 元数据
  retryCount: Number,        // 重试次数
  expiredAt: Date,          // 过期时间
  createdAt: Date,
  updatedAt: Date
}
```

#### 支付状态

| 状态 | 说明 |
|-----|------|
| pending | 待支付 |
| success | 支付成功 |
| failed | 支付失败 |
| refunded | 已退款 |
| cancelled | 已取消 |

#### 关键方法

| 方法名 | 功能说明 | 位置 |
|--------|---------|------|
| `createPayment()` | 创建支付 | paymentService.js:L88-156 |
| `createJsApiPayment()` | 创建JSAPI支付 | paymentService.js:L158-216 |
| `verifyPayment()` | 验证支付 | paymentService.js:L230-291 |
| `checkPaymentStatus()` | 检查支付状态 | paymentService.js:L293-333 |
| `handlePaymentSuccess()` | 处理支付成功 | paymentService.js:L335-359 |
| `cancelPayment()` | 取消支付 | paymentService.js:L410-451 |
| `createRefund()` | 创建退款 | paymentService.js:L453-515 |
| `partialRefund()` | 部分退款 | paymentService.js:L517-534 |
| `handleWechatCallback()` | 处理微信回调 | paymentService.js:L536-573 |
| `handleAlipayCallback()` | 处理支付宝回调 | paymentService.js:L575-604 |
| `cleanupExpiredPayments()` | 清理过期支付 | paymentService.js:L721-735 |

#### 支付超时机制

- 默认超时时间：30分钟（可配置）
- 自动清理过期支付记录
- 最大重试次数：3次

---

### 3.5 购物车模块 (Cart)

**模型文件**: [models/Cart.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\models\Cart.js)

#### 购物车模型结构

```javascript
{
  userId: String,            // 用户ID
  items: [{                 // 购物车项
    productId: String,
    productName: String,
    productPrice: Number,
    productImage: String,
    quantity: Number,
    specs: Array,
    addedAt: Date
  }],
  createdAt: Date,
  updatedAt: Date
}
```

#### 关键方法

| 方法名 | 功能说明 | 位置 |
|--------|---------|------|
| `addToCart()` | 添加商品到购物车 | cartService.js |
| `removeFromCart()` | 从购物车移除 | cartService.js |
| `updateQuantity()` | 更新数量 | cartService.js |
| `getCart()` | 获取购物车 | cartService.js |
| `clearCart()` | 清空购物车 | cartService.js |

---

## 🛡️ 四、中间件详解

### 4.1 认证中间件 (auth.js)

**文件位置**: [middlewares/auth.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\middlewares\auth.js)

#### 核心功能

```javascript
// JWT Token 验证
const authenticateToken = (req, res, next) => {
  // 支持两种模式：
  // 1. JWT Token: Bearer token_xxxxx
  // 2. 前端localStorage模式: token_xxxxx
}

// 角色权限检查
const requireRole = (role) => {
  return (req, res, next) => {
    // 检查用户是否具有指定角色
  };
};
```

#### 使用方式

```javascript
// 简单认证
router.get('/profile', authenticateToken, handler);

// 角色认证
router.get('/admin', authenticateToken, requireRole('admin'), handler);
```

---

### 4.2 内容过滤中间件 (contentFilter.js)

**文件位置**: [middlewares/contentFilter.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\middlewares\contentFilter.js)

#### 核心功能

| 函数名 | 功能说明 |
|--------|---------|
| `contentFilter()` | 内容过滤中间件，扫描请求体中的违禁词 |
| `checkProhibitedContent()` | 检查文本是否包含违禁词 |
| `sanitizeUserInput()` | 清理用户输入（HTML转义、长度限制） |
| `imageFilterMiddleware()` | 图片文件过滤（类型、大小） |
| `imageModerationMiddleware()` | 图片审核中间件 |

#### 违禁词检测

- 自动从数据库加载违禁词列表
- 10分钟缓存机制，减少数据库查询
- 支持动态更新词库
- 返回匹配的违规词汇列表

#### 图片过滤规则

- 允许格式：JPG/PNG/GIF/WebP/BMP
- 最大文件大小：10MB
- 检测文件名可疑扩展名

---

### 4.3 CSRF保护中间件 (csrf.js)

**文件位置**: [middlewares/csrf.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\middlewares/csrf.js)

#### 功能说明

- 生成CSRF Token
- 验证请求CSRF Token
- 支持Cookie和Header两种模式

---

### 4.4 封禁检查中间件 (banCheck.js)

**文件位置**: [middlewares/banCheck.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\middlewares/banCheck.js)

#### 功能说明

- 检查用户是否被封禁
- 封禁状态检查
- 自动拦截被封禁用户的操作请求

---

## 🔧 五、工具类详解

### 5.1 安全工具类 (security.js)

**文件位置**: [utils/security.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\utils/security.js)

#### 核心方法

| 方法名 | 功能说明 |
|--------|---------|
| `generateSecureToken()` | 生成安全随机Token |
| `hashPassword()` | 密码哈希（PBKDF2） |
| `verifyPassword()` | 密码验证 |
| `sanitizeHTML()` | HTML转义 |
| `isValidEmail()` | 邮箱格式验证 |
| `isValidPhone()` | 手机号格式验证 |
| `isValidStudentId()` | 学号格式验证 |
| `maskSensitiveData()` | 敏感数据脱敏 |
| `checkPasswordStrength()` | 密码强度检查 |
| `isSuspiciousRequest()` | 可疑请求检测 |
| `generateHMAC()` | HMAC签名生成 |
| `verifyHMAC()` | HMAC签名验证 |

#### 可疑请求检测

自动检测以下安全扫描工具：

- SQLMap
- Acunetix
- Nikto
- Nmap
- Masscan
- Hydra
- Python-requests
- Curl
- Wget
- Scrapy

---

### 5.2 响应封装工具 (response.js)

**文件位置**: [utils/response.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\utils/response.js)

#### 响应格式

```javascript
// 成功响应
success(data, message)

// 错误响应
error(message, code)

// 分页响应
pagination(data, page, limit, total)
```

---

## 📊 六、服务层详解

### 6.1 用户服务 (userService.js)

**文件位置**: [services/userService.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\services/userService.js)

#### 核心功能

1. **用户注册** (`register`)
   - 验证邮箱格式（.edu.cn结尾）
   - 密码强度验证
   - 密码确认验证
   - 隐私政策同意验证
   - 自动生成UUID和Token

2. **用户登录** (`login`)
   - 邮箱密码验证
   - 检查用户活跃状态
   - 处理长期未登录用户（自动下架商品）
   - 生成JWT Token

3. **社交登录** (`loginWithWechat`, `loginWithQQ`)
   - OpenId登录
   - 自动创建新用户（首次登录）
   - 活跃状态处理

4. **地址管理**
   - `addAddress()` - 添加地址
   - `getAddresses()` - 获取地址列表
   - `updateAddress()` - 更新地址
   - `deleteAddress()` - 删除地址
   - `setDefaultAddress()` - 设置默认地址

### 6.2 订单服务 (orderService.js)

**文件位置**: [services/orderService.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\services/orderService.js)

#### 核心功能

1. **创建订单** (`createOrder`)
   - 库存检查和扣减
   - 优惠券使用验证
   - 运费计算
   - 跨店铺订单检查

2. **订单状态管理** (`updateOrderStatus`)
   - 状态流转验证
   - 库存回滚（取消订单时）
   - 时间戳更新

### 6.3 支付服务 (paymentService.js)

**文件位置**: [services/paymentService.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\services/paymentService.js)

#### 核心功能

1. **支付创建** (`createPayment`)
   - 订单验证
   - 现有支付检查
   - 二维码生成
   - 第三方支付集成

2. **支付验证** (`verifyPayment`)
   - 交易状态查询
   - 订单状态更新
   - 交易记录创建

3. **退款处理** (`createRefund`, `partialRefund`)
   - 全额退款
   - 部分退款
   - 第三方退款接口调用

4. **回调处理** (`handleWechatCallback`, `handleAlipayCallback`)
   - 微信支付回调
   - 支付宝回调
   - 退款回调

5. **定时清理** (`cleanupExpiredPayments`)
   - 自动清理过期支付记录
   - 可配置清理间隔

### 6.4 热度评分服务 (hotScoreService.js)

**文件位置**: [services/hotScoreService.js](file:///c:\Users\kalun\Desktop\项目程序\交易demo\services/hotScoreService.js)

#### 热度计算公式

```
hotScore = (viewCount * 1) + (favoriteCount * 5) + (orderCount * 10) - (offlineDays * 2)
```

#### 核心功能

- 记录商品浏览
- 记录商品收藏
- 记录订单成交
- 计算综合热度
- 定时更新商品热度
- 定时下架低活跃商品

---

## 🛣️ 七、路由层详解

### 7.1 路由总览

| 路由前缀 | 文件 | 功能说明 |
|---------|------|---------|
| `/api/auth` | auth.js | 认证相关 |
| `/api/users` | users.js | 用户管理 |
| `/api/products` | products.js | 商品管理 |
| `/api/orders` | orders.js | 订单管理 |
| `/api/payment` | payment.js | 支付管理 |
| `/api/payment-accounts` | paymentAccounts.js | 支付账户 |
| `/api/payment-stats` | paymentStats.js | 支付统计 |
| `/api/reviews` | reviews.js | 评价管理 |
| `/api/after-sales` | afterSales.js | 售后服务 |
| `/api/admin` | admin.js | 管理员功能 |
| `/api/admin-permissions` | adminPermissions.js | 权限管理 |
| `/api/customer-service` | customerService.js | 客服系统 |
| `/api/complaints` | complaints.js | 投诉管理 |
| `/api/notifications` | notifications.js | 通知系统 |
| `/api/favorites` | favorites.js | 收藏功能 |
| `/api/bargains` | bargains.js | 议价功能 |
| `/api/conversations` | conversations.js | 对话系统 |
| `/api/messages` | messages.js | 消息系统 |
| `/api/comments` | comments.js | 评论系统 |
| `/api/cart` | cart.js | 购物车 |
| `/api/ads` | ads.js | 广告管理 |
| `/api/stats` | stats.js | 数据统计 |
| `/api/settlement` | settlement.js | 结算管理 |
| `/api/prohibited-words` | prohibitedWords.js | 违禁词管理 |
| `/api/social-auth` | socialAuth.js | 社交登录 |
| `/api/deepseek` | deepseek.js | AI服务 |

---

## 🔗 八、依赖关系

### 8.1 核心依赖

| 依赖包 | 版本 | 用途 |
|-------|------|------|
| express | 4.18.2 | Web框架 |
| mongoose | 8.1.1 | MongoDB ODM |
| mysql2 | 3.22.3 | MySQL驱动 |
| jsonwebtoken | 9.0.2 | JWT认证 |
| bcryptjs | 2.4.3 | 密码加密 |
| helmet | 7.1.0 | 安全头部 |
| xss-clean | 0.1.4 | XSS防护 |
| express-rate-limit | 7.1.5 | 限流 |
| express-mongo-sanitize | 2.2.0 | MongoDB注入防护 |
| hpp | 0.2.3 | 参数污染防护 |
| cors | 2.8.5 | 跨域资源共享 |
| body-parser | 1.20.2 | 请求体解析 |
| cookie-parser | 1.4.7 | Cookie解析 |
| multer | 1.4.5-lts.1 | 文件上传 |
| qrcode | 1.5.3 | 二维码生成 |
| wechatpay-node-v3 | 1.4.3 | 微信支付 |
| alipay-sdk | 3.5.1 | 支付宝SDK |
| uuid | 14.0.0 | UUID生成 |
| dotenv | 16.4.1 | 环境变量 |

### 8.2 开发依赖

| 依赖包 | 版本 | 用途 |
|-------|------|------|
| nodemon | 3.0.3 | 开发热重载 |

---

## 🚀 九、项目运行指南

### 9.1 环境要求

- Node.js >= 16.0.0
- MongoDB >= 5.0
- MySQL >= 8.0（可选）

### 9.2 安装步骤

```bash
# 1. 安装依赖
npm install

# 2. 配置环境变量
cp .env.social.example .env
# 编辑 .env 文件，配置必要的环境变量

# 3. 启动MongoDB服务
# 确保MongoDB服务正在运行

# 4. 初始化数据库（可选）
# 运行 init.sql 创建MySQL表
```

### 9.3 环境变量配置

创建 `.env` 文件，配置以下变量：

```env
# 服务器配置
PORT=3000
NODE_ENV=development

# MongoDB配置
MONGODB_URI=mongodb://localhost:27017/campus_trade

# MySQL配置（可选）
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=campus_trade

# JWT配置
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRES_IN=7d

# 微信支付配置
WECHAT_MCHID=your_mchid
WECHAT_SERIALNO=your_serialno
WECHAT_PRIVATEKEY=your_privatekey_path
WECHAT_APIV3KEY=your_apiv3key

# 支付宝配置
ALIPAY_APPID=your_appid
ALIPAY_PRIVATEKEY=your_privatekey
ALIPAY_PUBLICKEY=your_publickey

# DeepSeek AI配置
DEEPSEEK_API_KEY=your_deepseek_api_key

# 支付清理配置
PAYMENT_CLEANUP_INTERVAL=60000
PAYMENT_TIMEOUT_MINUTES=30
PAYMENT_MAX_RETRY=3
```

### 9.4 启动项目

```bash
# 开发模式（热重载）
npm run dev

# 生产模式
npm start
```

### 9.5 访问地址

- 本地访问: http://localhost:3000
- API接口: http://localhost:3000/api
- CSRF Token: http://localhost:3000/api/csrf-token

---

## 🔐 十、安全机制

### 10.1 认证授权

- JWT Token认证
- 角色权限控制
- Token过期自动处理

### 10.2 输入验证

- 请求参数验证
- 内容违禁词过滤
- XSS攻击防护
- SQL注入防护
- 参数污染防护

### 10.3 速率限制

| 接口 | 限制 |
|------|------|
| 通用API | 15分钟内100次 |
| 登录/注册 | 15分钟内5次 |
| 社交登录 | 15分钟内20次 |

### 10.4 敏感数据处理

- 密码bcrypt加密存储
- 敏感信息脱敏展示
- 安全问题答案加密

### 10.5 可疑请求检测

- User-Agent检测
- 请求头异常检测
- 自动拦截安全扫描

---

## 📝 十一、数据模型关系图

```
User (用户)
├── hasMany → Product (商品)
├── hasMany → Order (订单 - 买家)
├── hasMany → Order (订单 - 卖家)
├── hasMany → Review (评价)
├── hasMany → Address (地址)
├── hasMany → Cart (购物车)
├── hasMany → Favorite (收藏)
├── hasMany → Notification (通知)
├── hasMany → Message (消息)
├── hasMany → Coupon (优惠券)
├── hasMany → Complaint (投诉)
└── belongsTo → School (学校)

Product (商品)
├── belongsTo → User (卖家)
├── belongsTo → Category (分类)
├── belongsTo → School (学校)
├── hasMany → OrderItem (订单项)
├── hasMany → Review (评价)
├── hasMany → Favorite (收藏)
├── hasMany → CartItem (购物车项)
└── hasMany → Bargain (议价)

Order (订单)
├── belongsTo → User (买家)
├── belongsTo → User (卖家)
├── hasMany → OrderItem (订单项)
├── belongsTo → Payment (支付)
├── belongsTo → Coupon (优惠券)
└── hasOne → Review (评价)

Payment (支付)
├── belongsTo → Order (订单)
├── belongsTo → User (用户)
└── hasMany → TransactionRecord (交易记录)
```

---

## 🛠️ 十二、常见问题

### Q1: MongoDB连接失败怎么办？

检查MongoDB服务是否启动，确认`MONGODB_URI`配置正确。项目支持MongoDB可选模式，但部分功能需要数据库支持。

### Q2: 支付功能无法使用？

确认已配置微信支付或支付宝的商户号、私钥等必要信息。参考`.env.social.example`配置示例。

### Q3: 图片上传失败？

检查`uploads`目录是否存在且有写入权限。确认文件大小和格式符合要求（最大10MB，支持JPG/PNG/GIF/WebP/BMP）。

### Q4: 如何添加违禁词？

通过管理员后台的违禁词管理接口添加，或运行`scripts/seedWords.js`脚本初始化违禁词库。

### Q5: 如何重置密码？

用户可以通过安全问题验证后重置密码，或联系管理员手动重置。

---

## 📚 附录

### A. 状态码说明

| 状态码 | 说明 |
|-------|------|
| 200 | 成功 |
| 400 | 请求参数错误 |
| 401 | 未授权访问 |
| 403 | 权限不足 |
| 404 | 资源不存在 |
| 500 | 服务器内部错误 |

### B. 响应格式

```json
{
  "success": true,
  "message": "操作成功",
  "data": { }
}
```

### C. 分页格式

```json
{
  "success": true,
  "data": {
    "list": [],
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "total": 100,
      "pages": 5
    }
  }
}
```

---

**文档版本**: 1.0.0  
**最后更新**: 2026-05-12  
**维护者**: 校园交易平台开发团队
