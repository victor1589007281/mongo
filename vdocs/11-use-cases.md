# MongoDB 使用场景与案例

## 1. 概述

MongoDB 的灵活文档模型、高可扩展性和丰富的功能使其适用于多种应用场景。本文档介绍常见使用场景和最佳实践。

## 2. 使用场景概览

```mermaid
graph TB
    subgraph "**MongoDB 典型应用场景**"
        direction TB
        
        subgraph "**Web/移动应用**"
            CMS["**内容管理**"]
            User["**用户档案**"]
            Session["**会话管理**"]
        end
        
        subgraph "**实时分析**"
            Log["**日志分析**"]
            Metric["**指标监控**"]
            BI["**商业智能**"]
        end
        
        subgraph "**物联网**"
            Sensor["**传感器数据**"]
            Device["**设备管理**"]
            TS["**时序数据**"]
        end
        
        subgraph "**电商/游戏**"
            Catalog["**商品目录**"]
            Cart["**购物车**"]
            Game["**游戏状态**"]
        end
    end
    
    style CMS fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style User fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Session fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Log fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Metric fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style BI fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Sensor fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Device fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style TS fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Catalog fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Cart fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Game fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

## 3. 内容管理系统（CMS）

### 3.1 场景特点

| 特点 | 说明 |
|------|------|
| **灵活的内容结构** | 不同类型内容有不同字段 |
| **嵌套内容** | 评论、标签、元数据 |
| **快速迭代** | 内容模型频繁变化 |

### 3.2 数据模型

```javascript
// 文章文档
{
  _id: ObjectId("..."),
  title: "MongoDB 入门指南",
  slug: "mongodb-getting-started",
  author: {
    _id: ObjectId("..."),
    name: "张三",
    avatar: "/avatars/zhangsan.jpg"
  },
  content: "<p>MongoDB 是一个文档数据库...</p>",
  summary: "本文介绍 MongoDB 的基础知识",
  category: "数据库",
  tags: ["MongoDB", "NoSQL", "数据库"],
  status: "published",
  featured_image: "/images/mongodb.png",
  meta: {
    description: "MongoDB 入门教程",
    keywords: ["MongoDB", "教程"]
  },
  comments: [
    {
      _id: ObjectId("..."),
      user: "李四",
      content: "很好的文章！",
      created_at: ISODate("2024-01-15")
    }
  ],
  view_count: 1234,
  created_at: ISODate("2024-01-01"),
  updated_at: ISODate("2024-01-10"),
  published_at: ISODate("2024-01-02")
}
```

### 3.3 索引策略

```javascript
// 常用索引
db.articles.createIndex({ slug: 1 }, { unique: true })
db.articles.createIndex({ status: 1, published_at: -1 })
db.articles.createIndex({ category: 1, published_at: -1 })
db.articles.createIndex({ tags: 1 })
db.articles.createIndex({ "$**": "text" })  // 全文搜索
```

## 4. 用户档案系统

### 4.1 数据模型

```mermaid
graph TB
    subgraph "**用户档案模型**"
        direction TB
        
        User["**User**<br/>基本信息"]
        Profile["**Profile**<br/>详细档案"]
        Prefs["**Preferences**<br/>偏好设置"]
        Activity["**Activity**<br/>活动记录"]
    end
    
    User --> Profile
    User --> Prefs
    User --> Activity
    
    style User fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Profile fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Prefs fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Activity fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

### 4.2 文档结构

```javascript
// 用户文档
{
  _id: ObjectId("..."),
  username: "zhangsan",
  email: "zhangsan@example.com",
  password_hash: "$2b$10$...",
  
  profile: {
    first_name: "三",
    last_name: "张",
    display_name: "张三",
    avatar: "/avatars/zhangsan.jpg",
    bio: "全栈开发者",
    location: {
      city: "北京",
      country: "中国"
    },
    social: {
      github: "zhangsan",
      twitter: "@zhangsan"
    }
  },
  
  preferences: {
    language: "zh-CN",
    timezone: "Asia/Shanghai",
    notifications: {
      email: true,
      push: false
    },
    theme: "dark"
  },
  
  subscription: {
    plan: "premium",
    expires_at: ISODate("2025-01-01"),
    features: ["advanced_analytics", "api_access"]
  },
  
  stats: {
    posts_count: 42,
    followers_count: 128,
    following_count: 56
  },
  
  created_at: ISODate("2023-06-15"),
  last_login: ISODate("2024-01-20")
}
```

## 5. 电商商品目录

### 5.1 场景特点

```mermaid
graph TB
    subgraph "**电商数据挑战**"
        direction TB
        
        Variety["**商品多样性**<br/>不同品类不同属性"]
        Nested["**嵌套结构**<br/>SKU、变体"]
        Search["**复杂搜索**<br/>多维筛选"]
        Scale["**海量数据**<br/>百万级商品"]
    end
    
    style Variety fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Nested fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Search fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Scale fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

### 5.2 商品文档模型

```javascript
// 商品文档
{
  _id: ObjectId("..."),
  sku: "PHONE-IP15-256-BLK",
  name: "iPhone 15 Pro Max 256GB 黑色",
  brand: "Apple",
  category: ["电子产品", "手机", "智能手机"],
  
  description: {
    short: "Apple 最新旗舰手机",
    full: "<p>iPhone 15 Pro Max 配备...</p>"
  },
  
  pricing: {
    list_price: 9999,
    sale_price: 9499,
    currency: "CNY"
  },
  
  // 商品特有属性
  attributes: {
    storage: "256GB",
    color: "黑色",
    screen_size: "6.7英寸",
    processor: "A17 Pro",
    camera: "48MP"
  },
  
  // 变体/SKU
  variants: [
    {
      sku: "PHONE-IP15-128-BLK",
      attributes: { storage: "128GB", color: "黑色" },
      price: 8999,
      inventory: 50
    },
    {
      sku: "PHONE-IP15-256-WHT",
      attributes: { storage: "256GB", color: "白色" },
      price: 9499,
      inventory: 30
    }
  ],
  
  images: [
    { url: "/images/iphone15-1.jpg", alt: "正面", primary: true },
    { url: "/images/iphone15-2.jpg", alt: "背面" }
  ],
  
  inventory: {
    quantity: 100,
    warehouse: "BJ-01",
    status: "in_stock"
  },
  
  ratings: {
    average: 4.8,
    count: 256
  },
  
  seo: {
    title: "iPhone 15 Pro Max - 购买",
    description: "购买全新 iPhone 15 Pro Max"
  },
  
  status: "active",
  created_at: ISODate("2024-01-01"),
  updated_at: ISODate("2024-01-15")
}
```

### 5.3 索引与查询

```javascript
// 索引
db.products.createIndex({ sku: 1 }, { unique: true })
db.products.createIndex({ category: 1, status: 1 })
db.products.createIndex({ "pricing.sale_price": 1 })
db.products.createIndex({ "attributes.brand": 1 })
db.products.createIndex({ name: "text", description: "text" })

// 复合筛选查询
db.products.find({
  category: "智能手机",
  "attributes.storage": { $in: ["128GB", "256GB"] },
  "pricing.sale_price": { $lte: 10000 },
  status: "active"
}).sort({ "ratings.average": -1 })
```

## 6. 实时日志分析

### 6.1 日志数据模型

```javascript
// 应用日志文档
{
  _id: ObjectId("..."),
  timestamp: ISODate("2024-01-20T10:30:15.123Z"),
  level: "ERROR",
  service: "api-gateway",
  host: "server-01",
  
  message: "Connection timeout",
  
  context: {
    request_id: "req-abc123",
    user_id: "user-456",
    endpoint: "/api/v1/users",
    method: "GET",
    duration_ms: 5000
  },
  
  error: {
    type: "TimeoutError",
    message: "Connection to database timed out",
    stack: "TimeoutError: Connection...\n    at ..."
  },
  
  metadata: {
    version: "2.1.0",
    environment: "production"
  }
}
```

### 6.2 时序集合配置

```javascript
// 创建时序集合（MongoDB 5.0+）
db.createCollection("logs", {
  timeseries: {
    timeField: "timestamp",
    metaField: "metadata",
    granularity: "seconds"
  },
  expireAfterSeconds: 604800  // 7天自动过期
})

// 或使用 TTL 索引
db.logs.createIndex(
  { timestamp: 1 },
  { expireAfterSeconds: 604800 }
)
```

### 6.3 聚合分析

```javascript
// 按小时统计错误数量
db.logs.aggregate([
  {
    $match: {
      level: "ERROR",
      timestamp: {
        $gte: ISODate("2024-01-20T00:00:00Z"),
        $lt: ISODate("2024-01-21T00:00:00Z")
      }
    }
  },
  {
    $group: {
      _id: {
        hour: { $hour: "$timestamp" },
        service: "$service"
      },
      count: { $sum: 1 }
    }
  },
  { $sort: { "_id.hour": 1 } }
])
```

## 7. 物联网数据

### 7.1 架构设计

```mermaid
graph TB
    subgraph "**IoT 数据架构**"
        direction TB
        
        subgraph "**设备层**"
            D1["**传感器 1**"]
            D2["**传感器 2**"]
            D3["**传感器 N**"]
        end
        
        subgraph "**采集层**"
            Gateway["**网关**"]
            Queue["**消息队列**"]
        end
        
        subgraph "**存储层**"
            Hot["**热数据**<br/>时序集合"]
            Warm["**温数据**<br/>聚合数据"]
            Cold["**冷数据**<br/>归档"]
        end
        
        subgraph "**应用层**"
            Dashboard["**实时仪表盘**"]
            Alert["**告警系统**"]
            Analytics["**分析平台**"]
        end
    end
    
    D1 --> Gateway
    D2 --> Gateway
    D3 --> Gateway
    Gateway --> Queue --> Hot
    Hot --> Warm --> Cold
    Hot --> Dashboard
    Hot --> Alert
    Warm --> Analytics
    
    style D1 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style D2 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style D3 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Gateway fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Queue fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Hot fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Warm fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Cold fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Dashboard fill:#E0F7FA,stroke:#00838F,stroke-width:2px
    style Alert fill:#E0F7FA,stroke:#00838F,stroke-width:2px
    style Analytics fill:#E0F7FA,stroke:#00838F,stroke-width:2px
```

### 7.2 传感器数据模型

```javascript
// 时序数据文档
{
  _id: ObjectId("..."),
  timestamp: ISODate("2024-01-20T10:30:00Z"),
  
  device: {
    id: "sensor-001",
    type: "temperature",
    location: {
      building: "A栋",
      floor: 3,
      room: "301"
    }
  },
  
  readings: {
    temperature: 25.5,
    humidity: 60,
    pressure: 1013.25
  },
  
  status: "normal",
  battery: 85
}

// 分桶模式（减少文档数量）
{
  _id: ObjectId("..."),
  device_id: "sensor-001",
  date: ISODate("2024-01-20"),
  hour: 10,
  
  readings: [
    { minute: 0, temp: 25.5, humidity: 60 },
    { minute: 1, temp: 25.6, humidity: 59 },
    // ... 每分钟一条
  ],
  
  summary: {
    temp_min: 25.2,
    temp_max: 26.1,
    temp_avg: 25.6,
    count: 60
  }
}
```

## 8. 游戏状态管理

### 8.1 玩家数据模型

```javascript
// 玩家存档
{
  _id: ObjectId("..."),
  player_id: "player-12345",
  username: "DragonSlayer",
  
  character: {
    name: "Arthur",
    class: "Warrior",
    level: 45,
    experience: 125000,
    
    stats: {
      health: 1200,
      mana: 300,
      strength: 85,
      defense: 72,
      agility: 45
    },
    
    position: {
      map: "dragon_valley",
      x: 1234.5,
      y: 567.8,
      z: 0
    }
  },
  
  inventory: {
    gold: 15000,
    items: [
      { item_id: "sword_legendary", quantity: 1, equipped: true },
      { item_id: "health_potion", quantity: 50 },
      { item_id: "mana_potion", quantity: 30 }
    ],
    capacity: 100
  },
  
  achievements: [
    { id: "first_blood", unlocked_at: ISODate("2024-01-01") },
    { id: "dragon_slayer", unlocked_at: ISODate("2024-01-15") }
  ],
  
  quests: {
    active: ["quest_dragon_hunt", "quest_gather_herbs"],
    completed: ["quest_tutorial", "quest_first_dungeon"]
  },
  
  social: {
    guild_id: "guild-789",
    friends: ["player-111", "player-222"],
    blocked: []
  },
  
  settings: {
    graphics: "high",
    sound: 80,
    music: 50
  },
  
  last_save: ISODate("2024-01-20T15:30:00Z"),
  total_playtime: 36000  // 秒
}
```

### 8.2 排行榜实现

```javascript
// 排行榜集合
db.leaderboards.createIndex({ score: -1 })
db.leaderboards.createIndex({ player_id: 1 }, { unique: true })

// 更新分数
db.leaderboards.updateOne(
  { player_id: "player-12345" },
  {
    $set: { score: 125000, updated_at: new Date() },
    $setOnInsert: { created_at: new Date() }
  },
  { upsert: true }
)

// 获取排名
db.leaderboards.aggregate([
  { $sort: { score: -1 } },
  { $limit: 100 },
  {
    $setWindowFields: {
      sortBy: { score: -1 },
      output: { rank: { $rank: {} } }
    }
  }
])
```

## 9. 会话管理

### 9.1 会话数据模型

```javascript
// 会话文档
{
  _id: "sess:abc123xyz",
  user_id: ObjectId("..."),
  
  data: {
    username: "zhangsan",
    role: "admin",
    permissions: ["read", "write", "delete"],
    preferences: {
      language: "zh-CN"
    }
  },
  
  device: {
    ip: "192.168.1.100",
    user_agent: "Mozilla/5.0...",
    device_type: "desktop"
  },
  
  created_at: ISODate("2024-01-20T10:00:00Z"),
  expires_at: ISODate("2024-01-20T12:00:00Z"),
  last_access: ISODate("2024-01-20T10:30:00Z")
}

// TTL 索引自动清理过期会话
db.sessions.createIndex(
  { expires_at: 1 },
  { expireAfterSeconds: 0 }
)
```

## 10. 聚合管道常用模式

### 10.1 常用聚合操作

```mermaid
graph TB
    subgraph "**聚合管道阶段**"
        direction TB
        
        Match["**$match**<br/>筛选文档"]
        Project["**$project**<br/>投影字段"]
        Group["**$group**<br/>分组聚合"]
        Sort["**$sort**<br/>排序"]
        Lookup["**$lookup**<br/>关联查询"]
        Unwind["**$unwind**<br/>展开数组"]
        Facet["**$facet**<br/>多维聚合"]
    end
    
    Match --> Project --> Group --> Sort
    Match --> Lookup --> Unwind
    Match --> Facet
    
    style Match fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Project fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Group fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Sort fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Lookup fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Unwind fill:#E0F7FA,stroke:#00838F,stroke-width:2px
    style Facet fill:#ECEFF1,stroke:#546E7A,stroke-width:2px
```

### 10.2 销售报表示例

```javascript
// 月度销售报表
db.orders.aggregate([
  // 筛选时间范围
  {
    $match: {
      order_date: {
        $gte: ISODate("2024-01-01"),
        $lt: ISODate("2024-02-01")
      },
      status: "completed"
    }
  },
  
  // 展开订单项
  { $unwind: "$items" },
  
  // 关联商品信息
  {
    $lookup: {
      from: "products",
      localField: "items.product_id",
      foreignField: "_id",
      as: "product"
    }
  },
  { $unwind: "$product" },
  
  // 按类别分组统计
  {
    $group: {
      _id: "$product.category",
      total_revenue: { $sum: { $multiply: ["$items.price", "$items.quantity"] } },
      total_quantity: { $sum: "$items.quantity" },
      order_count: { $sum: 1 }
    }
  },
  
  // 排序
  { $sort: { total_revenue: -1 } },
  
  // 格式化输出
  {
    $project: {
      category: "$_id",
      total_revenue: { $round: ["$total_revenue", 2] },
      total_quantity: 1,
      order_count: 1,
      avg_order_value: { $round: [{ $divide: ["$total_revenue", "$order_count"] }, 2] }
    }
  }
])
```

## 11. 地理空间应用

### 11.1 位置服务数据模型

```javascript
// 店铺位置
{
  _id: ObjectId("..."),
  name: "星巴克咖啡",
  type: "cafe",
  
  location: {
    type: "Point",
    coordinates: [116.4074, 39.9042]  // [经度, 纬度]
  },
  
  address: {
    city: "北京",
    district: "朝阳区",
    street: "三里屯路19号"
  },
  
  hours: {
    monday: { open: "08:00", close: "22:00" },
    // ...
  },
  
  rating: 4.5
}

// 创建地理空间索引
db.stores.createIndex({ location: "2dsphere" })

// 查询附近店铺
db.stores.find({
  location: {
    $near: {
      $geometry: {
        type: "Point",
        coordinates: [116.4074, 39.9042]
      },
      $maxDistance: 1000  // 1公里内
    }
  }
})
```

## 12. 性能优化最佳实践

### 12.1 索引优化

| 策略 | 说明 |
|------|------|
| **ESR 规则** | Equality, Sort, Range 顺序 |
| **覆盖查询** | 索引包含所有需要字段 |
| **复合索引** | 合并多个单字段索引 |
| **避免回表** | 减少 FETCH 操作 |

### 12.2 查询优化

```javascript
// 使用 explain 分析
db.products.find({ category: "手机" }).explain("executionStats")

// 优化前（全表扫描）
db.products.find({ name: /iPhone/i })

// 优化后（使用索引）
db.products.find({ 
  $text: { $search: "iPhone" } 
}).project({ score: { $meta: "textScore" } })
```

## 13. 相关文档

- [架构总览](./01-architecture-overview.md)
- [模块详解](./02-modules.md)
- [存储引擎](./03-storage-engine.md)
- [事务系统](./07-transaction-system.md)
- [高可用方案](./09-high-availability.md)


