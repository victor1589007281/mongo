# MongoDB 高可用方案详解

## 1. 概述

MongoDB 通过**副本集（Replica Set）**和**分片集群（Sharded Cluster）**提供高可用性。这些机制确保数据冗余、自动故障转移和读写分离。

## 2. 高可用架构

```mermaid
graph TB
    subgraph "**MongoDB 高可用架构**"
        direction TB
        
        subgraph "**副本集高可用**"
            RS_P["**Primary**<br/>处理写入"]
            RS_S1["**Secondary 1**<br/>数据冗余"]
            RS_S2["**Secondary 2**<br/>数据冗余"]
            RS_A["**Arbiter**<br/>投票节点"]
        end
        
        subgraph "**分片集群高可用**"
            Mongos1["**mongos 1**"]
            Mongos2["**mongos 2**"]
            Config["**Config RS**<br/>3节点副本集"]
            Shard1["**Shard 1 RS**<br/>3节点副本集"]
            Shard2["**Shard 2 RS**<br/>3节点副本集"]
        end
    end
    
    RS_P <--> RS_S1
    RS_P <--> RS_S2
    RS_P <--> RS_A
    
    Mongos1 --> Config
    Mongos2 --> Config
    Mongos1 --> Shard1
    Mongos1 --> Shard2
    Mongos2 --> Shard1
    Mongos2 --> Shard2
    
    style RS_P fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style RS_S1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style RS_S2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style RS_A fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Mongos1 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Mongos2 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Config fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Shard1 fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Shard2 fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

## 3. 副本集高可用

### 3.1 故障转移流程

```mermaid
sequenceDiagram
    participant P as **Primary**
    participant S1 as **Secondary 1**
    participant S2 as **Secondary 2**
    participant C as **Client**
    
    rect rgb(232, 245, 233)
        Note over P,C: 正常运行
        C->>P: 写操作
        P->>S1: 复制
        P->>S2: 复制
    end
    
    rect rgb(255, 200, 200)
        Note over P,C: Primary 故障
        P-xP: 崩溃
        S1->>S1: 检测心跳超时
        S2->>S2: 检测心跳超时
    end
    
    rect rgb(227, 242, 253)
        Note over P,C: 选举新 Primary
        S1->>S2: requestVotes
        S2-->>S1: vote
        S1->>S1: 成为 Primary
    end
    
    rect rgb(255, 243, 224)
        Note over P,C: 恢复服务
        C->>S1: 新的写操作
    end
```

### 3.2 选举触发条件

| 条件 | 描述 |
|------|------|
| **心跳超时** | Primary 无响应超过 electionTimeout |
| **手动触发** | rs.stepDown() 命令 |
| **优先级接管** | 更高优先级节点就绪 |
| **配置变更** | 移除当前 Primary |

### 3.3 选举超时配置

```mermaid
graph TB
    subgraph "**选举相关超时**"
        direction TB
        
        HB["**heartbeatIntervalMillis**<br/>默认 2000ms<br/>心跳间隔"]
        ET["**electionTimeoutMillis**<br/>默认 10000ms<br/>选举超时"]
        CT["**catchUpTimeoutMillis**<br/>默认 -1 (无限)<br/>追赶超时"]
    end
    
    style HB fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style ET fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style CT fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

## 4. 读写分离

### 4.1 Read Preference

```mermaid
graph TB
    subgraph "**Read Preference 模式**"
        direction TB
        
        Primary["**primary**<br/>仅主节点读"]
        PrimaryP["**primaryPreferred**<br/>优先主节点"]
        Secondary["**secondary**<br/>仅从节点读"]
        SecondaryP["**secondaryPreferred**<br/>优先从节点"]
        Nearest["**nearest**<br/>最近节点"]
    end
    
    style Primary fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style PrimaryP fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Secondary fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style SecondaryP fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Nearest fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

### 4.2 Read Preference 使用场景

| 模式 | 适用场景 |
|------|----------|
| `primary` | 强一致性需求 |
| `primaryPreferred` | 主节点故障时降级读 |
| `secondary` | 分担主节点负载 |
| `secondaryPreferred` | 读多写少场景 |
| `nearest` | 跨地域部署，低延迟 |

## 5. Write Concern 与持久性

### 5.1 Write Concern 级别

```mermaid
graph TB
    subgraph "**Write Concern 持久性保证**"
        direction TB
        
        W0["**w: 0**<br/>无确认<br/>最快，无保证"]
        W1["**w: 1**<br/>Primary 确认<br/>平衡"]
        WM["**w: majority**<br/>多数确认<br/>推荐"]
        WN["**w: n**<br/>指定数量<br/>自定义"]
        J["**j: true**<br/>日志持久化"]
    end
    
    style W0 fill:#FFCDD2,stroke:#C62828,stroke-width:2px
    style W1 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style WM fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style WN fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style J fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

### 5.2 Write Concern 与延迟

```mermaid
graph LR
    subgraph "**延迟与持久性权衡**"
        direction LR
        
        Fast["**快速**<br/>w:0"]
        Balance["**平衡**<br/>w:1"]
        Safe["**安全**<br/>w:majority"]
        Durable["**持久**<br/>w:majority, j:true"]
    end
    
    Fast --> Balance --> Safe --> Durable
    
    style Fast fill:#FFCDD2,stroke:#C62828,stroke-width:2px
    style Balance fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Safe fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Durable fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
```

## 6. 节点类型

### 6.1 节点角色

```mermaid
graph TB
    subgraph "**副本集节点类型**"
        direction TB
        
        subgraph "**数据节点**"
            Primary["**Primary**<br/>读写主节点"]
            Secondary["**Secondary**<br/>只读从节点"]
            Hidden["**Hidden**<br/>隐藏节点"]
            Delayed["**Delayed**<br/>延迟节点"]
        end
        
        subgraph "**非数据节点**"
            Arbiter["**Arbiter**<br/>仲裁节点"]
        end
    end
    
    style Primary fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Secondary fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Hidden fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Delayed fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Arbiter fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

### 6.2 节点配置示例

```javascript
// 副本集配置
{
  _id: "myReplicaSet",
  members: [
    { _id: 0, host: "mongo1:27017", priority: 2 },
    { _id: 1, host: "mongo2:27017", priority: 1 },
    { _id: 2, host: "mongo3:27017", priority: 1 },
    { _id: 3, host: "mongo4:27017", hidden: true, priority: 0 },
    { _id: 4, host: "mongo5:27017", arbiterOnly: true }
  ]
}
```

## 7. 跨数据中心部署

### 7.1 多数据中心架构

```mermaid
graph TB
    subgraph "**跨数据中心部署**"
        direction TB
        
        subgraph "**DC1 - 主数据中心**"
            DC1_P["**Primary**"]
            DC1_S["**Secondary**"]
        end
        
        subgraph "**DC2 - 灾备数据中心**"
            DC2_S1["**Secondary**"]
            DC2_S2["**Secondary**"]
        end
        
        subgraph "**DC3 - 仲裁**"
            DC3_A["**Arbiter**"]
        end
    end
    
    DC1_P <--> DC1_S
    DC1_P <--> DC2_S1
    DC1_P <--> DC2_S2
    DC1_P <--> DC3_A
    
    style DC1_P fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style DC1_S fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style DC2_S1 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style DC2_S2 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style DC3_A fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

### 7.2 Zone 配置

```javascript
// 配置数据中心区域
rs.reconfig({
  _id: "myRS",
  members: [
    { _id: 0, host: "dc1-mongo1:27017", tags: { dc: "DC1" } },
    { _id: 1, host: "dc1-mongo2:27017", tags: { dc: "DC1" } },
    { _id: 2, host: "dc2-mongo1:27017", tags: { dc: "DC2" } },
    { _id: 3, host: "dc2-mongo2:27017", tags: { dc: "DC2" } }
  ],
  settings: {
    getLastErrorModes: {
      multiDC: { dc: 2 }
    }
  }
})
```

## 8. 回滚处理

### 8.1 回滚场景

```mermaid
graph TB
    subgraph "**回滚场景**"
        direction TB
        
        Normal["**正常状态**<br/>Primary: A<br/>操作: 1,2,3"]
        
        Partition["**网络分区**<br/>A 隔离<br/>B 成为 Primary"]
        
        subgraph "**分区期间**"
            A_Writes["**A 的写入: 4,5**<br/>(未复制)"]
            B_Writes["**B 的写入: 4a,5a**<br/>(已复制)"]
        end
        
        Rejoin["**A 重新加入**<br/>需要回滚 4,5"]
    end
    
    Normal --> Partition
    Partition --> A_Writes
    Partition --> B_Writes
    A_Writes --> Rejoin
    B_Writes --> Rejoin
    
    style Normal fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Partition fill:#FFCDD2,stroke:#C62828,stroke-width:2px
    style A_Writes fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style B_Writes fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Rejoin fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

### 8.2 回滚数据保存

回滚的数据会保存到 `rollback/` 目录：

```
dbpath/rollback/
└── <database>.<collection>.<timestamp>.bson
```

## 9. mongos 高可用

### 9.1 多 mongos 部署

```mermaid
graph TB
    subgraph "**mongos 高可用**"
        direction TB
        
        LB["**负载均衡器**<br/>HAProxy/Nginx"]
        
        subgraph "**mongos 池**"
            M1["**mongos 1**"]
            M2["**mongos 2**"]
            M3["**mongos 3**"]
        end
        
        Config["**Config Servers**"]
        Shards["**Shards**"]
    end
    
    LB --> M1
    LB --> M2
    LB --> M3
    M1 --> Config
    M2 --> Config
    M3 --> Config
    M1 --> Shards
    M2 --> Shards
    M3 --> Shards
    
    style LB fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style M1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style M2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style M3 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Config fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Shards fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

## 10. 监控与告警

### 10.1 关键指标

| 指标 | 描述 | 告警阈值 |
|------|------|----------|
| `replSetGetStatus` | 副本集状态 | 非正常状态 |
| `replication lag` | 复制延迟 | > 10s |
| `oplog window` | oplog 窗口 | < 24h |
| `election` | 选举次数 | 频繁选举 |

### 10.2 健康检查命令

```javascript
// 副本集状态
rs.status()

// 复制延迟
rs.printReplicationInfo()
rs.printSecondaryReplicationInfo()

// oplog 信息
db.getReplicationInfo()
```

## 11. 最佳实践

### 11.1 部署建议

| 建议 | 说明 |
|------|------|
| **奇数节点** | 确保选举成功 |
| **多数在主 DC** | 保证写入可用 |
| **隐藏节点备份** | 不影响生产 |
| **延迟节点容灾** | 误操作恢复 |

### 11.2 配置建议

```javascript
// 推荐配置
{
  settings: {
    chainingAllowed: true,
    heartbeatTimeoutSecs: 10,
    electionTimeoutMillis: 10000,
    catchUpTimeoutMillis: -1,
    getLastErrorDefaults: {
      w: "majority",
      wtimeout: 5000
    }
  }
}
```

## 12. 相关文档

- [架构总览](./01-architecture-overview.md)
- [复制系统](./04-replication.md)
- [分片系统](./05-sharding.md)
- [日志与恢复](./08-logging-recovery.md)
- [备份原理](./10-backup.md)


