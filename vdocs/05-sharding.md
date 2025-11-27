# MongoDB 分片系统详解

## 1. 概述

分片（Sharding）是 MongoDB 实现水平扩展的核心机制。通过将数据分布在多个服务器（分片）上，MongoDB 可以支持超大数据集和高吞吐量操作。

## 2. 分片集群架构

```mermaid
graph TB
    subgraph "**分片集群架构**"
        direction TB
        
        subgraph "**客户端**"
            App1["**应用 1**"]
            App2["**应用 2**"]
        end
        
        subgraph "**路由层 mongos**"
            Mongos1["**mongos 1**"]
            Mongos2["**mongos 2**"]
        end
        
        subgraph "**配置服务器 Config Servers**"
            CS1["**Config RS**<br/>Primary"]
            CS2["**Config RS**<br/>Secondary"]
            CS3["**Config RS**<br/>Secondary"]
        end
        
        subgraph "**数据分片**"
            subgraph "**Shard 1 (RS)**"
                S1P["**Primary**"]
                S1S1["**Secondary**"]
                S1S2["**Secondary**"]
            end
            
            subgraph "**Shard 2 (RS)**"
                S2P["**Primary**"]
                S2S1["**Secondary**"]
                S2S2["**Secondary**"]
            end
            
            subgraph "**Shard 3 (RS)**"
                S3P["**Primary**"]
                S3S1["**Secondary**"]
                S3S2["**Secondary**"]
            end
        end
    end
    
    App1 --> Mongos1
    App2 --> Mongos2
    App1 --> Mongos2
    
    Mongos1 --> CS1
    Mongos2 --> CS1
    
    Mongos1 --> S1P
    Mongos1 --> S2P
    Mongos1 --> S3P
    Mongos2 --> S1P
    Mongos2 --> S2P
    Mongos2 --> S3P
    
    CS1 --- CS2
    CS1 --- CS3
    
    S1P --- S1S1
    S1P --- S1S2
    S2P --- S2S1
    S2P --- S2S2
    S3P --- S3S1
    S3P --- S3S2
    
    style App1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style App2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Mongos1 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Mongos2 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style CS1 fill:#FFF8E1,stroke:#F57C00,stroke-width:2px
    style CS2 fill:#FFF8E1,stroke:#F57C00,stroke-width:2px
    style CS3 fill:#FFF8E1,stroke:#F57C00,stroke-width:2px
    style S1P fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style S2P fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style S3P fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

## 3. 核心组件

### 3.1 组件职责

| 组件 | 职责 |
|------|------|
| **mongos** | 查询路由器，将请求路由到相应分片 |
| **Config Servers** | 存储集群元数据和配置信息 |
| **Shard** | 存储实际数据的副本集 |

### 3.2 组件交互

```mermaid
sequenceDiagram
    participant C as **Client**
    participant M as **mongos**
    participant CS as **Config Server**
    participant S1 as **Shard 1**
    participant S2 as **Shard 2**
    
    rect rgb(232, 245, 233)
        Note over C,S2: 查询路由
        C->>M: find({shardKey: value})
        M->>CS: 获取路由信息
        CS-->>M: chunk 分布
        M->>S1: 目标查询
        S1-->>M: 结果
        M-->>C: 返回结果
    end
    
    rect rgb(227, 242, 253)
        Note over C,S2: 散射聚集查询
        C->>M: find({nonShardKey: value})
        M->>CS: 获取路由信息
        M->>S1: 查询
        M->>S2: 查询
        S1-->>M: 部分结果
        S2-->>M: 部分结果
        M->>M: 合并结果
        M-->>C: 返回结果
    end
```

## 4. 分片键（Shard Key）

### 4.1 分片键特性

```mermaid
graph TB
    subgraph "**分片键选择考虑因素**"
        direction TB
        
        subgraph "**好的分片键**"
            High["**高基数**<br/>值分布广泛"]
            Low["**低频率**<br/>写入分散"]
            NonMono["**非单调**<br/>避免热点"]
        end
        
        subgraph "**避免的分片键**"
            LowCard["**低基数**<br/>值太少"]
            HighFreq["**高频率**<br/>热点问题"]
            Mono["**单调递增**<br/>写入集中"]
        end
    end
    
    style High fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Low fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style NonMono fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style LowCard fill:#FFCDD2,stroke:#C62828,stroke-width:2px
    style HighFreq fill:#FFCDD2,stroke:#C62828,stroke-width:2px
    style Mono fill:#FFCDD2,stroke:#C62828,stroke-width:2px
```

### 4.2 分片策略

| 策略 | 描述 | 适用场景 |
|------|------|----------|
| **范围分片** | 按键值范围分布 | 范围查询频繁 |
| **哈希分片** | 按键值哈希分布 | 写入均匀分布 |
| **区域分片** | 按地理或逻辑区域 | 数据本地化需求 |

### 4.3 分片策略对比

```mermaid
graph TB
    subgraph "**范围分片 vs 哈希分片**"
        direction TB
        
        subgraph "**范围分片**"
            R1["**Chunk 1**<br/>A-M"]
            R2["**Chunk 2**<br/>N-Z"]
            RQ["**范围查询高效**"]
            RH["**可能有热点**"]
        end
        
        subgraph "**哈希分片**"
            H1["**Chunk 1**<br/>hash 0-50%"]
            H2["**Chunk 2**<br/>hash 50-100%"]
            HQ["**范围查询需散射**"]
            HH["**写入均匀**"]
        end
    end
    
    style R1 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style R2 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style RQ fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style RH fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style H1 fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style H2 fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style HQ fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style HH fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
```

## 5. Chunk 管理

### 5.1 Chunk 概念

Chunk 是分片数据的基本单位，每个 chunk 包含一定范围的分片键值。

```mermaid
graph TB
    subgraph "**Chunk 分布示例**"
        direction TB
        
        Collection["**分片集合**<br/>users"]
        
        subgraph "**Shard A**"
            CA1["**Chunk 1**<br/>_id: MinKey → 1000"]
            CA2["**Chunk 2**<br/>_id: 1000 → 2000"]
        end
        
        subgraph "**Shard B**"
            CB1["**Chunk 3**<br/>_id: 2000 → 3000"]
            CB2["**Chunk 4**<br/>_id: 3000 → MaxKey"]
        end
    end
    
    Collection --> CA1
    Collection --> CA2
    Collection --> CB1
    Collection --> CB2
    
    style Collection fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style CA1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style CA2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style CB1 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style CB2 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

### 5.2 Chunk 操作

| 操作 | 描述 |
|------|------|
| **Split** | 将大 chunk 分裂为多个小 chunk |
| **Migrate** | 将 chunk 从一个分片迁移到另一个 |
| **Merge** | 合并相邻的小 chunk |

### 5.3 Chunk 迁移流程

```mermaid
sequenceDiagram
    participant B as **Balancer**
    participant CS as **Config Server**
    participant S1 as **Source Shard**
    participant S2 as **Dest Shard**
    
    rect rgb(232, 245, 233)
        Note over B,S2: 1. 准备阶段
        B->>CS: 检查不平衡
        CS-->>B: chunk 分布
        B->>B: 选择迁移 chunk
    end
    
    rect rgb(227, 242, 253)
        Note over B,S2: 2. 克隆阶段
        B->>S1: moveChunk
        S1->>S2: 复制 chunk 数据
        S2->>S2: 接收数据
    end
    
    rect rgb(255, 243, 224)
        Note over B,S2: 3. 追赶阶段
        S1->>S2: 增量同步
        S2->>S2: 应用增量
    end
    
    rect rgb(252, 228, 236)
        Note over B,S2: 4. 提交阶段
        S1->>S2: 最后同步
        S1->>CS: 更新元数据
        CS->>CS: 记录新位置
        S1->>S1: 删除本地数据
    end
```

## 6. 均衡器（Balancer）

### 6.1 均衡器职责

```mermaid
graph TB
    subgraph "**均衡器功能**"
        direction TB
        
        Monitor["**监控**<br/>检查 chunk 分布"]
        Decide["**决策**<br/>选择迁移 chunk"]
        Execute["**执行**<br/>触发迁移"]
        Verify["**验证**<br/>确认迁移完成"]
    end
    
    Monitor --> Decide --> Execute --> Verify
    Verify --> Monitor
    
    style Monitor fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Decide fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Execute fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Verify fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

### 6.2 均衡触发条件

| 条件 | 描述 |
|------|------|
| **chunk 数量差异** | 分片间 chunk 数量差超过阈值 |
| **数据大小差异** | 分片间数据量差异过大 |
| **区域约束** | chunk 不在指定区域 |

## 7. mongos 路由

### 7.1 路由逻辑

```mermaid
graph TB
    subgraph "**mongos 路由决策**"
        direction TB
        
        Query["**接收查询**"]
        
        Check["**检查分片键**"]
        
        subgraph "**路由类型**"
            Targeted["**目标查询**<br/>发送到特定分片"]
            Scatter["**散射聚集**<br/>发送到所有分片"]
        end
        
        Merge["**合并结果**"]
        Return["**返回客户端**"]
    end
    
    Query --> Check
    Check -->|"包含分片键"| Targeted
    Check -->|"不包含分片键"| Scatter
    Targeted --> Merge
    Scatter --> Merge
    Merge --> Return
    
    style Query fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Check fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Targeted fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Scatter fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Merge fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Return fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

### 7.2 路由缓存

mongos 缓存路由信息以提高性能：

```mermaid
graph TB
    subgraph "**路由缓存机制**"
        direction TB
        
        Cache["**CatalogCache**<br/>路由缓存"]
        
        subgraph "**缓存内容**"
            Routing["**路由表**<br/>chunk → shard"]
            Version["**版本号**<br/>检测变更"]
        end
        
        Refresh["**刷新机制**<br/>版本不匹配时更新"]
    end
    
    Cache --> Routing
    Cache --> Version
    Version --> Refresh
    Refresh --> Cache
    
    style Cache fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Routing fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Version fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Refresh fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

## 8. 配置服务器

### 8.1 存储的元数据

| 集合 | 内容 |
|------|------|
| `config.shards` | 分片信息 |
| `config.databases` | 数据库信息 |
| `config.collections` | 分片集合信息 |
| `config.chunks` | chunk 分布信息 |
| `config.tags` | 区域标签 |
| `config.settings` | 集群设置 |

### 8.2 元数据示例

```javascript
// config.chunks 示例
{
  "_id": "test.users-_id_MinKey",
  "uuid": UUID("..."),
  "ns": "test.users",
  "min": { "_id": MinKey },
  "max": { "_id": 1000 },
  "shard": "shard0000",
  "lastmod": Timestamp(1, 0),
  "history": [...]
}
```

## 9. 跨分片事务

### 9.1 两阶段提交

```mermaid
sequenceDiagram
    participant C as **Client**
    participant M as **mongos**
    participant TC as **协调者**
    participant S1 as **Shard 1**
    participant S2 as **Shard 2**
    
    rect rgb(232, 245, 233)
        Note over C,S2: 事务执行
        C->>M: startTransaction
        M->>S1: 执行操作
        M->>S2: 执行操作
    end
    
    rect rgb(227, 242, 253)
        Note over C,S2: Prepare 阶段
        C->>M: commitTransaction
        M->>TC: 协调提交
        TC->>S1: prepareTransaction
        TC->>S2: prepareTransaction
        S1-->>TC: prepared
        S2-->>TC: prepared
    end
    
    rect rgb(255, 243, 224)
        Note over C,S2: Commit 阶段
        TC->>S1: commitTransaction
        TC->>S2: commitTransaction
        S1-->>TC: committed
        S2-->>TC: committed
        TC-->>M: success
        M-->>C: success
    end
```

### 9.2 事务协调器

```mermaid
graph TB
    subgraph "**TransactionCoordinator**"
        direction TB
        
        TC["**TransactionCoordinator**<br/>事务协调器"]
        
        subgraph "**状态机**"
            Init["**init**<br/>初始化"]
            Writing["**writingParticipantList**<br/>写入参与者列表"]
            Preparing["**waitingForVotes**<br/>等待 prepare"]
            Committing["**writingDecision**<br/>写入决定"]
            Done["**done**<br/>完成"]
        end
    end
    
    TC --> Init
    Init --> Writing
    Writing --> Preparing
    Preparing --> Committing
    Committing --> Done
    
    style TC fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Init fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Writing fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Preparing fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Committing fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Done fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

## 10. 区域分片（Zone Sharding）

### 10.1 区域概念

区域分片允许将数据按照标签（tag）规则分布到指定分片。

```mermaid
graph TB
    subgraph "**区域分片示例**"
        direction TB
        
        Collection["**分片集合**<br/>users"]
        
        subgraph "**Zone: US**"
            US1["**Shard US-1**"]
            US2["**Shard US-2**"]
        end
        
        subgraph "**Zone: EU**"
            EU1["**Shard EU-1**"]
            EU2["**Shard EU-2**"]
        end
    end
    
    Collection -->|"region: US"| US1
    Collection -->|"region: US"| US2
    Collection -->|"region: EU"| EU1
    Collection -->|"region: EU"| EU2
    
    style Collection fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style US1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style US2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style EU1 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style EU2 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

### 10.2 区域配置

```javascript
// 添加分片到区域
sh.addShardTag("shard0000", "US")
sh.addShardTag("shard0001", "EU")

// 定义区域范围
sh.updateZoneKeyRange(
  "test.users",
  { region: "US" },
  { region: "US" },
  "US"
)
```

## 11. Resharding（重新分片）

### 11.1 重新分片流程

```mermaid
sequenceDiagram
    participant U as **用户**
    participant CS as **Config Server**
    participant Donor as **Donor Shard**
    participant Recip as **Recipient Shard**
    
    rect rgb(232, 245, 233)
        Note over U,Recip: 1. 初始化
        U->>CS: reshardCollection
        CS->>CS: 创建临时集合
    end
    
    rect rgb(227, 242, 253)
        Note over U,Recip: 2. 克隆数据
        Donor->>Recip: 复制现有数据
        Recip->>Recip: 按新分片键组织
    end
    
    rect rgb(255, 243, 224)
        Note over U,Recip: 3. 追赶变更
        Donor->>Recip: 同步增量变更
    end
    
    rect rgb(252, 228, 236)
        Note over U,Recip: 4. 切换
        CS->>CS: 更新元数据
        CS->>CS: 切换到新分片键
    end
```

## 12. 源码位置

| 模块 | 路径 |
|------|------|
| mongos 主程序 | `src/mongo/s/mongos_main.cpp` |
| 路由逻辑 | `src/mongo/s/query/` |
| 分片命令 | `src/mongo/s/commands/` |
| 均衡器 | `src/mongo/db/s/balancer/` |
| 迁移 | `src/mongo/db/s/migration*` |
| 事务协调 | `src/mongo/db/s/transaction_coordinator*` |

## 13. 相关文档

- [架构总览](./01-architecture-overview.md)
- [复制系统](./04-replication.md)
- [事务系统](./07-transaction-system.md)
- [高可用方案](./09-high-availability.md)


