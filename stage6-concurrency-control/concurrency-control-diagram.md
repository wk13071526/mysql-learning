# MySQL并发控制机制架构图

## 概述

本文档通过可视化图表的方式展示MySQL并发控制机制的整体架构、组件关系和工作流程，帮助学习者更直观地理解锁系统、事务系统和MVCC机制的设计思想。

## 1. 并发控制整体架构图

### 系统层次架构

```mermaid
graph TB
    subgraph "SQL层"
        A[SQL解析器] --> B[查询优化器]
        B --> C[执行引擎]
    end
    
    subgraph "存储引擎层"
        D[存储引擎接口]
        E[InnoDB存储引擎]
    end
    
    subgraph "并发控制子系统"
        F[事务管理器]
        G[锁管理器]
        H[MVCC引擎]
        I[死锁检测器]
    end
    
    subgraph "存储子系统"
        J[缓冲池管理]
        K[日志系统]
        L[页面管理]
    end
    
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    E --> I
    
    F --> K
    G --> J
    H --> K
    I --> G
    
    style F fill:#e1f5fe
    style G fill:#f3e5f5
    style H fill:#e8f5e8
    style I fill:#fff3e0
```

### 核心组件交互关系

```mermaid
graph LR
    subgraph "事务系统"
        T1[事务管理器]
        T2[Read View管理]
        T3[Undo日志管理]
        T4[事务状态管理]
    end
    
    subgraph "锁系统"
        L1[锁管理器]
        L2[锁表管理]
        L3[等待队列管理]
        L4[死锁检测]
    end
    
    subgraph "MVCC系统"
        M1[版本可见性检查]
        M2[历史版本构建]
        M3[Read View创建]
        M4[版本链维护]
    end
    
    T1 <--> L1
    T1 <--> M1
    T2 <--> M3
    T3 <--> M2
    T3 <--> M4
    L2 <--> L3
    L3 <--> L4
    
    style T1 fill:#e1f5fe
    style L1 fill:#f3e5f5
    style M1 fill:#e8f5e8
```

## 2. 锁系统架构图

### 锁层次结构

```mermaid
graph TB
    subgraph "表级锁"
        A1[意向共享锁 IS]
        A2[意向排他锁 IX]
        A3[表共享锁 S]
        A4[表排他锁 X]
        A5[自增锁 AUTO-INC]
    end
    
    subgraph "行级锁"
        B1[记录锁 Record Lock]
        B2[间隙锁 Gap Lock]
        B3[临键锁 Next-Key Lock]
        B4[插入意向锁 Insert Intention]
    end
    
    subgraph "锁兼容性"
        C1[兼容性矩阵]
        C2[冲突检测]
        C3[等待队列]
    end
    
    A1 --> B1
    A2 --> B1
    A1 --> B2
    A2 --> B2
    B1 --> B3
    B2 --> B3
    
    B1 --> C1
    B2 --> C1
    B3 --> C1
    C1 --> C2
    C2 --> C3
    
    style A1 fill:#e3f2fd
    style A2 fill:#e3f2fd
    style B1 fill:#f1f8e9
    style B2 fill:#f1f8e9
    style B3 fill:#f1f8e9
```

### 锁管理器内部结构

```mermaid
graph TB
    subgraph "锁管理器核心"
        LM[锁管理器主控制器]
        LT[锁表 Hash Table]
        WQ[等待队列管理器]
        DD[死锁检测器]
    end
    
    subgraph "锁存储结构"
        LH[锁哈希表]
        LL[锁链表]
        LO[锁对象池]
    end
    
    subgraph "等待管理"
        WL[等待锁列表]
        WG[Wait-for图]
        TO[超时管理]
    end
    
    LM --> LT
    LM --> WQ
    LM --> DD
    
    LT --> LH
    LH --> LL
    LL --> LO
    
    WQ --> WL
    DD --> WG
    WQ --> TO
    
    style LM fill:#ffecb3
    style DD fill:#ffcdd2
    style WG fill:#f8bbd9
```

### 死锁检测算法流程

```mermaid
graph TD
    A[事务请求锁] --> B{锁冲突?}
    B -->|否| C[授予锁]
    B -->|是| D[加入等待队列]
    
    D --> E[构建Wait-for图]
    E --> F{检测到环?}
    
    F -->|否| G[继续等待]
    F -->|是| H[选择牺牲者]
    
    H --> I[计算事务权重]
    I --> J[选择权重最小的事务]
    J --> K[回滚牺牲者事务]
    K --> L[释放牺牲者的锁]
    L --> M[唤醒等待的事务]
    
    G --> N{超时?}
    N -->|否| G
    N -->|是| O[返回超时错误]
    
    style H fill:#ffcdd2
    style K fill:#ffcdd2
    style F fill:#fff3e0
```

## 3. 事务系统架构图

### 事务生命周期

```mermaid
stateDiagram-v2
    [*] --> NOT_STARTED: 创建事务对象
    NOT_STARTED --> ACTIVE: 开始事务
    
    ACTIVE --> ACTIVE: 执行SQL语句
    ACTIVE --> PREPARED: 两阶段提交准备
    ACTIVE --> COMMITTED_IN_MEMORY: 直接提交
    ACTIVE --> ABORTED: 回滚
    
    PREPARED --> COMMITTED_IN_MEMORY: 提交确认
    PREPARED --> ABORTED: 回滚
    
    COMMITTED_IN_MEMORY --> [*]: 清理资源
    ABORTED --> [*]: 清理资源
    
    note right of ACTIVE
        - 分配事务ID
        - 创建Read View
        - 记录undo日志
        - 申请和持有锁
    end note
    
    note right of COMMITTED_IN_MEMORY
        - 写入redo日志
        - 释放所有锁
        - 标记undo可清理
    end note
```

### 事务管理器架构

```mermaid
graph TB
    subgraph "事务管理器"
        TM[事务管理器主控制器]
        TL[事务列表管理]
        TS[事务状态管理]
        TI[事务ID分配器]
    end
    
    subgraph "Read View系统"
        RV[Read View管理器]
        RC[Read View缓存]
        VG[可见性检查器]
    end
    
    subgraph "回滚段系统"
        RS[回滚段管理器]
        UL[Undo日志管理]
        UR[Undo记录构建器]
    end
    
    subgraph "事务协调"
        TC[事务协调器]
        CC[提交协调]
        RC2[回滚协调]
    end
    
    TM --> TL
    TM --> TS
    TM --> TI
    TM --> TC
    
    TC --> CC
    TC --> RC2
    
    TM --> RV
    RV --> RC
    RV --> VG
    
    TM --> RS
    RS --> UL
    UL --> UR
    
    style TM fill:#e1f5fe
    style RV fill:#e8f5e8
    style RS fill:#fff3e0
    style TC fill:#f3e5f5
```

## 4. MVCC机制架构图

### MVCC整体架构

```mermaid
graph TB
    subgraph "MVCC读取层"
        MR[MVCC读取引擎]
        RV[Read View]
        VC[可见性检查器]
    end
    
    subgraph "版本管理层"
        VM[版本管理器]
        VB[版本构建器]
        VC2[版本链维护]
    end
    
    subgraph "存储层"
        DP[数据页]
        UL[Undo日志]
        RL[Redo日志]
    end
    
    MR --> RV
    MR --> VC
    VC --> VM
    VM --> VB
    VM --> VC2
    
    VB --> DP
    VB --> UL
    VC2 --> UL
    
    style MR fill:#e8f5e8
    style RV fill:#e1f5fe
    style VM fill:#fff3e0
```

### Read View创建和使用流程

```mermaid
sequenceDiagram
    participant T as 事务
    participant TM as 事务管理器
    participant RV as Read View管理器
    participant AL as 活跃事务列表
    
    T->>TM: 开始读取操作
    TM->>RV: 请求Read View
    
    alt 隔离级别为READ COMMITTED
        RV->>AL: 获取当前活跃事务列表
        AL->>RV: 返回活跃事务ID列表
        RV->>RV: 创建新的Read View
    else 隔离级别为REPEATABLE READ
        alt 事务首次读取
            RV->>AL: 获取当前活跃事务列表
            AL->>RV: 返回活跃事务ID列表
            RV->>RV: 创建Read View并缓存
        else 事务后续读取
            RV->>RV: 复用已有的Read View
        end
    end
    
    RV->>T: 返回Read View
    T->>T: 使用Read View进行可见性检查
```

### 版本链和可见性检查

```mermaid
graph TD
    A[读取记录] --> B[获取记录的trx_id]
    B --> C{trx_id对当前事务可见?}
    
    C -->|是| D[返回当前版本]
    C -->|否| E[通过roll_ptr访问undo日志]
    
    E --> F[读取undo记录]
    F --> G[构建历史版本]
    G --> H{历史版本可见?}
    
    H -->|是| I[返回历史版本]
    H -->|否| J{还有更早版本?}
    
    J -->|是| K[访问更早的undo记录]
    J -->|否| L[返回NULL]
    
    K --> F
    
    style C fill:#fff3e0
    style H fill:#fff3e0
    style D fill:#e8f5e8
    style I fill:#e8f5e8
    style L fill:#ffcdd2
```

## 5. 隔离级别实现架构

### 四种隔离级别的实现差异

```mermaid
graph TB
    subgraph "READ UNCOMMITTED"
        RU1[不使用Read View]
        RU2[直接读取最新版本]
        RU3[允许脏读]
    end
    
    subgraph "READ COMMITTED"
        RC1[语句级Read View]
        RC2[每个语句创建新Read View]
        RC3[避免脏读]
        RC4[允许不可重复读]
    end
    
    subgraph "REPEATABLE READ"
        RR1[事务级Read View]
        RR2[事务开始时创建Read View]
        RR3[避免脏读和不可重复读]
        RR4[使用间隙锁防止幻读]
    end
    
    subgraph "SERIALIZABLE"
        S1[使用锁机制]
        S2[读操作加共享锁]
        S3[写操作加排他锁]
        S4[完全串行化]
    end
    
    style RU1 fill:#ffcdd2
    style RC1 fill:#fff3e0
    style RR1 fill:#e8f5e8
    style S1 fill:#e1f5fe
```

### 隔离级别与锁的关系

```mermaid
graph LR
    subgraph "隔离级别"
        IL1[READ UNCOMMITTED]
        IL2[READ COMMITTED]
        IL3[REPEATABLE READ]
        IL4[SERIALIZABLE]
    end
    
    subgraph "锁策略"
        LS1[无锁读取]
        LS2[MVCC + 写锁]
        LS3[MVCC + 间隙锁]
        LS4[读写都加锁]
    end
    
    subgraph "并发异常"
        CA1[脏读/不可重复读/幻读]
        CA2[不可重复读/幻读]
        CA3[幻读]
        CA4[无并发异常]
    end
    
    IL1 --> LS1 --> CA1
    IL2 --> LS2 --> CA2
    IL3 --> LS3 --> CA3
    IL4 --> LS4 --> CA4
    
    style CA1 fill:#ffcdd2
    style CA2 fill:#fff3e0
    style CA3 fill:#fff8e1
    style CA4 fill:#e8f5e8
```

## 6. 并发控制性能优化架构

### 优化策略总览

```mermaid
graph TB
    subgraph "锁优化"
        LO1[隐式锁机制]
        LO2[锁内存池]
        LO3[锁升级策略]
        LO4[锁分区技术]
    end
    
    subgraph "事务优化"
        TO1[Read View缓存]
        TO2[事务ID批量分配]
        TO3[快速提交路径]
        TO4[异步回滚]
    end
    
    subgraph "MVCC优化"
        MO1[版本链压缩]
        MO2[Purge线程优化]
        MO3[历史版本缓存]
        MO4[可见性检查优化]
    end
    
    subgraph "存储优化"
        SO1[Undo表空间分离]
        SO2[Redo日志优化]
        SO3[页面锁优化]
        SO4[缓冲池优化]
    end
    
    style LO1 fill:#f3e5f5
    style TO1 fill:#e1f5fe
    style MO1 fill:#e8f5e8
    style SO1 fill:#fff3e0
```

### Purge系统架构

```mermaid
graph TB
    subgraph "Purge协调器"
        PC[Purge协调线程]
        PS[Purge调度器]
        PM[Purge监控器]
    end
    
    subgraph "Purge工作线程"
        PW1[Purge Worker 1]
        PW2[Purge Worker 2]
        PW3[Purge Worker N]
    end
    
    subgraph "清理目标"
        CT1[Undo日志清理]
        CT2[二级索引清理]
        CT3[历史版本清理]
    end
    
    subgraph "清理策略"
        CS1[批量清理]
        CS2[优先级调度]
        CS3[负载均衡]
    end
    
    PC --> PS
    PS --> PW1
    PS --> PW2
    PS --> PW3
    
    PW1 --> CT1
    PW2 --> CT2
    PW3 --> CT3
    
    PS --> CS1
    PS --> CS2
    PS --> CS3
    
    style PC fill:#e1f5fe
    style PW1 fill:#e8f5e8
    style PW2 fill:#e8f5e8
    style PW3 fill:#e8f5e8
```

## 7. 并发控制监控架构

### 监控体系架构

```mermaid
graph TB
    subgraph "数据收集层"
        DC1[锁状态收集器]
        DC2[事务状态收集器]
        DC3[MVCC状态收集器]
        DC4[性能指标收集器]
    end
    
    subgraph "数据存储层"
        DS1[Performance Schema]
        DS2[Information Schema]
        DS3[InnoDB Monitor]
        DS4[错误日志]
    end
    
    subgraph "分析展示层"
        AS1[实时监控面板]
        AS2[历史趋势分析]
        AS3[异常告警系统]
        AS4[性能报告生成]
    end
    
    DC1 --> DS1
    DC2 --> DS2
    DC3 --> DS3
    DC4 --> DS4
    
    DS1 --> AS1
    DS2 --> AS2
    DS3 --> AS3
    DS4 --> AS4
    
    style DC1 fill:#e3f2fd
    style DS1 fill:#e8f5e8
    style AS1 fill:#fff3e0
```

### 关键监控指标

```mermaid
graph LR
    subgraph "锁监控指标"
        LM1[锁等待时间]
        LM2[锁冲突次数]
        LM3[死锁发生频率]
        LM4[锁升级次数]
    end
    
    subgraph "事务监控指标"
        TM1[活跃事务数量]
        TM2[长时间运行事务]
        TM3[事务回滚率]
        TM4[事务提交延迟]
    end
    
    subgraph "MVCC监控指标"
        MM1[Read View创建频率]
        MM2[版本链长度]
        MM3[Purge延迟]
        MM4[Undo空间使用率]
    end
    
    subgraph "性能监控指标"
        PM1[并发度]
        PM2[吞吐量]
        PM3[响应时间]
        PM4[资源使用率]
    end
    
    style LM1 fill:#f3e5f5
    style TM1 fill:#e1f5fe
    style MM1 fill:#e8f5e8
    style PM1 fill:#fff3e0
```

## 8. 故障诊断流程图

### 并发问题诊断流程

```mermaid
flowchart TD
    A[发现性能问题] --> B{问题类型?}
    
    B -->|锁等待| C[分析锁等待情况]
    B -->|死锁| D[分析死锁日志]
    B -->|事务阻塞| E[分析长时间运行事务]
    B -->|MVCC问题| F[分析版本链和Purge]
    
    C --> C1[检查锁等待队列]
    C1 --> C2[分析锁冲突原因]
    C2 --> C3[优化查询和索引]
    
    D --> D1[查看死锁检测日志]
    D1 --> D2[分析事务访问顺序]
    D2 --> D3[调整业务逻辑]
    
    E --> E1[查看活跃事务列表]
    E1 --> E2[分析事务持有的锁]
    E2 --> E3[优化事务大小]
    
    F --> F1[检查Purge延迟]
    F1 --> F2[分析Undo空间使用]
    F2 --> F3[调整Purge参数]
    
    style C fill:#f3e5f5
    style D fill:#ffcdd2
    style E fill:#e1f5fe
    style F fill:#e8f5e8
```

## 总结

通过这些架构图，我们可以清晰地看到MySQL并发控制机制的整体设计：

### 核心设计原则
1. **分层架构**: 清晰的层次划分，职责明确
2. **模块化设计**: 各个组件相对独立，便于维护和扩展
3. **高效协作**: 组件间通过明确的接口进行交互
4. **性能优化**: 多种优化策略保证高并发性能
5. **可监控性**: 完善的监控和诊断体系

### 关键交互关系
1. **锁系统与事务系统**: 通过事务上下文协调锁的申请和释放
2. **MVCC与事务系统**: 通过Read View实现一致性读取
3. **存储系统与并发控制**: 通过日志系统保证数据一致性
4. **监控系统与核心组件**: 实时收集状态信息，支持性能分析

这些架构图为深入理解MySQL并发控制机制提供了可视化的指导，有助于学习者建立系统性的认知框架。