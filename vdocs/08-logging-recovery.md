# MongoDB 日志系统与崩溃恢复详解

## 1. 概述

MongoDB 使用多层日志机制确保数据持久性和一致性恢复能力。主要包括 WiredTiger 的 WAL 日志、MongoDB 的 Oplog 以及检查点机制。

## 2. 日志体系架构

```mermaid
graph TB
    subgraph "**MongoDB 日志体系**"
        direction TB
        
        subgraph "**应用层**"
            Write["**写操作**"]
        end
        
        subgraph "**复制层**"
            Oplog["**Oplog**<br/>local.oplog.rs"]
        end
        
        subgraph "**存储层**"
            WT["**WiredTiger**"]
            Journal["**WAL Journal**<br/>WiredTigerLog.*"]
            Checkpoint["**Checkpoint**<br/>数据文件"]
        end
    end
    
    Write --> Oplog
    Write --> WT
    WT --> Journal
    WT --> Checkpoint
    
    style Write fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Oplog fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style WT fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Journal fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Checkpoint fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

## 3. WiredTiger WAL 日志

### 3.1 WAL 原理

Write-Ahead Logging (WAL) 确保在数据写入数据文件之前，先写入日志：

```mermaid
sequenceDiagram
    participant App as **应用**
    participant WT as **WiredTiger**
    participant Log as **WAL 日志**
    participant Data as **数据文件**
    
    rect rgb(232, 245, 233)
        Note over App,Data: 写入流程
        App->>WT: write(data)
        WT->>WT: 修改内存页
        WT->>Log: 写入日志记录
        Log-->>WT: 日志确认
        WT-->>App: 写入成功
    end
    
    rect rgb(227, 242, 253)
        Note over App,Data: 检查点（异步）
        WT->>Data: 刷新脏页
        WT->>Data: 更新检查点
    end
```

### 3.2 日志记录格式

```mermaid
graph TB
    subgraph "**WAL 日志记录结构**"
        direction TB
        
        Record["**Log Record**"]
        
        subgraph "**记录头**"
            LSN["**LSN**<br/>[file, offset]"]
            Flags["**hdr_flags**<br/>compressed等"]
            Len["**rec_len**<br/>记录长度"]
            Type["**type**<br/>commit/system等"]
        end
        
        subgraph "**记录体**"
            TxnId["**txnid**<br/>事务ID"]
            Ops["**ops[]**<br/>操作列表"]
        end
        
        subgraph "**操作详情**"
            OpType["**optype**<br/>row_put/remove"]
            FileId["**fileid**<br/>表ID"]
            Key["**key**<br/>键"]
            Value["**value**<br/>值"]
        end
    end
    
    Record --> LSN
    Record --> Flags
    Record --> Len
    Record --> Type
    Record --> TxnId
    Record --> Ops
    Ops --> OpType
    Ops --> FileId
    Ops --> Key
    Ops --> Value
    
    style Record fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style LSN fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Flags fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Len fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Type fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style TxnId fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Ops fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

### 3.3 日志刷新策略

| 策略 | 描述 |
|------|------|
| **定时刷新** | 默认每 100ms 刷新一次 |
| **按需刷新** | j:true 时立即刷新 |
| **组提交** | 批量刷新提高效率 |

## 4. Oplog 日志

### 4.1 Oplog 结构

```mermaid
graph TB
    subgraph "**Oplog 集合特性**"
        direction TB
        
        Oplog["**local.oplog.rs**<br/>Capped Collection"]
        
        subgraph "**特点**"
            Capped["**固定大小**<br/>自动淘汰旧条目"]
            Idempotent["**幂等操作**<br/>可重复应用"]
            Ordered["**有序**<br/>按时间戳排序"]
        end
        
        subgraph "**作用**"
            Repl["**复制**<br/>Secondary 同步"]
            Rollback["**回滚**<br/>撤销操作"]
            Recovery["**恢复**<br/>重放操作"]
        end
    end
    
    Oplog --> Capped
    Oplog --> Idempotent
    Oplog --> Ordered
    Oplog --> Repl
    Oplog --> Rollback
    Oplog --> Recovery
    
    style Oplog fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Capped fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Idempotent fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Ordered fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Repl fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Rollback fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Recovery fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

### 4.2 Oplog 条目示例

```javascript
{
  "ts": Timestamp(1592423489, 2),     // 时间戳
  "t": NumberLong(1),                  // 任期
  "h": NumberLong("-678139..."),       // 哈希
  "v": 2,                              // 版本
  "op": "u",                           // 操作类型
  "ns": "test.users",                  // 命名空间
  "ui": UUID("..."),                   // 集合 UUID
  "wall": ISODate("2020-06-17..."),   // 墙上时间
  "o": {                               // 更新内容
    "$set": { "age": 31 }
  },
  "o2": {                              // 查询条件
    "_id": ObjectId("...")
  }
}
```

### 4.3 Oplog 可见性

```mermaid
graph LR
    subgraph "**Oplog 可见性管理**"
        direction LR
        
        T1["**T1: 提交**"]
        Hole["**T2: 空洞**<br/>(未提交)"]
        T3["**T3: 提交**"]
        T4["**T4: 提交**"]
        
        Visible["**可见点**<br/>oplogReadTimestamp"]
    end
    
    T1 --> Hole --> T3 --> T4
    Visible -.-> T1
    
    style T1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Hole fill:#FFCDD2,stroke:#C62828,stroke-width:2px
    style T3 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style T4 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Visible fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
```

## 5. 检查点机制

### 5.1 检查点流程

```mermaid
sequenceDiagram
    participant WT as **WiredTiger**
    participant Cache as **缓存**
    participant Data as **数据文件**
    participant Meta as **元数据**
    
    rect rgb(232, 245, 233)
        Note over WT,Meta: 检查点开始
        WT->>WT: 获取 stable_timestamp
        WT->>WT: 创建一致性快照
    end
    
    rect rgb(227, 242, 253)
        Note over WT,Meta: 刷新数据
        WT->>Cache: 收集脏页
        Cache->>Data: 写入数据文件
        WT->>WT: 等待写入完成
    end
    
    rect rgb(255, 243, 224)
        Note over WT,Meta: 更新元数据
        WT->>Meta: 更新 checkpoint_timestamp
        WT->>Meta: 更新 WiredTiger.turtle
        WT->>WT: 检查点完成
    end
```

### 5.2 检查点配置

| 参数 | 默认值 | 描述 |
|------|--------|------|
| `syncPeriodSecs` | 60 | 检查点间隔 |
| `checkpoint_wait` | 0 | 额外等待时间 |

### 5.3 检查点与时间戳

```mermaid
graph TB
    subgraph "**时间戳关系**"
        direction LR
        
        Recovery["**recovery_timestamp**<br/>恢复起点"]
        Stable["**stable_timestamp**<br/>稳定点"]
        Checkpoint["**checkpoint_timestamp**<br/>检查点时间"]
        Current["**current**<br/>当前时间"]
    end
    
    Recovery --> Checkpoint
    Checkpoint --> Stable
    Stable --> Current
    
    style Recovery fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Checkpoint fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Stable fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Current fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

## 6. 崩溃恢复

### 6.1 恢复流程概览

```mermaid
graph TB
    subgraph "**崩溃恢复流程**"
        direction TB
        
        Start["**启动**"]
        
        subgraph "**WiredTiger 恢复**"
            WTRecover["**1. WT 恢复**<br/>重放 WAL"]
            RTS["**2. Rollback-to-Stable**<br/>回滚未提交"]
        end
        
        subgraph "**Catalog 恢复**"
            Reconcile["**3. 目录调和**<br/>ident 同步"]
            IndexRecover["**4. 索引恢复**<br/>处理未完成构建"]
        end
        
        subgraph "**复制恢复**"
            OplogRecover["**5. Oplog 恢复**<br/>截断空洞"]
            ReplRecover["**6. 重放 Oplog**<br/>应用未持久化操作"]
        end
        
        Ready["**就绪**"]
    end
    
    Start --> WTRecover --> RTS --> Reconcile --> IndexRecover --> OplogRecover --> ReplRecover --> Ready
    
    style Start fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style WTRecover fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style RTS fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Reconcile fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style IndexRecover fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style OplogRecover fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style ReplRecover fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Ready fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
```

### 6.2 WiredTiger 恢复

```mermaid
sequenceDiagram
    participant WT as **WiredTiger**
    participant Log as **WAL 日志**
    participant Data as **数据文件**
    
    rect rgb(232, 245, 233)
        Note over WT,Data: 1. 打开检查点
        WT->>Data: 读取最后检查点
        WT->>WT: 恢复到检查点状态
    end
    
    rect rgb(227, 242, 253)
        Note over WT,Data: 2. 重放日志
        WT->>Log: 读取检查点后的日志
        loop 每条日志记录
            WT->>WT: 应用日志记录
        end
    end
    
    rect rgb(255, 243, 224)
        Note over WT,Data: 3. 回滚未提交
        WT->>WT: rollback_to_stable
        WT->>Data: 清理未提交数据
    end
```

### 6.3 Rollback-to-Stable (RTS)

```mermaid
graph TB
    subgraph "**Rollback-to-Stable 过程**"
        direction TB
        
        Stop["**停止用户操作**"]
        Kill["**终止游标**"]
        Clear["**清理内存状态**"]
        RTS["**执行 RTS**<br/>回滚到 stable_timestamp"]
        Rebuild["**重建目录**"]
        Resume["**恢复操作**"]
    end
    
    Stop --> Kill --> Clear --> RTS --> Rebuild --> Resume
    
    style Stop fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Kill fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Clear fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style RTS fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Rebuild fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Resume fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
```

## 7. Oplog 截断

### 7.1 oplogTruncateAfterPoint

用于跟踪 oplog 空洞，确保恢复时的一致性：

```mermaid
graph TB
    subgraph "**Oplog 截断点管理**"
        direction TB
        
        Write["**写入时**<br/>设置截断点"]
        Persist["**持久化后**<br/>清除截断点"]
        
        subgraph "**崩溃恢复**"
            Check["**检查截断点**"]
            Truncate["**截断之后的 oplog**"]
        end
    end
    
    Write --> Persist
    Write --> Check
    Check -->|"存在截断点"| Truncate
    
    style Write fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Persist fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Check fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Truncate fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

### 7.2 截断策略

| 场景 | 操作 |
|------|------|
| **正常关闭** | 清除截断点 |
| **异常崩溃** | 截断截断点之后的所有条目 |

## 8. 复制恢复

### 8.1 复制恢复流程

```mermaid
sequenceDiagram
    participant Node as **节点**
    participant Oplog as **Oplog**
    participant Storage as **存储引擎**
    
    rect rgb(232, 245, 233)
        Note over Node,Storage: 确定恢复起点
        Node->>Storage: 获取 recovery_timestamp
        Node->>Oplog: 获取 oplogTruncateAfterPoint
    end
    
    rect rgb(227, 242, 253)
        Note over Node,Storage: 处理 oplog 空洞
        alt 存在截断点
            Node->>Oplog: 截断空洞
        end
    end
    
    rect rgb(255, 243, 224)
        Note over Node,Storage: 重放 oplog
        Node->>Oplog: 读取 recovery_ts 之后的条目
        loop 每条 oplog
            Node->>Storage: 应用操作
        end
    end
```

## 9. Repair 模式

### 9.1 修复流程

```mermaid
graph TB
    subgraph "**数据库修复流程**"
        direction TB
        
        Start["**启动修复**<br/>--repair"]
        
        subgraph "**WiredTiger 修复**"
            WTInit["**初始化 WT**"]
            Salvage["**Salvage 元数据**"]
        end
        
        subgraph "**Catalog 修复**"
            MdbCatalog["**修复 _mdb_catalog**"]
            Orphan["**恢复孤立集合**"]
        end
        
        subgraph "**数据验证**"
            Verify["**验证数据文件**"]
            Rebuild["**重建索引**"]
        end
        
        Done["**修复完成**"]
    end
    
    Start --> WTInit --> Salvage --> MdbCatalog --> Orphan --> Verify --> Rebuild --> Done
    
    style Start fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style WTInit fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Salvage fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style MdbCatalog fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Orphan fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Verify fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Rebuild fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Done fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
```

### 9.2 可修复的问题

| 问题类型 | 修复方式 |
|----------|----------|
| 损坏的 WT 数据文件 | Salvage 恢复 |
| 缺失的数据文件 | 创建空表 |
| 索引不一致 | 重建索引 |
| 孤立的 ident | 恢复到 orphan 集合 |
| 损坏的元数据 | Salvage 元数据 |

## 10. 一致性标记

### 10.1 ReplicationConsistencyMarkers

```mermaid
graph TB
    subgraph "**一致性标记**"
        direction TB
        
        Markers["**ReplicationConsistencyMarkers**"]
        
        subgraph "**标记类型**"
            MinValid["**minValid**<br/>最小有效时间"]
            AppliedThrough["**appliedThrough**<br/>应用进度"]
            TruncatePoint["**oplogTruncateAfterPoint**<br/>截断点"]
            InitialData["**initialDataTimestamp**<br/>初始数据时间"]
        end
    end
    
    Markers --> MinValid
    Markers --> AppliedThrough
    Markers --> TruncatePoint
    Markers --> InitialData
    
    style Markers fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style MinValid fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style AppliedThrough fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style TruncatePoint fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style InitialData fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

## 11. JournalFlusher

### 11.1 日志刷新线程

```mermaid
sequenceDiagram
    participant JF as **JournalFlusher**
    participant WT as **WiredTiger**
    participant Disk as **磁盘**
    
    loop 每 100ms 或按需
        rect rgb(232, 245, 233)
            JF->>WT: 请求刷新日志
            WT->>Disk: fsync 日志
            Disk-->>WT: 完成
            WT-->>JF: 刷新完成
        end
        
        rect rgb(227, 242, 253)
            JF->>JF: 唤醒等待线程
        end
    end
```

### 11.2 日志持久性保证

| Write Concern | 日志刷新 |
|---------------|----------|
| `j: false` | 不等待 |
| `j: true` | 等待刷新完成 |

## 12. 源码位置

| 模块 | 路径 |
|------|------|
| 日志刷新 | `src/mongo/db/storage/control/journal_flusher.cpp` |
| 复制恢复 | `src/mongo/db/repl/replication_recovery.cpp` |
| 一致性标记 | `src/mongo/db/repl/replication_consistency_markers_impl.cpp` |
| 启动恢复 | `src/mongo/db/startup_recovery.cpp` |
| WiredTiger 日志 | `src/third_party/wiredtiger/src/log/` |

## 13. 相关文档

- [架构总览](./01-architecture-overview.md)
- [存储引擎](./03-storage-engine.md)
- [复制系统](./04-replication.md)
- [事务系统](./07-transaction-system.md)
- [高可用方案](./09-high-availability.md)


