# MongoDB 技术文档索引

## 概述

本文档系列全面介绍 MongoDB 数据库的架构设计、核心模块、运行原理和最佳实践。基于 MongoDB 源码分析，深入剖析各子系统的实现细节。

## 文档导航

```mermaid
graph TB
    subgraph "**MongoDB 技术文档体系**"
        direction TB
        
        Index["**索引文档**<br/>00-index.md"]
        
        subgraph "**基础架构**"
            Arch["**01-架构总览**"]
            Modules["**02-模块详解**"]
        end
        
        subgraph "**存储系统**"
            Storage["**03-存储引擎**"]
            Logging["**08-日志与恢复**"]
            Backup["**10-备份原理**"]
        end
        
        subgraph "**分布式系统**"
            Repl["**04-复制系统**"]
            Shard["**05-分片系统**"]
            HA["**09-高可用方案**"]
        end
        
        subgraph "**核心功能**"
            Network["**06-网络模型**"]
            Trans["**07-事务系统**"]
        end
        
        subgraph "**应用实践**"
            Cases["**11-使用场景**"]
        end
    end
    
    Index --> Arch --> Modules
    Modules --> Storage --> Logging --> Backup
    Modules --> Repl --> Shard --> HA
    Modules --> Network --> Trans
    Trans --> Cases
    
    style Index fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Arch fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Modules fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Storage fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Logging fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Backup fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Repl fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Shard fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style HA fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Network fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Trans fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Cases fill:#E0F7FA,stroke:#00838F,stroke-width:2px
```

## 文档列表

### 基础架构

| 文档 | 描述 | 关键内容 |
|------|------|----------|
| [01-架构总览](./01-architecture-overview.md) | MongoDB 整体架构设计 | mongod/mongos 架构、部署模式、数据流 |
| [02-模块详解](./02-modules.md) | 核心模块深度解析 | 查询引擎、执行引擎、存储接口、命令处理 |

### 存储系统

| 文档 | 描述 | 关键内容 |
|------|------|----------|
| [03-存储引擎](./03-storage-engine.md) | WiredTiger 存储引擎 | B+树、LSM、缓存管理、压缩、检查点 |
| [08-日志与恢复](./08-logging-recovery.md) | 日志系统与崩溃恢复 | WAL、oplog、检查点、恢复流程 |
| [10-备份原理](./10-backup.md) | 备份与恢复策略 | 快照备份、mongodump、PITR、增量备份 |

### 分布式系统

| 文档 | 描述 | 关键内容 |
|------|------|----------|
| [04-复制系统](./04-replication.md) | 副本集复制原理 | oplog 复制、选举机制、同步流程 |
| [05-分片系统](./05-sharding.md) | 分片集群架构 | 分片键、数据分布、Chunk 迁移、均衡器 |
| [09-高可用方案](./09-high-availability.md) | 高可用架构设计 | 故障转移、读写分离、跨数据中心部署 |

### 核心功能

| 文档 | 描述 | 关键内容 |
|------|------|----------|
| [06-网络模型](./06-network-transport.md) | 网络传输层设计 | Session 管理、连接池、协议处理 |
| [07-事务系统](./07-transaction-system.md) | 事务与 MVCC | 多文档事务、快照隔离、两阶段提交 |

### 应用实践

| 文档 | 描述 | 关键内容 |
|------|------|----------|
| [11-使用场景](./11-use-cases.md) | 典型应用场景 | CMS、电商、IoT、游戏、日志分析 |

## 知识体系图

```mermaid
graph TB
    subgraph "**MongoDB 知识体系**"
        direction TB
        
        subgraph "**入门阶段**"
            Basic["**基础概念**<br/>文档、集合、数据库"]
            CRUD["**CRUD 操作**<br/>增删改查"]
            Index["**索引基础**<br/>单键、复合、多键"]
        end
        
        subgraph "**进阶阶段**"
            Agg["**聚合框架**<br/>管道操作"]
            Schema["**模式设计**<br/>数据建模"]
            Perf["**性能优化**<br/>索引、查询优化"]
        end
        
        subgraph "**高级阶段**"
            Repl["**复制集**<br/>高可用"]
            Shard["**分片**<br/>水平扩展"]
            Trans["**事务**<br/>ACID"]
        end
        
        subgraph "**运维阶段**"
            Backup["**备份恢复**"]
            Monitor["**监控告警**"]
            Security["**安全加固**"]
        end
    end
    
    Basic --> CRUD --> Index
    Index --> Agg --> Schema --> Perf
    Perf --> Repl --> Shard --> Trans
    Trans --> Backup --> Monitor --> Security
    
    style Basic fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style CRUD fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Index fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Agg fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Schema fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Perf fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Repl fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Shard fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Trans fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Backup fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Monitor fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Security fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

## 核心架构概览

```mermaid
graph TB
    subgraph "**MongoDB 核心架构**"
        direction TB
        
        subgraph "**客户端层**"
            Client["**应用客户端**"]
            Driver["**MongoDB Driver**"]
        end
        
        subgraph "**路由层**"
            Mongos["**mongos**<br/>查询路由"]
        end
        
        subgraph "**服务层**"
            subgraph "**mongod 实例**"
                Query["**查询引擎**"]
                Exec["**执行引擎**"]
                Storage["**存储引擎 API**"]
            end
        end
        
        subgraph "**存储层**"
            WT["**WiredTiger**"]
            Journal["**Journal**"]
            Data["**数据文件**"]
        end
        
        subgraph "**复制层**"
            Oplog["**Oplog**"]
            Repl["**复制协调器**"]
        end
    end
    
    Client --> Driver --> Mongos
    Mongos --> Query
    Query --> Exec --> Storage
    Storage --> WT --> Data
    WT --> Journal
    Storage --> Oplog --> Repl
    
    style Client fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Driver fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Mongos fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Query fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Exec fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Storage fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style WT fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Journal fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Data fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Oplog fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Repl fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

## 关键组件交互

### 写入流程

```mermaid
sequenceDiagram
    participant C as **客户端**
    participant M as **mongod**
    participant Q as **查询引擎**
    participant S as **存储引擎**
    participant O as **Oplog**
    participant R as **Secondary**
    
    rect rgb(232, 245, 233)
        Note over C,R: 写入阶段
        C->>M: insert/update/delete
        M->>Q: 解析命令
        Q->>S: 执行写入
        S->>S: 写入 WAL
        S->>O: 写入 Oplog
    end
    
    rect rgb(227, 242, 253)
        Note over C,R: 复制阶段
        R->>O: 拉取 Oplog
        R->>R: 应用操作
    end
    
    rect rgb(255, 243, 224)
        Note over C,R: 确认阶段
        M-->>C: 写入确认
    end
```

### 读取流程

```mermaid
sequenceDiagram
    participant C as **客户端**
    participant M as **mongod**
    participant Q as **查询引擎**
    participant P as **查询规划器**
    participant E as **执行引擎**
    participant S as **存储引擎**
    
    rect rgb(232, 245, 233)
        Note over C,S: 查询解析
        C->>M: find/aggregate
        M->>Q: 解析查询
    end
    
    rect rgb(227, 242, 253)
        Note over C,S: 查询优化
        Q->>P: 生成执行计划
        P->>P: 选择最优计划
    end
    
    rect rgb(255, 243, 224)
        Note over C,S: 执行阶段
        P->>E: 执行计划
        E->>S: 读取数据
        S-->>E: 返回文档
        E-->>C: 返回结果
    end
```

## 版本信息

| 项目 | 版本 |
|------|------|
| **文档版本** | 1.0 |
| **MongoDB 版本** | 8.0+ |
| **更新日期** | 2024-01 |

## 参考资源

### 官方文档
- [MongoDB 官方文档](https://docs.mongodb.com/)
- [MongoDB 大学](https://university.mongodb.com/)
- [MongoDB 手册](https://www.mongodb.com/docs/manual/)

### 源码目录
- `src/mongo/db/` - 数据库核心
- `src/mongo/s/` - 分片路由
- `src/mongo/transport/` - 网络传输
- `src/mongo/db/storage/` - 存储引擎
- `src/mongo/db/repl/` - 复制系统

### 内部文档
- `docs/README.md` - 内部文档索引
- `src/mongo/db/storage/README.md` - 存储引擎 API
- `src/mongo/db/repl/README.md` - 复制系统
- `src/mongo/transport/README.md` - 网络传输

## 文档更新记录

| 日期 | 版本 | 更新内容 |
|------|------|----------|
| 2024-01-20 | 1.0 | 初始版本，完成全部 11 个模块文档 |

---

**提示**: 建议按照文档编号顺序阅读，从架构总览开始，逐步深入各子系统。


