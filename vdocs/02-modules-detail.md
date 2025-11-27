# MongoDB 核心模块详解

## 1. 模块概览

MongoDB 的源码按照功能划分为多个模块，每个模块负责特定的功能领域。本文档详细介绍各核心模块的职责和实现原理。

```mermaid
graph TB
    subgraph "**MongoDB 核心模块架构**"
        direction TB
        
        subgraph "**应用层 Application Layer**"
            Commands["**Commands<br/>命令处理**"]
            Query["**Query Engine<br/>查询引擎**"]
            Aggregation["**Aggregation<br/>聚合框架**"]
        end
        
        subgraph "**协调层 Coordination Layer**"
            Replication["**Replication<br/>复制系统**"]
            Sharding["**Sharding<br/>分片系统**"]
            Transaction["**Transaction<br/>事务管理**"]
        end
        
        subgraph "**存储层 Storage Layer**"
            Catalog["**Catalog<br/>元数据管理**"]
            Storage["**Storage Engine<br/>存储引擎**"]
            Index["**Index<br/>索引系统**"]
        end
        
        subgraph "**基础设施层 Infrastructure Layer**"
            Transport["**Transport<br/>网络传输**"]
            Executor["**Executor<br/>执行器**"]
            Auth["**Auth<br/>认证授权**"]
        end
    end
    
    Commands --> Query
    Commands --> Aggregation
    Query --> Catalog
    Query --> Storage
    Aggregation --> Query
    
    Replication --> Storage
    Sharding --> Replication
    Transaction --> Storage
    
    Catalog --> Storage
    Index --> Storage
    
    Transport --> Commands
    Executor --> Transport
    Auth --> Commands
    
    style Commands fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Query fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Aggregation fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Replication fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Sharding fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Transaction fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Catalog fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Storage fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Index fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Transport fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Executor fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Auth fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

## 2. 命令处理模块 (Commands)

### 2.1 概述

命令处理模块位于 `src/mongo/db/commands/`，负责处理所有来自客户端的命令请求。

### 2.2 命令执行流程

```mermaid
sequenceDiagram
    participant C as **客户端**
    participant SEP as **ServiceEntryPoint**
    participant CR as **CommandRegistry**
    participant CMD as **Command**
    participant SE as **StorageEngine**
    
    rect rgb(232, 245, 233)
        Note over C,SE: 命令解析阶段
        C->>SEP: OP_MSG 请求
        SEP->>SEP: 解析 BSON 命令
        SEP->>CR: 查找命令处理器
        CR-->>SEP: 返回 Command 实例
    end
    
    rect rgb(227, 242, 253)
        Note over C,SE: 命令执行阶段
        SEP->>CMD: typedRun() 执行
        CMD->>CMD: 权限检查
        CMD->>SE: 执行存储操作
        SE-->>CMD: 返回结果
    end
    
    rect rgb(255, 243, 224)
        Note over C,SE: 响应构建阶段
        CMD-->>SEP: 构建响应
        SEP-->>C: 返回结果
    end
```

### 2.3 核心类

| 类名 | 职责 |
|------|------|
| `Command` | 命令基类，定义命令接口 |
| `BasicCommand` | 简单命令基类 |
| `TypedCommand` | 类型安全的命令模板 |
| `CommandInvocation` | 命令调用包装器 |

### 2.4 源码位置

```
src/mongo/db/commands/
├── find_cmd.cpp           # find 命令
├── insert.cpp             # insert 命令
├── update.cpp             # update 命令
├── delete.cpp             # delete 命令
├── aggregate_command.cpp  # 聚合命令
└── ...
```

## 3. 查询引擎模块 (Query)

### 3.1 概述

查询引擎位于 `src/mongo/db/query/`，负责解析、优化和执行查询操作。

### 3.2 查询处理流程

```mermaid
graph TB
    subgraph "**查询处理流程**"
        direction TB
        
        Parse["**1. 解析 Parse**<br/>BSON → CanonicalQuery"]
        Analyze["**2. 分析 Analyze**<br/>查询分析"]
        Plan["**3. 计划 Plan**<br/>生成查询计划"]
        Optimize["**4. 优化 Optimize**<br/>选择最优计划"]
        Execute["**5. 执行 Execute**<br/>执行查询"]
        Return["**6. 返回 Return**<br/>返回结果"]
    end
    
    Parse --> Analyze
    Analyze --> Plan
    Plan --> Optimize
    Optimize --> Execute
    Execute --> Return
    
    style Parse fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Analyze fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Plan fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Optimize fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Execute fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Return fill:#E0F7FA,stroke:#00838F,stroke-width:2px
```

### 3.3 查询计划器

```mermaid
graph TB
    subgraph "**查询计划生成**"
        direction TB
        
        CQ["**CanonicalQuery**<br/>规范化查询"]
        
        subgraph "**计划候选**"
            Plan1["**Plan 1**<br/>COLLSCAN"]
            Plan2["**Plan 2**<br/>IXSCAN + FETCH"]
            Plan3["**Plan 3**<br/>IXSCAN"]
        end
        
        Multi["**MultiPlanStage**<br/>多计划竞争"]
        Winner["**Winning Plan**<br/>最优计划"]
        Cache["**Plan Cache**<br/>计划缓存"]
    end
    
    CQ --> Plan1
    CQ --> Plan2
    CQ --> Plan3
    Plan1 --> Multi
    Plan2 --> Multi
    Plan3 --> Multi
    Multi --> Winner
    Winner --> Cache
    
    style CQ fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Plan1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Plan2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Plan3 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Multi fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Winner fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Cache fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

### 3.4 执行阶段 (Execution Stages)

| 阶段 | 描述 |
|------|------|
| `COLLSCAN` | 全集合扫描 |
| `IXSCAN` | 索引扫描 |
| `FETCH` | 文档获取 |
| `SORT` | 排序操作 |
| `LIMIT` | 限制返回数量 |
| `SKIP` | 跳过文档 |
| `PROJECT` | 投影操作 |
| `GROUP` | 分组操作 |

## 4. 聚合框架模块 (Aggregation)

### 4.1 概述

聚合框架位于 `src/mongo/db/pipeline/`，提供强大的数据处理和分析能力。

### 4.2 聚合管道架构

```mermaid
graph LR
    subgraph "**聚合管道流程**"
        direction LR
        
        Input["**Input**<br/>输入文档流"]
        Match["**$match**<br/>过滤"]
        Group["**$group**<br/>分组"]
        Sort["**$sort**<br/>排序"]
        Project["**$project**<br/>投影"]
        Output["**Output**<br/>输出结果"]
    end
    
    Input --> Match
    Match --> Group
    Group --> Sort
    Sort --> Project
    Project --> Output
    
    style Input fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Match fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Group fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Sort fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Project fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Output fill:#E0F7FA,stroke:#00838F,stroke-width:2px
```

### 4.3 常用聚合阶段

| 阶段 | 功能 |
|------|------|
| `$match` | 过滤文档 |
| `$group` | 分组聚合 |
| `$project` | 字段投影 |
| `$sort` | 排序 |
| `$limit` | 限制数量 |
| `$skip` | 跳过文档 |
| `$unwind` | 展开数组 |
| `$lookup` | 关联查询 |
| `$facet` | 多面聚合 |

## 5. 元数据目录模块 (Catalog)

### 5.1 概述

目录模块位于 `src/mongo/db/catalog/` 和 `src/mongo/db/shard_role/shard_catalog/`，管理数据库和集合的元数据。

### 5.2 目录层次结构

```mermaid
graph TB
    subgraph "**Catalog 层次结构**"
        direction TB
        
        GlobalCatalog["**GlobalCatalog**<br/>全局目录"]
        
        subgraph "**数据库级别**"
            DB1["**Database 1**"]
            DB2["**Database 2**"]
        end
        
        subgraph "**集合级别**"
            Coll1["**Collection 1**"]
            Coll2["**Collection 2**"]
            Coll3["**Collection 3**"]
        end
        
        subgraph "**索引级别**"
            Idx1["**Index 1**"]
            Idx2["**Index 2**"]
            Idx3["**Index 3**"]
        end
    end
    
    GlobalCatalog --> DB1
    GlobalCatalog --> DB2
    DB1 --> Coll1
    DB1 --> Coll2
    DB2 --> Coll3
    Coll1 --> Idx1
    Coll1 --> Idx2
    Coll3 --> Idx3
    
    style GlobalCatalog fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style DB1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style DB2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Coll1 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Coll2 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Coll3 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Idx1 fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Idx2 fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Idx3 fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

### 5.3 核心类

| 类名 | 职责 |
|------|------|
| `CollectionCatalog` | 集合目录，管理所有集合元数据 |
| `Collection` | 集合抽象，封装集合操作 |
| `DatabaseHolder` | 数据库持有者 |
| `IndexCatalog` | 索引目录 |

## 6. 索引模块 (Index)

### 6.1 概述

索引模块位于 `src/mongo/db/index/`，负责索引的创建、维护和查询。

### 6.2 索引类型

```mermaid
graph TB
    subgraph "**MongoDB 索引类型**"
        direction TB
        
        BTree["**B-Tree Index**<br/>默认索引类型"]
        Hash["**Hashed Index**<br/>哈希索引"]
        Text["**Text Index**<br/>全文索引"]
        Geo["**Geospatial Index**<br/>地理空间索引"]
        Wildcard["**Wildcard Index**<br/>通配符索引"]
        Compound["**Compound Index**<br/>复合索引"]
    end
    
    style BTree fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Hash fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Text fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Geo fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Wildcard fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Compound fill:#E0F7FA,stroke:#00838F,stroke-width:2px
```

### 6.3 索引结构

```mermaid
graph TB
    subgraph "**B-Tree 索引结构**"
        direction TB
        
        Root["**根节点 Root**<br/>[30, 60]"]
        
        Node1["**内部节点**<br/>[10, 20]"]
        Node2["**内部节点**<br/>[40, 50]"]
        Node3["**内部节点**<br/>[70, 80]"]
        
        Leaf1["**叶节点**<br/>数据指针"]
        Leaf2["**叶节点**<br/>数据指针"]
        Leaf3["**叶节点**<br/>数据指针"]
        Leaf4["**叶节点**<br/>数据指针"]
    end
    
    Root --> Node1
    Root --> Node2
    Root --> Node3
    
    Node1 --> Leaf1
    Node1 --> Leaf2
    Node2 --> Leaf3
    Node3 --> Leaf4
    
    style Root fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Node1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Node2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Node3 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Leaf1 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Leaf2 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Leaf3 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Leaf4 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

## 7. 执行器模块 (Executor)

### 7.1 概述

执行器模块位于 `src/mongo/executor/`，负责异步任务调度和网络通信。

### 7.2 执行器架构

```mermaid
graph TB
    subgraph "**执行器架构**"
        direction TB
        
        Pool["**TaskExecutorPool**<br/>执行器池"]
        
        subgraph "**执行器实例**"
            TE1["**TaskExecutor 1**"]
            TE2["**TaskExecutor 2**"]
            TE3["**TaskExecutor n**"]
        end
        
        subgraph "**线程池**"
            TP["**ThreadPool**<br/>工作线程"]
        end
        
        subgraph "**网络接口**"
            NI["**NetworkInterface**<br/>网络通信"]
        end
    end
    
    Pool --> TE1
    Pool --> TE2
    Pool --> TE3
    TE1 --> TP
    TE2 --> TP
    TE3 --> TP
    TE1 --> NI
    TE2 --> NI
    TE3 --> NI
    
    style Pool fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style TE1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style TE2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style TE3 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style TP fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style NI fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

### 7.3 核心类

| 类名 | 职责 |
|------|------|
| `TaskExecutor` | 任务执行器接口 |
| `ThreadPoolTaskExecutor` | 基于线程池的执行器 |
| `NetworkInterface` | 网络通信接口 |
| `TaskExecutorPool` | 执行器池 |

## 8. 认证授权模块 (Auth)

### 8.1 概述

认证授权模块位于 `src/mongo/db/auth/`，负责用户认证和权限管理。

### 8.2 认证流程

```mermaid
sequenceDiagram
    participant C as **客户端**
    participant A as **AuthManager**
    participant U as **UserCache**
    participant DB as **admin.system.users**
    
    rect rgb(232, 245, 233)
        Note over C,DB: SCRAM-SHA-256 认证
        C->>A: saslStart
        A->>U: 查找用户
        U->>DB: 获取用户凭证
        DB-->>U: 用户信息
        U-->>A: 用户凭证
        A-->>C: challenge
        C->>A: saslContinue(proof)
        A->>A: 验证证明
        A-->>C: 认证成功
    end
```

### 8.3 权限模型

```mermaid
graph TB
    subgraph "**MongoDB RBAC 权限模型**"
        direction TB
        
        User["**User**<br/>用户"]
        
        subgraph "**角色 Roles**"
            Role1["**read**<br/>只读"]
            Role2["**readWrite**<br/>读写"]
            Role3["**dbAdmin**<br/>数据库管理"]
            Role4["**userAdmin**<br/>用户管理"]
        end
        
        subgraph "**权限 Privileges**"
            P1["**find**"]
            P2["**insert**"]
            P3["**update**"]
            P4["**remove**"]
            P5["**createIndex**"]
        end
    end
    
    User --> Role1
    User --> Role2
    Role1 --> P1
    Role2 --> P1
    Role2 --> P2
    Role2 --> P3
    Role2 --> P4
    Role3 --> P5
    
    style User fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Role1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Role2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Role3 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Role4 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style P1 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style P2 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style P3 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style P4 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style P5 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

## 9. 日志模块 (Logv2)

### 9.1 概述

日志模块位于 `src/mongo/logv2/`，提供结构化日志功能。

### 9.2 日志组件

| 组件 | 描述 |
|------|------|
| `LOGV2` | 结构化日志宏 |
| `LogComponent` | 日志组件分类 |
| `LogSeverity` | 日志级别 |
| `LogDomain` | 日志域 |

### 9.3 日志级别

| 级别 | 用途 |
|------|------|
| `Fatal` | 致命错误 |
| `Error` | 错误信息 |
| `Warning` | 警告信息 |
| `Info` | 一般信息 |
| `Debug` | 调试信息 |

## 10. 相关文档

- [架构总览](./01-architecture-overview.md)
- [存储引擎](./03-storage-engine.md)
- [复制系统](./04-replication.md)
- [分片系统](./05-sharding.md)
- [网络模型](./06-network-model.md)
- [事务系统](./07-transaction-system.md)


