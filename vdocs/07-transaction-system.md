# MongoDB 事务系统与 MVCC 详解

## 1. 概述

MongoDB 从 4.0 版本开始支持**多文档事务**，提供 ACID 事务保证。事务系统基于 WiredTiger 存储引擎的 MVCC（多版本并发控制）机制实现。

## 2. 事务架构

```mermaid
graph TB
    subgraph "**事务系统架构**"
        direction TB
        
        subgraph "**应用层**"
            Client["**Client**<br/>客户端"]
            Session["**Session**<br/>会话"]
        end
        
        subgraph "**事务管理层**"
            TP["**TransactionParticipant**<br/>事务参与者"]
            TR["**TransactionRouter**<br/>事务路由(分片)"]
            TC["**TransactionCoordinator**<br/>事务协调器(分片)"]
        end
        
        subgraph "**存储层**"
            RU["**RecoveryUnit**<br/>恢复单元"]
            WUOW["**WriteUnitOfWork**<br/>写操作单元"]
            WT["**WiredTiger**<br/>存储引擎"]
        end
    end
    
    Client --> Session
    Session --> TP
    TP --> TR
    TR --> TC
    TP --> RU
    RU --> WUOW
    WUOW --> WT
    
    style Client fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Session fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style TP fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style TR fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style TC fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style RU fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style WUOW fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style WT fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

## 3. MVCC 实现

### 3.1 多版本数据结构

```mermaid
graph TB
    subgraph "**MVCC 版本链**"
        direction LR
        
        Doc["**Document**<br/>_id: 1"]
        
        V1["**Version 1**<br/>ts: T100<br/>value: A<br/>status: committed"]
        V2["**Version 2**<br/>ts: T200<br/>value: B<br/>status: committed"]
        V3["**Version 3**<br/>ts: T300<br/>value: C<br/>status: prepared"]
        V4["**Version 4**<br/>ts: T400<br/>value: D<br/>status: uncommitted"]
    end
    
    Doc --> V4 --> V3 --> V2 --> V1
    
    style Doc fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style V1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style V2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style V3 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style V4 fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

### 3.2 快照隔离

```mermaid
sequenceDiagram
    participant T1 as **事务 T1**
    participant T2 as **事务 T2**
    participant WT as **WiredTiger**
    
    rect rgb(232, 245, 233)
        Note over T1,WT: T1 开始，快照时间 ts=200
        T1->>WT: begin(read_timestamp=200)
    end
    
    rect rgb(227, 242, 253)
        Note over T1,WT: T2 修改数据
        T2->>WT: begin
        T2->>WT: update(doc, value=C)
        T2->>WT: commit(commit_timestamp=250)
    end
    
    rect rgb(255, 243, 224)
        Note over T1,WT: T1 读取，看不到 T2 的修改
        T1->>WT: read(doc)
        WT-->>T1: value=B (ts=200 版本)
    end
```

### 3.3 时间戳类型

| 时间戳 | 描述 | 用途 |
|--------|------|------|
| `read_timestamp` | 读取时间戳 | 定义快照可见性 |
| `commit_timestamp` | 提交时间戳 | 写入版本标记 |
| `prepare_timestamp` | 准备时间戳 | 两阶段提交 |
| `durable_timestamp` | 持久化时间戳 | 确保持久性 |

## 4. 事务生命周期

### 4.1 单副本集事务

```mermaid
stateDiagram-v2
    [*] --> None: 初始状态
    None --> InProgress: startTransaction
    InProgress --> InProgress: 执行操作
    InProgress --> Committed: commitTransaction
    InProgress --> Aborted: abortTransaction
    InProgress --> Aborted: 超时/错误
    Committed --> [*]
    Aborted --> [*]
```

### 4.2 事务流程

```mermaid
sequenceDiagram
    participant C as **Client**
    participant S as **Session**
    participant TP as **TransactionParticipant**
    participant RU as **RecoveryUnit**
    participant WT as **WiredTiger**
    
    rect rgb(232, 245, 233)
        Note over C,WT: 1. 开始事务
        C->>S: startTransaction
        S->>TP: beginTransaction
        TP->>RU: beginUnitOfWork
        RU->>WT: begin_transaction
    end
    
    rect rgb(227, 242, 253)
        Note over C,WT: 2. 执行操作
        loop 多个操作
            C->>S: insert/update/delete
            S->>TP: 执行操作
            TP->>RU: 写入数据
            RU->>WT: cursor.insert/update
        end
    end
    
    rect rgb(255, 243, 224)
        Note over C,WT: 3. 提交事务
        C->>S: commitTransaction
        S->>TP: commitTransaction
        TP->>TP: 写入 applyOps oplog
        TP->>RU: commitUnitOfWork
        RU->>WT: commit_transaction
    end
```

## 5. TransactionParticipant

### 5.1 核心职责

```mermaid
graph TB
    subgraph "**TransactionParticipant 职责**"
        direction TB
        
        TP["**TransactionParticipant**"]
        
        subgraph "**状态管理**"
            State["**txnState**<br/>事务状态"]
            Ops["**transactionOperations**<br/>操作列表"]
            Resources["**txnResources**<br/>事务资源"]
        end
        
        subgraph "**操作**"
            Begin["**beginTransaction**"]
            Add["**addTransactionOperation**"]
            Commit["**commitTransaction**"]
            Abort["**abortTransaction**"]
        end
    end
    
    TP --> State
    TP --> Ops
    TP --> Resources
    TP --> Begin
    TP --> Add
    TP --> Commit
    TP --> Abort
    
    style TP fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style State fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Ops fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Resources fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Begin fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Add fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Commit fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Abort fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

### 5.2 事务状态

| 状态 | 描述 |
|------|------|
| `kNone` | 无事务 |
| `kInProgress` | 事务进行中 |
| `kPrepared` | 已准备（两阶段提交） |
| `kCommitted` | 已提交 |
| `kAbortedWithoutPrepare` | 未准备即中止 |
| `kAbortedWithPrepare` | 准备后中止 |

## 6. 跨分片事务

### 6.1 两阶段提交

```mermaid
sequenceDiagram
    participant C as **Client**
    participant R as **Router**
    participant TC as **Coordinator**
    participant S1 as **Shard 1**
    participant S2 as **Shard 2**
    
    rect rgb(232, 245, 233)
        Note over C,S2: Phase 1 - Prepare
        C->>R: commitTransaction
        R->>TC: coordinateCommit
        TC->>S1: prepareTransaction
        TC->>S2: prepareTransaction
        S1-->>TC: prepared (ts)
        S2-->>TC: prepared (ts)
    end
    
    rect rgb(227, 242, 253)
        Note over C,S2: 记录决定
        TC->>TC: 写入 commit 决定
    end
    
    rect rgb(255, 243, 224)
        Note over C,S2: Phase 2 - Commit
        TC->>S1: commitTransaction(commitTs)
        TC->>S2: commitTransaction(commitTs)
        S1-->>TC: committed
        S2-->>TC: committed
        TC-->>R: success
        R-->>C: success
    end
```

### 6.2 TransactionCoordinator 状态机

```mermaid
stateDiagram-v2
    [*] --> init
    init --> writingParticipantList: 开始协调
    writingParticipantList --> waitingForVotes: 写入参与者列表
    waitingForVotes --> waitingForDecisionAck: 所有参与者 prepare
    waitingForVotes --> waitingForDecisionAck: 有参与者 abort
    waitingForDecisionAck --> deletingCoordinatorDoc: 收到所有确认
    deletingCoordinatorDoc --> [*]: 清理完成
```

## 7. Prepared 事务

### 7.1 准备阶段

```mermaid
sequenceDiagram
    participant TC as **Coordinator**
    participant TP as **TransactionParticipant**
    participant RU as **RecoveryUnit**
    participant WT as **WiredTiger**
    
    rect rgb(232, 245, 233)
        Note over TC,WT: Prepare 过程
        TC->>TP: prepareTransaction
        TP->>TP: 保留 oplog slot
        TP->>RU: setPrepareTimestamp
        RU->>WT: prepare()
        TP->>TP: 写入 prepare oplog
        TP->>TP: 释放 RSTL (保持全局锁)
        TP-->>TC: prepareTimestamp
    end
```

### 7.2 Prepare Conflict

当读取遇到 prepared 事务修改的数据时：

```mermaid
graph TB
    subgraph "**Prepare Conflict 处理**"
        direction TB
        
        Read["**读操作**"]
        
        Check["**检查版本状态**"]
        
        subgraph "**处理策略**"
            Local["**local/available**<br/>读取旧版本"]
            Snapshot["**snapshot/linearizable**<br/>等待事务完成"]
        end
        
        Result["**返回结果**"]
    end
    
    Read --> Check
    Check -->|"prepared version"| Local
    Check -->|"prepared version"| Snapshot
    Local --> Result
    Snapshot --> Result
    
    style Read fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Check fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Local fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Snapshot fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Result fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

## 8. 事务隔离级别

### 8.1 Read Concern 与事务

| Read Concern | 描述 | 事务支持 |
|--------------|------|----------|
| `local` | 本地数据 | ✓ |
| `majority` | 多数确认 | ✓ |
| `snapshot` | 快照隔离 | ✓ |
| `linearizable` | 线性一致 | ✗ |

### 8.2 Snapshot 隔离

```mermaid
graph TB
    subgraph "**Snapshot 隔离级别**"
        direction TB
        
        TxnStart["**事务开始**<br/>获取快照"]
        
        subgraph "**可见性规则**"
            Committed["**已提交写入**<br/>ts <= snapshot_ts"]
            OwnWrites["**自己的写入**<br/>始终可见"]
            Others["**其他未提交**<br/>不可见"]
        end
        
        TxnEnd["**事务结束**"]
    end
    
    TxnStart --> Committed
    TxnStart --> OwnWrites
    TxnStart --> Others
    Committed --> TxnEnd
    OwnWrites --> TxnEnd
    Others --> TxnEnd
    
    style TxnStart fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Committed fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style OwnWrites fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Others fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style TxnEnd fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

## 9. Write Conflict

### 9.1 冲突检测

```mermaid
sequenceDiagram
    participant T1 as **事务 T1**
    participant T2 as **事务 T2**
    participant WT as **WiredTiger**
    
    rect rgb(232, 245, 233)
        Note over T1,WT: T1 和 T2 并发修改同一文档
        T1->>WT: begin
        T2->>WT: begin
        T1->>WT: update(doc, value=A)
        T2->>WT: update(doc, value=B)
    end
    
    rect rgb(255, 200, 200)
        Note over T1,WT: 冲突检测
        T1->>WT: commit
        WT-->>T1: success
        T2->>WT: commit
        WT-->>T2: WriteConflict!
    end
    
    rect rgb(227, 242, 253)
        Note over T1,WT: 重试
        T2->>WT: 重新开始事务
        T2->>WT: update(doc, value=B)
        T2->>WT: commit
        WT-->>T2: success
    end
```

### 9.2 WriteConflictRetry

```cpp
// 写冲突重试模式
writeConflictRetry(opCtx, "operation", nss, [&] {
    WriteUnitOfWork wuow(opCtx);
    // 执行写操作
    wuow.commit();
});
```

## 10. 事务限制

### 10.1 资源限制

| 限制 | 默认值 | 描述 |
|------|--------|------|
| `transactionLifetimeLimitSeconds` | 60 | 事务超时时间 |
| `maxTransactionLockRequestTimeoutMillis` | 5 | 锁等待超时 |
| oplog 大小 | 16MB | 单个 applyOps 限制 |

### 10.2 操作限制

| 限制 | 描述 |
|------|------|
| 不支持创建/删除集合 | DDL 操作不允许 |
| 不支持创建索引 | 索引操作不允许 |
| 游标在事务内有效 | 不能跨事务使用游标 |

## 11. 事务表

### 11.1 config.transactions

```javascript
// 事务记录示例
{
  "_id": {
    "id": UUID("..."),
    "uid": BinData(...)
  },
  "txnNum": NumberLong(1),
  "stmtId": 0,
  "lastWriteOpTime": {
    "ts": Timestamp(1234567890, 1),
    "t": NumberLong(1)
  },
  "lastWriteDate": ISODate("..."),
  "state": "prepared"
}
```

### 11.2 事务恢复

```mermaid
graph TB
    subgraph "**事务恢复流程**"
        direction TB
        
        Startup["**节点启动**"]
        
        Load["**加载 config.transactions**"]
        
        subgraph "**恢复操作**"
            InProgress["**未完成事务**<br/>中止"]
            Prepared["**Prepared 事务**<br/>保持状态"]
        end
        
        Ready["**就绪**"]
    end
    
    Startup --> Load
    Load --> InProgress
    Load --> Prepared
    InProgress --> Ready
    Prepared --> Ready
    
    style Startup fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Load fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style InProgress fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Prepared fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Ready fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
```

## 12. 事务使用示例

### 12.1 基本事务

```javascript
const session = client.startSession();
session.startTransaction({
  readConcern: { level: "snapshot" },
  writeConcern: { w: "majority" }
});

try {
  // 执行操作
  db.accounts.updateOne(
    { _id: "A" },
    { $inc: { balance: -100 } },
    { session }
  );
  
  db.accounts.updateOne(
    { _id: "B" },
    { $inc: { balance: 100 } },
    { session }
  );
  
  // 提交事务
  session.commitTransaction();
} catch (error) {
  // 中止事务
  session.abortTransaction();
  throw error;
} finally {
  session.endSession();
}
```

## 13. 源码位置

| 模块 | 路径 |
|------|------|
| TransactionParticipant | `src/mongo/db/transaction/transaction_participant.cpp` |
| TransactionRouter | `src/mongo/s/transaction_router.cpp` |
| TransactionCoordinator | `src/mongo/db/s/transaction_coordinator.cpp` |
| RecoveryUnit | `src/mongo/db/storage/recovery_unit.cpp` |
| WriteUnitOfWork | `src/mongo/db/storage/write_unit_of_work.cpp` |

## 14. 相关文档

- [架构总览](./01-architecture-overview.md)
- [存储引擎](./03-storage-engine.md)
- [复制系统](./04-replication.md)
- [分片系统](./05-sharding.md)
- [日志与恢复](./08-logging-recovery.md)


