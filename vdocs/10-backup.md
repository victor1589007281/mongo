# MongoDB 备份原理详解

## 1. 概述

MongoDB 提供多种备份方式，从简单的文件系统快照到增量备份和持续复制。不同场景需要选择合适的备份策略。

## 2. 备份方案概览

```mermaid
graph TB
    subgraph "**MongoDB 备份方案**"
        direction TB
        
        subgraph "**物理备份**"
            FS["**文件系统快照**<br/>LVM/EBS Snapshot"]
            CP["**复制数据文件**<br/>直接复制"]
        end
        
        subgraph "**逻辑备份**"
            Dump["**mongodump**<br/>BSON 导出"]
            Export["**mongoexport**<br/>JSON/CSV 导出"]
        end
        
        subgraph "**持续保护**"
            Oplog["**Oplog 备份**<br/>增量复制"]
            PIT["**Point-in-Time**<br/>时间点恢复"]
        end
    end
    
    style FS fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style CP fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Dump fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Export fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Oplog fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style PIT fill:#E0F7FA,stroke:#00838F,stroke-width:2px
```

## 3. 文件系统快照

### 3.1 快照备份流程

```mermaid
sequenceDiagram
    participant A as **应用**
    participant M as **MongoDB**
    participant J as **Journal**
    participant S as **存储系统**
    
    rect rgb(232, 245, 233)
        Note over A,S: 准备阶段
        A->>M: db.fsyncLock()
        M->>J: 刷新 Journal
        M->>S: 同步数据到磁盘
    end
    
    rect rgb(227, 242, 253)
        Note over A,S: 创建快照
        S->>S: 创建 LVM/EBS 快照
    end
    
    rect rgb(255, 243, 224)
        Note over A,S: 解锁
        A->>M: db.fsyncUnlock()
        M->>M: 恢复正常操作
    end
```

### 3.2 快照一致性

```mermaid
graph TB
    subgraph "**快照一致性保证**"
        direction TB
        
        subgraph "**WiredTiger 检查点**"
            CP["**Checkpoint**<br/>一致性快照"]
            WAL["**WAL Journal**<br/>前向日志"]
        end
        
        subgraph "**恢复流程**"
            Start["**启动**"]
            Load["**加载 Checkpoint**"]
            Replay["**重放 WAL**"]
            Ready["**就绪**"]
        end
    end
    
    CP --> Load
    WAL --> Replay
    Start --> Load --> Replay --> Ready
    
    style CP fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style WAL fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Start fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Load fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Replay fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Ready fill:#E0F7FA,stroke:#00838F,stroke-width:2px
```

### 3.3 快照备份配置

```bash
# LVM 快照示例
db.fsyncLock()  # MongoDB shell

# 创建 LVM 快照
lvcreate --size 10G --snapshot --name mongo_snap /dev/vg0/mongo_data

db.fsyncUnlock()  # MongoDB shell

# 挂载快照并复制
mount /dev/vg0/mongo_snap /mnt/backup
rsync -av /mnt/backup/ /backup/mongodb/

# 清理
umount /mnt/backup
lvremove /dev/vg0/mongo_snap
```

## 4. mongodump 备份

### 4.1 工作原理

```mermaid
graph TB
    subgraph "**mongodump 工作流程**"
        direction TB
        
        Connect["**连接 MongoDB**"]
        Query["**遍历集合**"]
        Read["**读取文档**"]
        Serialize["**BSON 序列化**"]
        Write["**写入文件**"]
        Index["**导出索引定义**"]
    end
    
    Connect --> Query --> Read --> Serialize --> Write
    Query --> Index
    
    style Connect fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Query fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Read fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Serialize fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Write fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Index fill:#E0F7FA,stroke:#00838F,stroke-width:2px
```

### 4.2 常用命令

```bash
# 完整备份
mongodump --uri="mongodb://localhost:27017" --out=/backup/full

# 压缩备份
mongodump --uri="mongodb://localhost:27017" --gzip --out=/backup/compressed

# 单数据库备份
mongodump --db=mydb --out=/backup/mydb

# 单集合备份
mongodump --db=mydb --collection=users --out=/backup/users

# 带认证备份
mongodump --uri="mongodb://user:pass@host:27017/admin" --authenticationDatabase=admin

# 带 oplog 备份（用于时间点恢复）
mongodump --oplog --out=/backup/with_oplog
```

### 4.3 备份输出结构

```
/backup/
├── admin/
│   ├── system.users.bson
│   └── system.users.metadata.json
├── mydb/
│   ├── users.bson
│   ├── users.metadata.json
│   ├── orders.bson
│   └── orders.metadata.json
└── oplog.bson  (if --oplog used)
```

## 5. mongorestore 恢复

### 5.1 恢复流程

```mermaid
sequenceDiagram
    participant B as **备份文件**
    participant R as **mongorestore**
    participant M as **MongoDB**
    
    rect rgb(232, 245, 233)
        Note over B,M: 恢复数据
        R->>B: 读取 BSON 文件
        R->>M: 插入文档
    end
    
    rect rgb(227, 242, 253)
        Note over B,M: 恢复索引
        R->>B: 读取 metadata.json
        R->>M: 创建索引
    end
    
    rect rgb(255, 243, 224)
        Note over B,M: 应用 oplog（可选）
        R->>B: 读取 oplog.bson
        R->>M: 重放操作
    end
```

### 5.2 恢复命令

```bash
# 完整恢复
mongorestore --uri="mongodb://localhost:27017" /backup/full

# 恢复压缩备份
mongorestore --gzip /backup/compressed

# 恢复单数据库
mongorestore --db=mydb /backup/full/mydb

# 恢复单集合
mongorestore --db=mydb --collection=users /backup/users/mydb/users.bson

# 删除现有数据后恢复
mongorestore --drop /backup/full

# 应用 oplog 进行时间点恢复
mongorestore --oplogReplay /backup/with_oplog
```

## 6. 增量备份

### 6.1 Oplog 增量备份

```mermaid
graph TB
    subgraph "**增量备份策略**"
        direction TB
        
        subgraph "**全量备份**"
            Full["**周日全量备份**<br/>mongodump --oplog"]
        end
        
        subgraph "**增量备份**"
            Inc1["**周一增量**<br/>oplog dump"]
            Inc2["**周二增量**<br/>oplog dump"]
            Inc3["**...**"]
            Inc6["**周六增量**<br/>oplog dump"]
        end
        
        subgraph "**恢复流程**"
            Restore["**恢复全量**"]
            Apply["**应用增量**"]
        end
    end
    
    Full --> Inc1 --> Inc2 --> Inc3 --> Inc6
    Full --> Restore --> Apply
    Inc6 --> Apply
    
    style Full fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Inc1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Inc2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Inc3 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Inc6 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Restore fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Apply fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

### 6.2 Oplog 导出

```bash
# 导出指定时间范围的 oplog
mongodump --db=local --collection=oplog.rs \
  --query='{"ts": {"$gte": Timestamp(1635000000, 1), "$lt": Timestamp(1635086400, 1)}}' \
  --out=/backup/oplog_inc
```

## 7. 时间点恢复（PITR）

### 7.1 PITR 原理

```mermaid
graph TB
    subgraph "**时间点恢复**"
        direction TB
        
        Backup["**全量备份**<br/>T0 时刻"]
        Oplog["**Oplog 序列**<br/>T0 - 现在"]
        Target["**目标时间点**<br/>Tx"]
        
        subgraph "**恢复过程**"
            R1["**1. 恢复全量**"]
            R2["**2. 重放 oplog**"]
            R3["**3. 停在 Tx**"]
        end
    end
    
    Backup --> R1
    Oplog --> R2
    Target --> R3
    R1 --> R2 --> R3
    
    style Backup fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Oplog fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Target fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style R1 fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style R2 fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style R3 fill:#E0F7FA,stroke:#00838F,stroke-width:2px
```

### 7.2 PITR 恢复命令

```bash
# 恢复到特定时间点
mongorestore --oplogReplay \
  --oplogLimit="Timestamp(1635086400, 1)" \
  /backup/with_oplog
```

## 8. 备份验证

### 8.1 验证流程

```mermaid
graph TB
    subgraph "**备份验证**"
        direction TB
        
        Backup["**备份完成**"]
        
        subgraph "**验证步骤**"
            Check["**文件完整性**<br/>MD5/SHA 校验"]
            Restore["**测试恢复**<br/>独立实例"]
            Query["**数据验证**<br/>抽样查询"]
            Count["**计数对比**<br/>文档数量"]
        end
        
        Report["**验证报告**"]
    end
    
    Backup --> Check --> Restore --> Query --> Count --> Report
    
    style Backup fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Check fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Restore fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Query fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Count fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Report fill:#E0F7FA,stroke:#00838F,stroke-width:2px
```

### 8.2 验证命令

```bash
# 验证 BSON 文件
bsondump --objcheck /backup/mydb/users.bson > /dev/null

# 文档计数验证
mongorestore --dryRun /backup/full
```

## 9. 分片集群备份

### 9.1 分片备份策略

```mermaid
graph TB
    subgraph "**分片集群备份**"
        direction TB
        
        subgraph "**备份目标**"
            Config["**Config Servers**<br/>元数据"]
            Shard1["**Shard 1**<br/>数据分片"]
            Shard2["**Shard 2**<br/>数据分片"]
        end
        
        subgraph "**备份步骤**"
            Stop["**停止均衡器**"]
            Lock["**锁定所有分片**"]
            Snap["**创建一致快照**"]
            Unlock["**解锁**"]
            Start["**启动均衡器**"]
        end
    end
    
    Stop --> Lock --> Snap --> Unlock --> Start
    Config --> Snap
    Shard1 --> Snap
    Shard2 --> Snap
    
    style Config fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Shard1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Shard2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Stop fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Lock fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Snap fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style Unlock fill:#E0F7FA,stroke:#00838F,stroke-width:2px
    style Start fill:#ECEFF1,stroke:#546E7A,stroke-width:2px
```

### 9.2 分片备份命令

```bash
# 停止均衡器
sh.stopBalancer()

# 备份 config 数据库
mongodump --host configRS/cfg1:27019,cfg2:27019,cfg3:27019 \
  --db=config --out=/backup/config

# 备份各分片
for shard in shard1RS shard2RS; do
  mongodump --host $shard/mongo1:27018,mongo2:27018 \
    --oplog --out=/backup/$shard
done

# 启动均衡器
sh.startBalancer()
```

## 10. 备份存储

### 10.1 存储策略

```mermaid
graph TB
    subgraph "**备份存储分层**"
        direction TB
        
        subgraph "**热存储**"
            Local["**本地磁盘**<br/>最近备份"]
        end
        
        subgraph "**温存储**"
            NAS["**NAS/SAN**<br/>近期备份"]
        end
        
        subgraph "**冷存储**"
            S3["**S3/Glacier**<br/>长期归档"]
            Tape["**磁带**<br/>灾备"]
        end
    end
    
    Local --> NAS --> S3
    NAS --> Tape
    
    style Local fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style NAS fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style S3 fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Tape fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

### 10.2 保留策略

| 类型 | 保留周期 | 存储位置 |
|------|----------|----------|
| **每日备份** | 7天 | 本地磁盘 |
| **每周备份** | 4周 | NAS |
| **每月备份** | 12月 | S3 |
| **每年备份** | 永久 | Glacier/磁带 |

## 11. 备份监控

### 11.1 监控指标

| 指标 | 描述 | 告警阈值 |
|------|------|----------|
| **备份成功率** | 成功/总数 | < 100% |
| **备份时长** | 完成时间 | > 预期时长 |
| **备份大小** | 数据量 | 异常变化 |
| **存储空间** | 剩余空间 | < 20% |

### 11.2 自动化脚本示例

```bash
#!/bin/bash
# backup.sh - MongoDB 自动备份脚本

BACKUP_DIR="/backup/mongodb"
DATE=$(date +%Y%m%d_%H%M%S)
MONGO_URI="mongodb://localhost:27017"

# 创建备份
mongodump --uri="$MONGO_URI" --gzip --out="$BACKUP_DIR/$DATE"

# 验证备份
if [ $? -eq 0 ]; then
    echo "备份成功: $BACKUP_DIR/$DATE"
    # 清理旧备份（保留7天）
    find $BACKUP_DIR -type d -mtime +7 -exec rm -rf {} \;
else
    echo "备份失败" | mail -s "MongoDB Backup Failed" admin@example.com
fi
```

## 12. Queryable Backup

### 12.1 原理

```mermaid
graph TB
    subgraph "**Queryable Backup**"
        direction TB
        
        Backup["**备份数据**<br/>静态文件"]
        
        subgraph "**直接查询**"
            Mount["**挂载备份**"]
            Start["**启动只读 mongod**"]
            Query["**执行查询**"]
        end
        
        Result["**查询结果**"]
    end
    
    Backup --> Mount --> Start --> Query --> Result
    
    style Backup fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Mount fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Start fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Query fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Result fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
```

### 12.2 启动只读实例

```bash
# 挂载备份快照
mount /dev/snap0 /mnt/backup

# 启动只读 mongod
mongod --dbpath /mnt/backup/data \
  --port 27020 \
  --bind_ip localhost \
  --setParameter diagnosticDataCollectionEnabled=false
```

## 13. 最佳实践

### 13.1 备份清单

| 项目 | 建议 |
|------|------|
| **备份频率** | 至少每日全量 |
| **增量频率** | 每小时 oplog |
| **验证频率** | 每周测试恢复 |
| **异地存储** | 至少一份异地 |
| **加密** | 敏感数据加密 |

### 13.2 恢复测试

```mermaid
graph TB
    subgraph "**恢复测试流程**"
        direction TB
        
        Plan["**制定计划**<br/>RTO/RPO"]
        Test["**定期测试**<br/>每月/季度"]
        Doc["**记录结果**<br/>时间/问题"]
        Improve["**持续改进**<br/>优化流程"]
    end
    
    Plan --> Test --> Doc --> Improve --> Plan
    
    style Plan fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style Test fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style Doc fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px
    style Improve fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
```

## 14. 相关文档

- [架构总览](./01-architecture-overview.md)
- [存储引擎](./03-storage-engine.md)
- [复制系统](./04-replication.md)
- [日志与恢复](./08-logging-recovery.md)
- [高可用方案](./09-high-availability.md)


