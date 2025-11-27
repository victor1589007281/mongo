# MongoDB 存储引擎详解

## 1. 概述

MongoDB 使用 **WiredTiger** 作为默认存储引擎。WiredTiger 是一个高性能、支持 MVCC 的存储引擎，提供文档级并发控制、压缩、检查点和日志等功能。

## 2. 存储引擎架构

```mermaid
graph TB
    subgraph "**MongoDB 存储引擎架构**"
        direction TB
        
        subgraph "**Storage API Layer**"
            SE["**StorageEngine**<br/>存储引擎接口"]
            RS["**RecordStore**<br/>记录存储"]
            SDI["**SortedDataInterface**<br/>索引接口"]
            RU["**RecoveryUnit**<br/>恢复单元"]
        end
        
        subgraph "**WiredTiger Layer**"
            KVE["**WiredTigerKVEngine**<br/>KV引擎实现"]
            WRS["**WiredTigerRecordStore**<br/>记录存储实现"]
            WI["**WiredTigerIndex**<br/>索引实现"]
            WRU["**WiredTigerRecoveryUnit**<br/>恢复单元实现"]
        end
        
        subgraph "**WiredTiger Native**"
            WTC["**WT_CONNECTION**<br/>连接"]
            WTS["**WT_SESSION**<br/>会话"]
            WTT["**WT_TABLE**<br/>表"]
            WTI["**WT_ITEM**<br/>数据项"]
        end
    end
    
    SE --> KVE
    RS --> WRS
    SDI --> WI
    RU --> WRU
    
    KVE --> WTC
    WRS --> WTS
    WI --> WTS
    WRU --> WTS
    WTS --> WTT
    WTT --> WTI
    
    style SE fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style RS fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style SDI fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style RU fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style KVE fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style WRS fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style WI fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style WRU fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style WTC fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style WTS fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style WTT fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style WTI fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

## 3. 存储引擎 API

### 3.1 核心接口

| 接口 | 职责 |
|------|------|
| `StorageEngine` | 存储引擎主接口 |
| `RecordStore` | 集合数据存储 |
| `SortedDataInterface` | 有序索引接口 |
| `RecoveryUnit` | 事务恢复单元 |
| `KVEngine` | KV 存储引擎接口 |

### 3.2 RecordStore 接口

```mermaid
classDiagram
    class RecordStore {
        +insertRecord(opCtx, data)
        +updateRecord(opCtx, id, data)
        +deleteRecord(opCtx, id)
        +dataFor(opCtx, id)
        +getCursor(opCtx)
        +truncate(opCtx)
    }
    
    class WiredTigerRecordStore {
        -uri: string
        -tableId: uint64
        +insertRecord(opCtx, data)
        +updateRecord(opCtx, id, data)
        +deleteRecord(opCtx, id)
    }
    
    RecordStore <|-- WiredTigerRecordStore
```

### 3.3 RecoveryUnit 接口

RecoveryUnit 提供事务语义，确保原子性和隔离性：

```mermaid
sequenceDiagram
    participant OP as **Operation**
    participant RU as **RecoveryUnit**
    participant WT as **WiredTiger**
    
    rect rgb(232, 245, 233)
        Note over OP,WT: 事务开始
        OP->>RU: beginUnitOfWork()
        RU->>WT: begin_transaction()
    end
    
    rect rgb(227, 242, 253)
        Note over OP,WT: 执行操作
        OP->>RU: 读写操作
        RU->>WT: cursor operations
    end
    
    rect rgb(255, 243, 224)
        Note over OP,WT: 事务提交或回滚
        alt 成功
            OP->>RU: commitUnitOfWork()
            RU->>WT: commit_transaction()
        else 失败
            OP->>RU: abortUnitOfWork()
            RU->>WT: rollback_transaction()
        end
    end
```

## 4. WiredTiger 存储引擎

### 4.1 核心特性

| 特性 | 描述 |
|------|------|
| **MVCC** | 多版本并发控制 |
| **压缩** | Snappy、zlib、zstd 压缩支持 |
| **检查点** | 定期持久化数据 |
| **日志** | WAL 日志保证持久性 |
| **缓存** | 内部缓存管理 |

### 4.2 数据组织

```mermaid
graph TB
    subgraph "**WiredTiger 数据组织**"
        direction TB
        
        subgraph "**内存结构**"
            Cache["**Cache**<br/>缓存"]
            BTM["**B-Tree (内存)**<br/>索引结构"]
            PageM["**Pages (内存)**<br/>数据页"]
        end
        
        subgraph "**磁盘结构**"
            DataFile["**collection-xxx.wt**<br/>数据文件"]
            IndexFile["**index-xxx.wt**<br/>索引文件"]
            Journal["**WiredTigerLog.xxx**<br/>日志文件"]
            Checkpoint["**WiredTiger.wt**<br/>检查点元数据"]
        end
    end
    
    Cache --> BTM
    BTM --> PageM
    PageM --> DataFile
    BTM --> IndexFile
    PageM --> Journal
    Cache --> Checkpoint
    
    style Cache fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style BTM fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style PageM fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style DataFile fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style IndexFile fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Journal fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Checkpoint fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

### 4.3 Ident（标识符）

每个集合和索引都有一个唯一的 ident 标识符：

| 类型 | 格式 | 示例 |
|------|------|------|
| 集合 | `collection-<UUID>` | `collection-d3575067-0cd9-4239-a9e8-f6af884fc6fe` |
| 索引 | `index-<UUID>` | `index-a22eca47-c9e1-4df4-a043-d10e4cd45b40` |

## 5. MVCC 实现

### 5.1 多版本并发控制原理

```mermaid
graph TB
    subgraph "**MVCC 版本链**"
        direction LR
        
        V1["**Version 1**<br/>ts=100<br/>value=A"]
        V2["**Version 2**<br/>ts=200<br/>value=B"]
        V3["**Version 3**<br/>ts=300<br/>value=C"]
        Current["**Current**<br/>ts=400<br/>value=D"]
    end
    
    V1 --> V2 --> V3 --> Current
    
    style V1 fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style V2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style V3 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Current fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

### 5.2 快照读取

```mermaid
sequenceDiagram
    participant T1 as **事务 T1**
    participant T2 as **事务 T2**
    participant WT as **WiredTiger**
    
    Note over T1,WT: T1 开始于 ts=250
    T1->>WT: begin_transaction(read_timestamp=250)
    
    Note over T2,WT: T2 写入新版本
    T2->>WT: write(value=D, commit_ts=300)
    T2->>WT: commit_transaction()
    
    Note over T1,WT: T1 读取，看到 ts<=250 的版本
    T1->>WT: read(key)
    WT-->>T1: 返回 value=B (ts=200)
```

### 5.3 时间戳类型

| 时间戳 | 描述 |
|------|------|
| `read_timestamp` | 快照读取时间点 |
| `commit_timestamp` | 事务提交时间戳 |
| `stable_timestamp` | 稳定时间戳，检查点基准 |
| `oldest_timestamp` | 最老时间戳，可回收版本 |

## 6. 检查点机制

### 6.1 检查点流程

```mermaid
sequenceDiagram
    participant App as **应用**
    participant WT as **WiredTiger**
    participant Disk as **磁盘**
    
    rect rgb(232, 245, 233)
        Note over App,Disk: 正常写入
        App->>WT: 写操作
        WT->>WT: 更新内存页
        WT->>Disk: WAL 日志
    end
    
    rect rgb(227, 242, 253)
        Note over App,Disk: 检查点触发 (每60秒或日志达到2GB)
        WT->>WT: 获取 stable_timestamp
        WT->>WT: 刷新脏页到磁盘
        WT->>Disk: 写入数据文件
        WT->>Disk: 更新检查点元数据
    end
    
    rect rgb(255, 243, 224)
        Note over App,Disk: 检查点完成
        WT->>WT: 更新 checkpoint_timestamp
        WT->>Disk: 同步完成
    end
```

### 6.2 检查点配置

| 参数 | 默认值 | 描述 |
|------|--------|------|
| `syncPeriodSecs` | 60 | 检查点间隔（秒） |
| `checkpoint_wait` | 0 | 等待时间 |

## 7. 日志（Journaling）

### 7.1 WAL 日志结构

```mermaid
graph TB
    subgraph "**WiredTiger 日志记录**"
        direction TB
        
        LogRecord["**日志记录**"]
        
        subgraph "**记录内容**"
            LSN["**LSN**<br/>日志序列号"]
            TxnId["**txnid**<br/>事务ID"]
            Type["**type**<br/>记录类型"]
            Ops["**ops**<br/>操作列表"]
        end
        
        subgraph "**操作详情**"
            OpType["**optype**<br/>row_put/row_remove"]
            FileId["**fileid**<br/>表ID"]
            Key["**key**<br/>键"]
            Value["**value**<br/>值"]
        end
    end
    
    LogRecord --> LSN
    LogRecord --> TxnId
    LogRecord --> Type
    LogRecord --> Ops
    Ops --> OpType
    Ops --> FileId
    Ops --> Key
    Ops --> Value
    
    style LogRecord fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style LSN fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style TxnId fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Type fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Ops fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style OpType fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style FileId fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Key fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Value fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

### 7.2 日志示例

```json
{
  "lsn": [1, 57984],
  "hdr_flags": "compressed",
  "rec_len": 384,
  "type": "commit",
  "txnid": 118,
  "ops": [
    {
      "optype": "row_put",
      "fileid": 14,
      "key-hex": "e85eea7440ffffdfc2",
      "value-bson": {
        "ns": "test.coll",
        "op": "i",
        "ts": "Timestamp(1592423489, 2)"
      }
    }
  ]
}
```

### 7.3 日志持久化

| 配置 | 描述 |
|------|------|
| `journal.enabled` | 启用日志 |
| `journal.commitIntervalMs` | 日志提交间隔（默认100ms） |

## 8. 缓存管理

### 8.1 缓存压力监控

```mermaid
graph TB
    subgraph "**缓存压力处理**"
        direction TB
        
        Monitor["**CachePressureMonitor**<br/>缓存压力监控"]
        
        subgraph "**压力级别**"
            Low["**Low**<br/>cache < target<br/>无驱逐"]
            Medium["**Medium**<br/>target <= cache < trigger<br/>后台驱逐"]
            High["**High**<br/>cache >= trigger<br/>阻塞应用线程"]
        end
        
        Action["**PeriodicThreadToRollback**<br/>回滚长事务"]
    end
    
    Monitor --> Low
    Monitor --> Medium
    Monitor --> High
    High --> Action
    
    style Monitor fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Low fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Medium fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style High fill:#FFCDD2,stroke:#C62828,stroke-width:2px
    style Action fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

### 8.2 缓存配置

| 参数 | 描述 |
|------|------|
| `cacheSizeGB` | 缓存大小 |
| `eviction_target` | 驱逐目标 |
| `eviction_trigger` | 驱逐触发点 |
| `eviction_dirty_target` | 脏页驱逐目标 |

## 9. 压缩支持

### 9.1 压缩算法

| 算法 | 压缩比 | 速度 | 适用场景 |
|------|--------|------|----------|
| **snappy** | 中等 | 最快 | 默认选择 |
| **zlib** | 最高 | 较慢 | 归档数据 |
| **zstd** | 高 | 快 | 均衡选择 |

### 9.2 配置示例

```javascript
db.createCollection("myCollection", {
  storageEngine: {
    wiredTiger: {
      configString: "block_compressor=zstd"
    }
  }
});
```

## 10. 文件结构

### 10.1 数据目录结构

```
dbpath/
├── WiredTiger              # 版本文件
├── WiredTiger.lock         # 锁文件
├── WiredTiger.turtle       # 元数据
├── WiredTiger.wt           # 表元数据
├── _mdb_catalog.wt         # MongoDB 目录
├── sizeStorer.wt           # 大小信息
├── collection-*.wt         # 集合数据
├── index-*.wt              # 索引数据
└── journal/
    └── WiredTigerLog.*     # 日志文件
```

### 10.2 文件类型

| 文件 | 描述 |
|------|------|
| `*.wt` | WiredTiger 数据/索引文件 |
| `WiredTigerLog.*` | WAL 日志文件 |
| `_mdb_catalog.wt` | MongoDB 元数据目录 |
| `sizeStorer.wt` | 集合大小信息 |

## 11. WriteUnitOfWork

### 11.1 写操作事务

```mermaid
sequenceDiagram
    participant Op as **Operation**
    participant WUOW as **WriteUnitOfWork**
    participant RU as **RecoveryUnit**
    participant WT as **WiredTiger**
    
    rect rgb(232, 245, 233)
        Note over Op,WT: 开始事务
        Op->>WUOW: 创建 WriteUnitOfWork
        WUOW->>RU: beginUnitOfWork()
    end
    
    rect rgb(227, 242, 253)
        Note over Op,WT: 执行写操作
        Op->>WUOW: 执行写入
        WUOW->>RU: 写入数据
        RU->>WT: cursor.insert/update/remove
    end
    
    rect rgb(255, 243, 224)
        Note over Op,WT: 提交事务
        Op->>WUOW: commit()
        WUOW->>RU: commitUnitOfWork()
        RU->>WT: commit_transaction()
    end
```

### 11.2 事务语义

- **原子性**：所有写操作要么全部成功，要么全部回滚
- **隔离性**：事务中的写操作对其他事务不可见，直到提交
- **持久性**：提交后通过日志保证持久性

## 12. 源码位置

| 模块 | 路径 |
|------|------|
| 存储引擎接口 | `src/mongo/db/storage/` |
| WiredTiger 集成 | `src/mongo/db/storage/wiredtiger/` |
| WiredTiger 源码 | `src/third_party/wiredtiger/` |

## 13. 相关文档

- [架构总览](./01-architecture-overview.md)
- [模块详解](./02-modules-detail.md)
- [复制系统](./04-replication.md)
- [事务系统](./07-transaction-system.md)
- [日志与恢复](./08-logging-recovery.md)


