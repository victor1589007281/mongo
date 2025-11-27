# MongoDB 复制系统详解

## 1. 概述

MongoDB 的复制系统通过**副本集（Replica Set）**实现数据冗余和高可用性。副本集是一组维护相同数据集的 mongod 进程，包含一个主节点（Primary）和多个从节点（Secondary）。

## 2. 副本集架构

```mermaid
graph TB
    subgraph "**副本集架构**"
        direction TB
        
        Client["**客户端**"]
        
        subgraph "**Replica Set**"
            Primary["**Primary**<br/>主节点<br/>处理所有写操作"]
            Secondary1["**Secondary 1**<br/>从节点<br/>复制主节点数据"]
            Secondary2["**Secondary 2**<br/>从节点<br/>复制主节点数据"]
            Arbiter["**Arbiter**<br/>仲裁节点<br/>仅参与选举"]
        end
    end
    
    Client -->|"写操作"| Primary
    Client -.->|"读操作"| Secondary1
    Client -.->|"读操作"| Secondary2
    
    Primary -->|"复制"| Secondary1
    Primary -->|"复制"| Secondary2
    
    Primary <-->|"心跳"| Secondary1
    Primary <-->|"心跳"| Secondary2
    Primary <-->|"心跳"| Arbiter
    Secondary1 <-->|"心跳"| Secondary2
    
    style Client fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Primary fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Secondary1 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Secondary2 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Arbiter fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

## 3. Oplog（操作日志）

### 3.1 Oplog 结构

Oplog 是一个特殊的 capped collection（`local.oplog.rs`），记录所有修改数据库的操作。

```mermaid
graph TB
    subgraph "**Oplog 结构**"
        direction TB
        
        OplogEntry["**Oplog Entry**"]
        
        subgraph "**核心字段**"
            TS["**ts**<br/>时间戳"]
            T["**t**<br/>任期"]
            H["**h**<br/>哈希"]
            V["**v**<br/>版本"]
            OP["**op**<br/>操作类型"]
            NS["**ns**<br/>命名空间"]
            O["**o**<br/>操作对象"]
            O2["**o2**<br/>查询条件"]
        end
    end
    
    OplogEntry --> TS
    OplogEntry --> T
    OplogEntry --> H
    OplogEntry --> V
    OplogEntry --> OP
    OplogEntry --> NS
    OplogEntry --> O
    OplogEntry --> O2
    
    style OplogEntry fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style TS fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style T fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style H fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style V fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style OP fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style NS fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style O fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style O2 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

### 3.2 操作类型

| 类型 | 描述 |
|------|------|
| `i` | 插入（insert） |
| `u` | 更新（update） |
| `d` | 删除（delete） |
| `c` | 命令（command） |
| `n` | 无操作（noop） |

### 3.3 Oplog 示例

```json
{
  "ts": Timestamp(1592423489, 2),
  "t": NumberLong(1),
  "h": NumberLong("-6781390749528693025"),
  "v": 2,
  "op": "i",
  "ns": "test.users",
  "ui": UUID("179db0fc-b22c-4f04-84bd-59e9251d6dba"),
  "wall": ISODate("2020-06-17T19:51:29.157Z"),
  "o": {
    "_id": ObjectId("5eea7441d498b78b449bb28c"),
    "name": "John",
    "age": 30
  }
}
```

## 4. 复制流程

### 4.1 主要组件

```mermaid
graph TB
    subgraph "**复制系统组件**"
        direction TB
        
        subgraph "**协调器**"
            RC["**ReplicationCoordinator**<br/>复制协调器"]
            TC["**TopologyCoordinator**<br/>拓扑协调器"]
        end
        
        subgraph "**同步组件**"
            BGSync["**BackgroundSync**<br/>后台同步"]
            OF["**OplogFetcher**<br/>Oplog获取器"]
            OB["**OplogBuffer**<br/>Oplog缓冲区"]
        end
        
        subgraph "**应用组件**"
            OW["**OplogWriter**<br/>Oplog写入器"]
            OA["**OplogApplier**<br/>Oplog应用器"]
            SSF["**SyncSourceFeedback**<br/>同步源反馈"]
        end
    end
    
    RC --> TC
    RC --> BGSync
    BGSync --> OF
    OF --> OB
    OB --> OW
    OW --> OA
    OA --> SSF
    SSF --> RC
    
    style RC fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style TC fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style BGSync fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style OF fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style OB fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style OW fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style OA fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style SSF fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

### 4.2 完整复制流程

```mermaid
sequenceDiagram
    participant P as **Primary**
    participant S as **Secondary**
    participant OF as **OplogFetcher**
    participant OB as **OplogBuffer**
    participant OW as **OplogWriter**
    participant OA as **OplogApplier**
    
    rect rgb(232, 245, 233)
        Note over P,OA: 1. Oplog 获取
        S->>P: 建立 exhaust cursor
        P-->>OF: 返回 oplog 批次
        OF->>OB: 写入缓冲区
    end
    
    rect rgb(227, 242, 253)
        Note over P,OA: 2. Oplog 写入
        OB->>OW: 获取批次
        OW->>OW: 写入本地 oplog
        OW->>OW: 更新 lastWritten
        OW->>OW: 刷新日志
    end
    
    rect rgb(255, 243, 224)
        Note over P,OA: 3. Oplog 应用
        OW->>OA: 推送批次
        OA->>OA: 并行应用操作
        OA->>OA: 更新 lastApplied
    end
    
    rect rgb(252, 228, 236)
        Note over P,OA: 4. 反馈进度
        S->>P: replSetUpdatePosition
        P->>P: 更新成员进度
    end
```

## 5. 同步源选择

### 5.1 选择流程

```mermaid
graph TB
    subgraph "**同步源选择流程**"
        direction TB
        
        Start["**开始选择**"]
        
        CheckUser["**检查用户指定**<br/>replSetSyncFrom"]
        
        CheckChaining["**检查链式复制**<br/>chainingAllowed"]
        
        SelectPrimary["**选择 Primary**"]
        
        FilterNodes["**过滤节点**<br/>排除不合格节点"]
        
        SelectClosest["**选择最近节点**<br/>基于 ping 延迟"]
        
        Probe["**探测同步源**<br/>验证 oplog 可用性"]
        
        Success["**选择成功**"]
        Retry["**重试**<br/>等待1秒"]
    end
    
    Start --> CheckUser
    CheckUser -->|"有指定"| Probe
    CheckUser -->|"无指定"| CheckChaining
    CheckChaining -->|"禁用链式"| SelectPrimary
    CheckChaining -->|"允许链式"| FilterNodes
    SelectPrimary --> Probe
    FilterNodes --> SelectClosest
    SelectClosest --> Probe
    Probe -->|"成功"| Success
    Probe -->|"失败"| Retry
    Retry --> Start
    
    style Start fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style CheckUser fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style CheckChaining fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style SelectPrimary fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style FilterNodes fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style SelectClosest fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Probe fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Success fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
    style Retry fill:#FFCDD2,stroke:#C62828,stroke-width:2px
```

### 5.2 过滤条件

| 条件 | 描述 |
|------|------|
| 配置有效 | 节点在副本集配置中 |
| 节点存活 | 心跳正常 |
| Oplog 不落后 | 不超过 `maxSyncSourceLagSecs` |
| 非自己 | 不能选择自己 |
| 非仲裁节点 | 仲裁节点没有数据 |

## 6. 心跳机制

### 6.1 心跳流程

```mermaid
sequenceDiagram
    participant N1 as **Node 1**
    participant N2 as **Node 2**
    
    loop 每2秒
        rect rgb(232, 245, 233)
            N1->>N2: replSetHeartbeat
            Note right of N2: 包含：config version<br/>term, 发送者ID
            N2-->>N1: HeartbeatResponse
            Note left of N1: 包含：节点状态<br/>lastApplied, term
        end
    end
    
    Note over N1,N2: 心跳用于：<br/>1. 检测节点存活<br/>2. 传播配置变更<br/>3. 更新拓扑视图
```

### 6.2 心跳响应内容

| 字段 | 描述 |
|------|------|
| `replSetName` | 副本集名称 |
| `electionTime` | 选举时间 |
| `lastWritten` | 最后写入 OpTime |
| `lastApplied` | 最后应用 OpTime |
| `lastDurable` | 最后持久化 OpTime |
| `term` | 当前任期 |
| `state` | 节点状态 |
| `syncingTo` | 同步源 |

## 7. 选举机制

### 7.1 选举触发条件

```mermaid
graph TB
    subgraph "**选举触发条件**"
        direction TB
        
        T1["**Primary 不可用**<br/>心跳超时"]
        T2["**手动触发**<br/>replSetStepDown"]
        T3["**优先级接管**<br/>Priority Takeover"]
        T4["**追赶完成**<br/>Catchup Takeover"]
        
        Election["**开始选举**"]
    end
    
    T1 --> Election
    T2 --> Election
    T3 --> Election
    T4 --> Election
    
    style T1 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style T2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style T3 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style T4 fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Election fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

### 7.2 选举流程

```mermaid
sequenceDiagram
    participant C as **Candidate**
    participant V1 as **Voter 1**
    participant V2 as **Voter 2**
    
    rect rgb(232, 245, 233)
        Note over C,V2: Dry Run（可选）
        C->>V1: requestVotes (dry run)
        C->>V2: requestVotes (dry run)
        V1-->>C: 投票响应
        V2-->>C: 投票响应
    end
    
    rect rgb(227, 242, 253)
        Note over C,V2: 正式选举
        C->>C: 增加 term
        C->>C: 投票给自己
        C->>V1: requestVotes
        C->>V2: requestVotes
        V1-->>C: 投票
        V2-->>C: 投票
    end
    
    rect rgb(255, 243, 224)
        Note over C,V2: 选举结果
        C->>C: 统计选票
        alt 获得多数票
            C->>C: 成为 Primary
            C->>V1: 发送心跳
            C->>V2: 发送心跳
        else 未获得多数票
            C->>C: 等待下一轮
        end
    end
```

### 7.3 投票条件

| 条件 | 描述 |
|------|------|
| 任期更新 | 候选人的 term >= 自己的 term |
| 数据更新 | 候选人的 lastApplied >= 自己的 |
| 未投票 | 在当前 term 内未投票给其他人 |
| 配置一致 | 与候选人配置兼容 |

## 8. 写关注（Write Concern）

### 8.1 写关注级别

```mermaid
graph TB
    subgraph "**写关注级别**"
        direction TB
        
        W1["**w: 1**<br/>Primary 确认"]
        WM["**w: majority**<br/>多数节点确认"]
        WN["**w: n**<br/>指定数量确认"]
        W0["**w: 0**<br/>无确认"]
        
        J["**j: true**<br/>日志持久化"]
    end
    
    style W1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style WM fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style WN fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style W0 fill:#FFCDD2,stroke:#C62828,stroke-width:2px
    style J fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

### 8.2 写关注传播

```mermaid
sequenceDiagram
    participant C as **Client**
    participant P as **Primary**
    participant S1 as **Secondary 1**
    participant S2 as **Secondary 2**
    
    rect rgb(232, 245, 233)
        Note over C,S2: w: majority 写操作
        C->>P: write(w: majority)
        P->>P: 写入本地
        P->>P: 写入 oplog
    end
    
    rect rgb(227, 242, 253)
        Note over C,S2: 等待复制
        S1->>P: 拉取 oplog
        S2->>P: 拉取 oplog
        S1->>P: updatePosition
        S2->>P: updatePosition
    end
    
    rect rgb(255, 243, 224)
        Note over C,S2: 确认响应
        P->>P: 检查多数确认
        P-->>C: 写入成功
    end
```

## 9. 读关注（Read Concern）

### 9.1 读关注级别

| 级别 | 描述 |
|------|------|
| `local` | 读取本地最新数据 |
| `available` | 读取可用数据（可能不一致） |
| `majority` | 读取多数确认的数据 |
| `linearizable` | 线性一致性读取 |
| `snapshot` | 快照隔离读取 |

### 9.2 读关注时间线

```mermaid
graph LR
    subgraph "**读关注时间线**"
        direction LR
        
        T1["**T1**<br/>committed"]
        T2["**T2**<br/>committed"]
        T3["**T3**<br/>uncommitted"]
        T4["**T4**<br/>uncommitted"]
        
        Local["**local**<br/>读取 T4"]
        Majority["**majority**<br/>读取 T2"]
    end
    
    T1 --> T2 --> T3 --> T4
    
    style T1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style T2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style T3 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style T4 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Local fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Majority fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

## 10. 提交点传播

### 10.1 提交点定义

**提交点（Commit Point）**是一个 OpTime，表示所有小于等于该 OpTime 的操作都已被多数节点确认。

### 10.2 传播机制

```mermaid
sequenceDiagram
    participant P as **Primary**
    participant S1 as **Secondary 1**
    participant S2 as **Secondary 2**
    
    rect rgb(232, 245, 233)
        Note over P,S2: Primary 计算提交点
        P->>P: 收集各节点进度
        P->>P: 计算多数已确认 OpTime
        P->>P: 更新本地 commitPoint
    end
    
    rect rgb(227, 242, 253)
        Note over P,S2: 通过心跳传播
        P->>S1: heartbeat (commitPoint)
        P->>S2: heartbeat (commitPoint)
        S1->>S1: 更新 commitPoint
        S2->>S2: 更新 commitPoint
    end
```

## 11. 回滚机制

### 11.1 回滚触发条件

当从节点发现其 oplog 与同步源分叉时，需要进行回滚：

```mermaid
graph TB
    subgraph "**Oplog 分叉场景**"
        direction TB
        
        Common["**共同祖先**<br/>OpTime: T100"]
        
        Branch1["**原 Primary 分支**<br/>T101, T102, T103"]
        Branch2["**新 Primary 分支**<br/>T101a, T102a"]
        
        Rollback["**需要回滚**<br/>T101-T103"]
    end
    
    Common --> Branch1
    Common --> Branch2
    Branch1 --> Rollback
    
    style Common fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Branch1 fill:#FFCDD2,stroke:#C62828,stroke-width:2px
    style Branch2 fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Rollback fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

### 11.2 回滚流程（RTT）

```mermaid
sequenceDiagram
    participant Node as **需回滚节点**
    participant Sync as **同步源**
    participant WT as **WiredTiger**
    
    rect rgb(232, 245, 233)
        Note over Node,WT: 1. 检测分叉点
        Node->>Sync: 查询 oplog
        Node->>Node: 找到共同祖先
    end
    
    rect rgb(227, 242, 253)
        Note over Node,WT: 2. 准备回滚
        Node->>Node: 停止所有用户操作
        Node->>Node: 清理内存状态
    end
    
    rect rgb(255, 243, 224)
        Note over Node,WT: 3. 执行回滚
        Node->>WT: rollback_to_stable
        WT->>WT: 回滚到稳定检查点
    end
    
    rect rgb(252, 228, 236)
        Note over Node,WT: 4. 恢复复制
        Node->>Node: 重建内存目录
        Node->>Sync: 继续复制
    end
```

## 12. 初始同步

### 12.1 初始同步流程

```mermaid
sequenceDiagram
    participant New as **新节点**
    participant Source as **同步源**
    
    rect rgb(232, 245, 233)
        Note over New,Source: 1. 准备阶段
        New->>Source: 选择同步源
        New->>New: 删除所有数据
        New->>Source: 获取起始 OpTime
    end
    
    rect rgb(227, 242, 253)
        Note over New,Source: 2. 数据克隆
        loop 每个数据库
            New->>Source: 克隆集合数据
            New->>Source: 克隆索引
        end
    end
    
    rect rgb(255, 243, 224)
        Note over New,Source: 3. Oplog 追赶
        loop 直到追上
            New->>Source: 获取 oplog
            New->>New: 应用 oplog
        end
    end
    
    rect rgb(252, 228, 236)
        Note over New,Source: 4. 完成
        New->>New: 构建索引
        New->>New: 进入 SECONDARY 状态
    end
```

## 13. 时间戳体系

### 13.1 关键时间戳

| 时间戳 | 描述 |
|------|------|
| `lastWritten` | 最后写入本地 oplog 的 OpTime |
| `lastApplied` | 最后应用到数据库的 OpTime |
| `lastDurable` | 最后持久化到磁盘的 OpTime |
| `commitPoint` | 多数节点已确认的 OpTime |
| `stableTimestamp` | 稳定时间戳，用于检查点 |

### 13.2 时间戳关系

```mermaid
graph LR
    subgraph "**时间戳关系**"
        direction LR
        
        Stable["**stableTimestamp**"]
        Commit["**commitPoint**"]
        Durable["**lastDurable**"]
        Applied["**lastApplied**"]
        Written["**lastWritten**"]
    end
    
    Stable --> Commit --> Durable --> Applied --> Written
    
    style Stable fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Commit fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Durable fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Applied fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Written fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

## 14. 源码位置

| 模块 | 路径 |
|------|------|
| 复制协调器 | `src/mongo/db/repl/replication_coordinator*.cpp` |
| Oplog 获取器 | `src/mongo/db/repl/oplog_fetcher.cpp` |
| Oplog 应用器 | `src/mongo/db/repl/oplog_applier*.cpp` |
| 选举相关 | `src/mongo/db/repl/*elect*.cpp` |
| 回滚实现 | `src/mongo/db/repl/rollback_impl.cpp` |
| 初始同步 | `src/mongo/db/repl/initial_sync/` |

## 15. 相关文档

- [架构总览](./01-architecture-overview.md)
- [存储引擎](./03-storage-engine.md)
- [高可用方案](./09-high-availability.md)
- [日志与恢复](./08-logging-recovery.md)


