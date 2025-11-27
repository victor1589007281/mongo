# MongoDB 网络模型详解

## 1. 概述

MongoDB 的网络层（Transport Layer）负责处理客户端连接、消息传输和协议解析。它采用现代异步 I/O 模型，支持高并发连接处理。

## 2. 网络架构

```mermaid
graph TB
    subgraph "**MongoDB 网络架构**"
        direction TB
        
        subgraph "**客户端**"
            C1["**Client 1**"]
            C2["**Client 2**"]
            C3["**Client n**"]
        end
        
        subgraph "**传输层 Transport Layer**"
            TLM["**TransportLayerManager**<br/>传输层管理器"]
            
            subgraph "**ASIO 传输层**"
                Acceptor["**Acceptor**<br/>连接接受器"]
                Reactor["**Reactor**<br/>事件反应器"]
            end
            
            subgraph "**gRPC 传输层 (可选)**"
                GRPC["**gRPC Server**"]
            end
        end
        
        subgraph "**会话层**"
            SM["**SessionManager**<br/>会话管理器"]
            S1["**Session 1**"]
            S2["**Session 2**"]
        end
        
        subgraph "**服务层**"
            SEP["**ServiceEntryPoint**<br/>服务入口点"]
            SW["**SessionWorkflow**<br/>会话工作流"]
        end
    end
    
    C1 --> Acceptor
    C2 --> Acceptor
    C3 --> Acceptor
    
    Acceptor --> SM
    SM --> S1
    SM --> S2
    
    S1 --> SW
    S2 --> SW
    SW --> SEP
    
    TLM --> Acceptor
    TLM --> GRPC
    Reactor --> Acceptor
    
    style C1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style C2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style C3 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style TLM fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Acceptor fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Reactor fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style GRPC fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style SM fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style S1 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style S2 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style SEP fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style SW fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

## 3. 核心组件

### 3.1 TransportLayer

TransportLayer 是网络层的抽象接口，负责：
- 接受新连接
- 管理底层网络通信
- 提供 Session 抽象

```mermaid
classDiagram
    class TransportLayer {
        <<interface>>
        +setup() Status
        +start() Status
        +shutdown()
        +connect() Session
    }
    
    class TransportLayerASIO {
        -_acceptors: vector
        -_reactor: AsioReactor
        +setup() Status
        +start() Status
    }
    
    class TransportLayerManager {
        -_tls: vector~TransportLayer~
        +getTransportLayer() TransportLayer
    }
    
    TransportLayer <|-- TransportLayerASIO
    TransportLayerManager o-- TransportLayer
```

### 3.2 Session

Session 表示一个客户端连接：

```mermaid
graph TB
    subgraph "**Session 生命周期**"
        direction LR
        
        Created["**Created**<br/>连接建立"]
        Active["**Active**<br/>活跃状态"]
        Idle["**Idle**<br/>空闲状态"]
        Closed["**Closed**<br/>连接关闭"]
    end
    
    Created --> Active
    Active --> Idle
    Idle --> Active
    Active --> Closed
    Idle --> Closed
    
    style Created fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Active fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Idle fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Closed fill:#FFCDD2,stroke:#C62828,stroke-width:2px
```

### 3.3 ServiceEntryPoint

ServiceEntryPoint 是服务入口点，处理所有进入的请求：

| 方法 | 描述 |
|------|------|
| `handleRequest` | 处理请求消息 |
| `startSession` | 开始新会话 |
| `endSession` | 结束会话 |

## 4. 请求处理流程

### 4.1 完整请求流程

```mermaid
sequenceDiagram
    participant C as **Client**
    participant TL as **TransportLayer**
    participant S as **Session**
    participant SW as **SessionWorkflow**
    participant SEP as **ServiceEntryPoint**
    participant CMD as **Command**
    
    rect rgb(232, 245, 233)
        Note over C,CMD: 连接建立
        C->>TL: TCP 连接
        TL->>S: 创建 Session
        TL->>SW: 创建 SessionWorkflow
    end
    
    rect rgb(227, 242, 253)
        Note over C,CMD: 请求处理
        C->>S: OP_MSG 请求
        S->>SW: 接收消息
        SW->>SW: 解析消息
        SW->>SEP: handleRequest()
        SEP->>CMD: 执行命令
        CMD-->>SEP: 命令结果
    end
    
    rect rgb(255, 243, 224)
        Note over C,CMD: 响应返回
        SEP-->>SW: 构建响应
        SW-->>S: 发送响应
        S-->>C: OP_MSG 响应
    end
```

### 4.2 SessionWorkflow 状态机

```mermaid
stateDiagram-v2
    [*] --> Source: 开始
    Source --> Process: 接收消息
    Process --> Source: 处理完成
    Process --> Exhaust: exhaust 命令
    Exhaust --> Source: exhaust 完成
    Source --> [*]: 连接关闭
    
    state Source {
        [*] --> Receiving
        Receiving --> Parsing
        Parsing --> [*]
    }
    
    state Process {
        [*] --> HandleRequest
        HandleRequest --> BuildResponse
        BuildResponse --> [*]
    }
```

## 5. Wire Protocol

### 5.1 消息格式

MongoDB 使用 OP_MSG 作为主要的通信协议：

```mermaid
graph TB
    subgraph "**OP_MSG 消息格式**"
        direction TB
        
        Header["**MsgHeader**<br/>16 bytes"]
        
        subgraph "**Header 字段**"
            MsgLen["**messageLength**<br/>4 bytes"]
            ReqId["**requestID**<br/>4 bytes"]
            RespTo["**responseTo**<br/>4 bytes"]
            OpCode["**opCode**<br/>4 bytes = 2013"]
        end
        
        FlagBits["**flagBits**<br/>4 bytes"]
        
        Sections["**Sections**<br/>可变长度"]
        
        Checksum["**Checksum (可选)**<br/>4 bytes"]
    end
    
    Header --> MsgLen
    Header --> ReqId
    Header --> RespTo
    Header --> OpCode
    Header --> FlagBits
    FlagBits --> Sections
    Sections --> Checksum
    
    style Header fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style MsgLen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style ReqId fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style RespTo fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style OpCode fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style FlagBits fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Sections fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Checksum fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

### 5.2 Flag Bits

| Flag | 值 | 描述 |
|------|------|------|
| `checksumPresent` | 0x1 | 消息包含校验和 |
| `moreToCome` | 0x2 | 后续还有消息 |
| `exhaustAllowed` | 0x10000 | 允许 exhaust 模式 |

### 5.3 Section 类型

| Kind | 描述 |
|------|------|
| 0 | Body - 单个 BSON 文档 |
| 1 | Document Sequence - 文档序列 |

## 6. 连接池

### 6.1 连接池架构

```mermaid
graph TB
    subgraph "**连接池管理**"
        direction TB
        
        Pool["**ConnectionPool**<br/>连接池"]
        
        subgraph "**按主机分组**"
            H1["**Host A Pool**"]
            H2["**Host B Pool**"]
            H3["**Host C Pool**"]
        end
        
        subgraph "**连接状态**"
            Ready["**Ready**<br/>可用连接"]
            InUse["**In Use**<br/>使用中"]
            Pending["**Pending**<br/>建立中"]
        end
    end
    
    Pool --> H1
    Pool --> H2
    Pool --> H3
    
    H1 --> Ready
    H1 --> InUse
    H1 --> Pending
    
    style Pool fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style H1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style H2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style H3 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Ready fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
    style InUse fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Pending fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
```

### 6.2 连接池配置

| 参数 | 默认值 | 描述 |
|------|--------|------|
| `maxPoolSize` | 100 | 最大连接数 |
| `minPoolSize` | 0 | 最小连接数 |
| `maxIdleTimeMS` | 0 | 空闲超时 |
| `waitQueueTimeoutMS` | 0 | 等待超时 |

## 7. 服务执行器（Service Executor）

### 7.1 执行器类型

```mermaid
graph TB
    subgraph "**服务执行器类型**"
        direction TB
        
        SE["**ServiceExecutor**<br/>执行器接口"]
        
        Sync["**ServiceExecutorSynchronous**<br/>同步执行器<br/>每连接一线程"]
        
        Reserved["**ServiceExecutorReserved**<br/>保留执行器<br/>专用线程池"]
    end
    
    SE --> Sync
    SE --> Reserved
    
    style SE fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Sync fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Reserved fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

### 7.2 同步执行器

同步执行器为每个连接分配一个专用线程：

```mermaid
sequenceDiagram
    participant C as **Connection**
    participant SE as **SyncExecutor**
    participant T as **Thread**
    
    C->>SE: 新连接
    SE->>T: 创建线程
    
    loop 请求处理
        C->>T: 请求
        T->>T: 处理请求
        T-->>C: 响应
    end
    
    C->>T: 关闭连接
    T->>T: 线程退出
```

## 8. Baton（异步通知机制）

### 8.1 Baton 概念

Baton 是 MongoDB 的异步通知机制，允许在等待 I/O 时执行其他任务：

```mermaid
graph TB
    subgraph "**Baton 机制**"
        direction TB
        
        Baton["**Baton**<br/>异步通知器"]
        
        subgraph "**功能**"
            Net["**网络 I/O**<br/>等待消息"]
            Timer["**定时器**<br/>超时处理"]
            Task["**任务调度**<br/>执行回调"]
        end
        
        Reactor["**Reactor**<br/>事件循环"]
    end
    
    Baton --> Net
    Baton --> Timer
    Baton --> Task
    Baton --> Reactor
    
    style Baton fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Net fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Timer fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Task fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Reactor fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

### 8.2 AsioNetworkingBaton

使用 ASIO 实现的网络 Baton：

| 方法 | 描述 |
|------|------|
| `addSession` | 添加会话监听 |
| `waitUntil` | 等待事件或超时 |
| `schedule` | 调度任务执行 |
| `run` | 运行事件循环 |

## 9. 压缩支持

### 9.1 支持的压缩算法

| 算法 | 描述 |
|------|------|
| `snappy` | 快速压缩 |
| `zlib` | 标准压缩 |
| `zstd` | 高效压缩 |

### 9.2 压缩流程

```mermaid
sequenceDiagram
    participant C as **Client**
    participant S as **Server**
    
    rect rgb(232, 245, 233)
        Note over C,S: 压缩协商
        C->>S: hello (compressors: [snappy, zlib])
        S-->>C: hello (compression: snappy)
    end
    
    rect rgb(227, 242, 253)
        Note over C,S: 压缩通信
        C->>C: 压缩请求
        C->>S: OP_COMPRESSED
        S->>S: 解压请求
        S->>S: 处理请求
        S->>S: 压缩响应
        S-->>C: OP_COMPRESSED
        C->>C: 解压响应
    end
```

## 10. TLS/SSL 支持

### 10.1 TLS 配置

| 参数 | 描述 |
|------|------|
| `tlsMode` | TLS 模式（disabled/allowTLS/preferTLS/requireTLS） |
| `tlsCertificateKeyFile` | 服务器证书 |
| `tlsCAFile` | CA 证书 |
| `tlsAllowConnectionsWithoutCertificates` | 允许无证书连接 |

### 10.2 TLS 握手流程

```mermaid
sequenceDiagram
    participant C as **Client**
    participant S as **Server**
    
    rect rgb(232, 245, 233)
        Note over C,S: TLS 握手
        C->>S: ClientHello
        S->>C: ServerHello
        S->>C: Certificate
        S->>C: ServerHelloDone
        C->>S: ClientKeyExchange
        C->>S: ChangeCipherSpec
        C->>S: Finished
        S->>C: ChangeCipherSpec
        S->>C: Finished
    end
    
    rect rgb(227, 242, 253)
        Note over C,S: 加密通信
        C->>S: 加密的 MongoDB 消息
        S-->>C: 加密的响应
    end
```

## 11. 负载均衡支持

### 11.1 代理协议

MongoDB 支持 PROXY Protocol 以获取真实客户端 IP：

```mermaid
graph TB
    subgraph "**负载均衡架构**"
        direction TB
        
        Clients["**Clients**"]
        LB["**Load Balancer**"]
        
        subgraph "**MongoDB Cluster**"
            M1["**mongos 1**"]
            M2["**mongos 2**"]
            M3["**mongos 3**"]
        end
    end
    
    Clients --> LB
    LB -->|"PROXY Protocol"| M1
    LB -->|"PROXY Protocol"| M2
    LB -->|"PROXY Protocol"| M3
    
    style Clients fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style LB fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style M1 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style M2 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style M3 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
```

## 12. gRPC 支持（实验性）

### 12.1 gRPC 传输层

MongoDB 可选支持 gRPC 协议：

| 特性 | 描述 |
|------|------|
| HTTP/2 | 基于 HTTP/2 协议 |
| 双向流 | 支持双向流式通信 |
| 跨语言 | 更好的跨语言支持 |

## 13. 源码位置

| 模块 | 路径 |
|------|------|
| 传输层核心 | `src/mongo/transport/` |
| ASIO 实现 | `src/mongo/transport/asio/` |
| gRPC 实现 | `src/mongo/transport/grpc/` |
| Session | `src/mongo/transport/session*.cpp` |
| ServiceEntryPoint | `src/mongo/transport/service_entry_point.h` |

## 14. 相关文档

- [架构总览](./01-architecture-overview.md)
- [模块详解](./02-modules-detail.md)
- [复制系统](./04-replication.md)
- [分片系统](./05-sharding.md)


