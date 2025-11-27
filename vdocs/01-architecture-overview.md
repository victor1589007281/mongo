# MongoDB 架构总览

## 1. 概述

MongoDB 是一个高性能、高可用、可扩展的开源 NoSQL 文档数据库。它使用 JSON-like 的 BSON 格式存储文档，支持灵活的数据模型、丰富的查询语言和强大的索引功能。

## 2. 核心组件

MongoDB 主要由以下核心组件组成：

```mermaid
graph TB
    subgraph "**MongoDB 核心架构**"
        direction TB
        
        subgraph "**客户端层**"
            Client["**客户端<br/>Drivers/Shell**"]
        end
        
        subgraph "**路由层**"
            Mongos["**mongos<br/>分片路由**"]
        end
        
        subgraph "**服务层**"
            Mongod["**mongod<br/>数据库服务器**"]
        end
        
        subgraph "**存储层**"
            WiredTiger["**WiredTiger<br/>存储引擎**"]
        end
    end
    
    Client --> Mongos
    Client --> Mongod
    Mongos --> Mongod
    Mongod --> WiredTiger
    
    style Client fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Mongos fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Mongod fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style WiredTiger fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

### 2.1 mongod - 数据库服务器

`mongod` 是 MongoDB 的核心守护进程，负责：
- 数据存储和检索
- 接收和处理客户端请求
- 执行查询和聚合操作
- 管理复制和分片
- 执行数据持久化

### 2.2 mongos - 分片路由

`mongos` 是分片集群的路由服务，负责：
- 接收客户端请求并路由到相应的分片
- 合并来自多个分片的查询结果
- 无状态设计，可水平扩展

### 2.3 WiredTiger - 存储引擎

WiredTiger 是 MongoDB 默认的存储引擎，提供：
- 文档级并发控制
- 压缩支持
- 检查点和日志功能
- MVCC 支持

## 3. 系统架构图

```mermaid
graph TB
    subgraph "**MongoDB 分片集群架构**"
        direction TB
        
        subgraph "**应用层**"
            App1["**应用程序 1**"]
            App2["**应用程序 2**"]
            App3["**应用程序 3**"]
        end
        
        subgraph "**路由层 Router Tier**"
            Router1["**mongos 1**"]
            Router2["**mongos 2**"]
        end
        
        subgraph "**配置服务器 Config Servers**"
            Config1["**Config RS<br/>Primary**"]
            Config2["**Config RS<br/>Secondary**"]
            Config3["**Config RS<br/>Secondary**"]
        end
        
        subgraph "**分片 Shard 1**"
            Shard1P["**Primary**"]
            Shard1S1["**Secondary**"]
            Shard1S2["**Secondary**"]
        end
        
        subgraph "**分片 Shard 2**"
            Shard2P["**Primary**"]
            Shard2S1["**Secondary**"]
            Shard2S2["**Secondary**"]
        end
    end
    
    App1 --> Router1
    App2 --> Router1
    App2 --> Router2
    App3 --> Router2
    
    Router1 --> Config1
    Router2 --> Config1
    Config1 --- Config2
    Config1 --- Config3
    
    Router1 --> Shard1P
    Router1 --> Shard2P
    Router2 --> Shard1P
    Router2 --> Shard2P
    
    Shard1P --- Shard1S1
    Shard1P --- Shard1S2
    Shard2P --- Shard2S1
    Shard2P --- Shard2S2
    
    style App1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style App2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style App3 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Router1 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Router2 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Config1 fill:#FFF8E1,stroke:#F57C00,stroke-width:2px
    style Config2 fill:#FFF8E1,stroke:#F57C00,stroke-width:2px
    style Config3 fill:#FFF8E1,stroke:#F57C00,stroke-width:2px
    style Shard1P fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Shard1S1 fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Shard1S2 fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Shard2P fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Shard2S1 fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Shard2S2 fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

## 4. 源码目录结构

MongoDB 源码的主要目录结构如下：

| 目录 | 描述 |
|------|------|
| `src/mongo/db/` | 数据库核心功能，包括查询、存储、复制等 |
| `src/mongo/s/` | 分片相关代码 |
| `src/mongo/transport/` | 网络传输层 |
| `src/mongo/client/` | 客户端驱动代码 |
| `src/mongo/bson/` | BSON 序列化/反序列化 |
| `src/mongo/executor/` | 任务执行器 |
| `src/mongo/util/` | 通用工具类 |
| `src/third_party/wiredtiger/` | WiredTiger 存储引擎 |

### 4.1 核心子模块

```mermaid
graph LR
    subgraph "**src/mongo/db/ 核心模块**"
        direction TB
        
        Storage["**storage/**<br/>存储引擎接口"]
        Repl["**repl/**<br/>复制系统"]
        Query["**query/**<br/>查询引擎"]
        Commands["**commands/**<br/>命令处理"]
        Transaction["**transaction/**<br/>事务系统"]
        Catalog["**catalog/**<br/>元数据目录"]
        Index["**index/**<br/>索引管理"]
        Auth["**auth/**<br/>认证授权"]
    end
    
    style Storage fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Repl fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Query fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Commands fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Transaction fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Catalog fill:#FFF8E1,stroke:#F57C00,stroke-width:2px
    style Index fill:#E0F7FA,stroke:#00838F,stroke-width:2px
    style Auth fill:#FFEBEE,stroke:#C62828,stroke-width:2px
```

## 5. 请求处理流程

```mermaid
sequenceDiagram
    participant C as **客户端**
    participant T as **Transport Layer**
    participant S as **ServiceEntryPoint**
    participant CMD as **Command**
    participant SE as **Storage Engine**
    
    rect rgb(232, 245, 233)
        Note over C,SE: 请求接收阶段
        C->>T: 发送请求
        T->>S: 创建 Session
        S->>S: 解析请求消息
    end
    
    rect rgb(227, 242, 253)
        Note over C,SE: 命令执行阶段
        S->>CMD: 路由到命令处理器
        CMD->>SE: 执行存储操作
        SE-->>CMD: 返回结果
    end
    
    rect rgb(255, 243, 224)
        Note over C,SE: 响应返回阶段
        CMD-->>S: 返回命令结果
        S-->>T: 构建响应消息
        T-->>C: 发送响应
    end
```

## 6. 数据模型

### 6.1 BSON 文档结构

MongoDB 使用 BSON（Binary JSON）格式存储文档：

```json
{
    "_id": ObjectId("507f1f77bcf86cd799439011"),
    "name": "MongoDB",
    "type": "database",
    "count": 1,
    "info": {
        "x": 203,
        "y": 102
    },
    "tags": ["database", "nosql", "document"]
}
```

### 6.2 数据组织层次

```mermaid
graph TB
    subgraph "**MongoDB 数据层次结构**"
        direction TB
        
        DB["**Database<br/>数据库**"]
        Coll1["**Collection 1<br/>集合**"]
        Coll2["**Collection 2<br/>集合**"]
        Doc1["**Document<br/>文档**"]
        Doc2["**Document<br/>文档**"]
        Doc3["**Document<br/>文档**"]
        Index1["**Index<br/>索引**"]
        Index2["**Index<br/>索引**"]
    end
    
    DB --> Coll1
    DB --> Coll2
    Coll1 --> Doc1
    Coll1 --> Doc2
    Coll2 --> Doc3
    Coll1 --> Index1
    Coll2 --> Index2
    
    style DB fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Coll1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Coll2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Doc1 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Doc2 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Doc3 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Index1 fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Index2 fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

## 7. 关键设计原则

### 7.1 高可用性
- 副本集（Replica Set）提供数据冗余
- 自动故障转移
- 读写分离支持

### 7.2 可扩展性
- 水平分片（Sharding）
- 无状态路由（mongos）
- 自动数据均衡

### 7.3 灵活性
- 无模式设计
- 动态文档结构
- 丰富的数据类型支持

### 7.4 高性能
- 内存映射存储
- 文档级锁定
- 索引优化
- 聚合框架

## 8. 相关文档

- [模块详解](./02-modules-detail.md)
- [存储引擎](./03-storage-engine.md)
- [复制系统](./04-replication.md)
- [分片系统](./05-sharding.md)
- [网络模型](./06-network-model.md)
- [事务系统](./07-transaction-system.md)
- [日志与恢复](./08-logging-recovery.md)
- [高可用方案](./09-high-availability.md)
- [备份原理](./10-backup.md)
- [使用场景与案例](./11-use-cases.md)


