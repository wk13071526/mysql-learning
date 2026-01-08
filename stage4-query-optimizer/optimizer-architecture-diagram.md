# MySQL查询优化器架构图

## 概述

本文档通过可视化图表展示MySQL查询优化器的整体架构、组件关系和优化过程的关键步骤。这些图表有助于理解优化器的工作原理和各组件之间的交互关系。

## 1. 优化器整体架构图

### 1.1 分层架构视图

```mermaid
graph TB
    subgraph "SQL处理层"
        A[SQL解析器] --> B[语法分析器]
        B --> C[语义分析器]
    end
    
    subgraph "查询优化器"
        D[查询重写器]
        E[逻辑优化器]
        F[物理优化器]
        G[执行计划生成器]
    end
    
    subgraph "执行引擎"
        H[执行器]
        I[存储引擎接口]
    end
    
    subgraph "支撑系统"
        J[统计信息系统]
        K[成本模型]
        L[元数据管理]
    end
    
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    
    J --> E
    J --> F
    K --> F
    L --> D
    L --> E
    
    style D fill:#e1f5fe
    style E fill:#e8f5e8
    style F fill:#fff3e0
    style G fill:#fce4ec
```

### 1.2 核心组件关系图

```mermaid
graph LR
    subgraph "输入"
        A[SQL查询]
        B[表结构]
        C[索引信息]
        D[统计信息]
    end
    
    subgraph "优化器核心"
        E[查询重写]
        F[逻辑优化]
        G[物理优化]
        H[成本估算]
        I[计划选择]
    end
    
    subgraph "输出"
        J[执行计划]
        K[访问路径]
        L[JOIN顺序]
        M[算法选择]
    end
    
    A --> E
    B --> F
    C --> G
    D --> H
    
    E --> F
    F --> G
    G --> H
    H --> I
    
    I --> J
    I --> K
    I --> L
    I --> M
    
    style E fill:#ffebee
    style F fill:#e8f5e8
    style G fill:#e3f2fd
    style H fill:#fff8e1
    style I fill:#f3e5f5
```

## 2. 优化过程流程图

### 2.1 完整优化流程

```mermaid
flowchart TD
    A[SQL查询输入] --> B{语法检查}
    B -->|通过| C[构建解析树]
    B -->|失败| Z[返回错误]
    
    C --> D[语义分析]
    D --> E[权限检查]
    E --> F{查询重写}
    
    F --> G[子查询展开]
    G --> H[视图合并]
    H --> I[常量折叠]
    I --> J[谓词下推]
    
    J --> K{逻辑优化}
    K --> L[条件简化]
    L --> M[等价变换]
    M --> N[外连接转换]
    
    N --> O{物理优化}
    O --> P[访问路径选择]
    P --> Q[JOIN顺序优化]
    Q --> R[算法选择]
    
    R --> S[成本估算]
    S --> T{计划比较}
    T -->|找到更优计划| S
    T -->|确定最优计划| U[生成执行计划]
    
    U --> V[执行计划输出]
    
    style F fill:#ffcdd2
    style K fill:#c8e6c9
    style O fill:#bbdefb
    style T fill:#fff9c4
```

### 2.2 成本驱动的优化决策流程

```mermaid
flowchart TD
    A[开始优化] --> B[收集统计信息]
    B --> C[初始化成本模型]
    
    C --> D{枚举访问路径}
    D --> E[全表扫描]
    D --> F[索引扫描]
    D --> G[索引查找]
    D --> H[范围查询]
    
    E --> I[计算扫描成本]
    F --> J[计算索引成本]
    G --> K[计算查找成本]
    H --> L[计算范围成本]
    
    I --> M{比较成本}
    J --> M
    K --> M
    L --> M
    
    M --> N[选择最优路径]
    N --> O{多表连接?}
    
    O -->|是| P[JOIN顺序优化]
    O -->|否| T[生成单表计划]
    
    P --> Q[动态规划算法]
    Q --> R[贪心算法]
    Q --> S[穷举算法]
    
    R --> U[选择最优JOIN顺序]
    S --> U
    Q --> U
    
    U --> V[生成最终计划]
    T --> V
    V --> W[结束]
    
    style B fill:#e1f5fe
    style M fill:#fff3e0
    style P fill:#e8f5e8
    style V fill:#fce4ec
```

## 3. JOIN算法选择决策树

### 3.1 JOIN算法选择流程

```mermaid
flowchart TD
    A[开始JOIN优化] --> B{连接条件类型}
    
    B -->|等值连接| C{内表有索引?}
    B -->|非等值连接| D[嵌套循环连接]
    
    C -->|有唯一索引| E[嵌套循环连接<br/>JT_EQ_REF]
    C -->|有非唯一索引| F[嵌套循环连接<br/>JT_REF]
    C -->|无合适索引| G{内表大小}
    
    G -->|小表| H{支持哈希连接?}
    G -->|大表| I[块嵌套循环连接<br/>BNL]
    
    H -->|支持| J[比较哈希连接<br/>和BNL成本]
    H -->|不支持| I
    
    J -->|哈希连接更优| K[哈希连接<br/>Hash Join]
    J -->|BNL更优| I
    
    D --> L[选择驱动表]
    E --> L
    F --> L
    I --> L
    K --> L
    
    L --> M[生成JOIN计划]
    M --> N[结束]
    
    style C fill:#e3f2fd
    style G fill:#fff8e1
    style J fill:#f3e5f5
    style L fill:#e8f5e8
```

### 3.2 JOIN顺序优化算法选择

```mermaid
flowchart TD
    A[开始JOIN顺序优化] --> B{表的数量}
    
    B -->|≤ 7| C[动态规划算法]
    B -->|8-12| D{优化器开关}
    B -->|> 12| E[贪心算法]
    
    D -->|启用DP| F[受限动态规划]
    D -->|禁用DP| E
    
    C --> G[枚举所有可能的连接顺序]
    G --> H[计算每种顺序的成本]
    H --> I[选择最优顺序]
    
    F --> J[限制搜索空间的DP]
    J --> K[在限制范围内找最优解]
    
    E --> L[启发式选择下一个表]
    L --> M{还有未连接的表?}
    M -->|是| L
    M -->|否| N[得到连接顺序]
    
    I --> O[输出最优JOIN顺序]
    K --> O
    N --> O
    
    O --> P[结束]
    
    style C fill:#c8e6c9
    style F fill:#fff3e0
    style E fill:#ffcdd2
    style O fill:#e1f5fe
```

## 4. 索引选择决策图

### 4.1 索引选择流程

```mermaid
flowchart TD
    A[开始索引选择] --> B[分析WHERE条件]
    B --> C{有可用索引?}
    
    C -->|否| D[全表扫描<br/>JT_ALL]
    C -->|是| E[枚举所有可用索引]
    
    E --> F{索引类型分析}
    
    F --> G[主键/唯一索引<br/>等值查询]
    F --> H[普通索引<br/>等值查询]
    F --> I[范围查询<br/>索引]
    F --> J[覆盖索引<br/>查询]
    
    G --> K[JT_CONST/JT_EQ_REF<br/>成本最低]
    H --> L[JT_REF<br/>计算选择性成本]
    I --> M[JT_RANGE<br/>计算范围成本]
    J --> N[JT_INDEX<br/>避免回表成本]
    
    K --> O{成本比较}
    L --> O
    M --> O
    N --> O
    D --> O
    
    O --> P[选择成本最低的访问方法]
    P --> Q{需要排序?}
    
    Q -->|是| R{索引顺序匹配?}
    Q -->|否| T[确定最终访问方法]
    
    R -->|匹配| S[利用索引避免排序]
    R -->|不匹配| T
    
    S --> T
    T --> U[结束]
    
    style K fill:#c8e6c9
    style O fill:#fff3e0
    style R fill:#e3f2fd
    style T fill:#fce4ec
```

### 4.2 复合索引选择策略

```mermaid
flowchart TD
    A[复合索引分析] --> B[分析查询条件]
    B --> C{条件匹配索引前缀?}
    
    C -->|完全匹配| D[最优选择<br/>JT_REF/JT_EQ_REF]
    C -->|部分匹配| E{匹配的前缀长度}
    C -->|不匹配| F[考虑其他索引]
    
    E -->|匹配1列| G[计算单列选择性]
    E -->|匹配多列| H[计算复合选择性]
    
    G --> I{选择性是否足够好?}
    H --> J{选择性是否足够好?}
    
    I -->|是| K[使用部分索引<br/>JT_REF]
    I -->|否| F
    
    J -->|是| L[使用复合索引<br/>JT_REF]
    J -->|否| F
    
    F --> M[全表扫描或其他索引]
    
    D --> N[最终索引选择]
    K --> N
    L --> N
    M --> N
    
    N --> O{考虑索引合并?}
    O -->|是| P[评估索引合并成本]
    O -->|否| Q[确定访问方法]
    
    P --> R{合并成本更优?}
    R -->|是| S[使用索引合并<br/>JT_INDEX_MERGE]
    R -->|否| Q
    
    S --> T[结束]
    Q --> T
    
    style D fill:#c8e6c9
    style L fill:#e3f2fd
    style P fill:#fff3e0
    style S fill:#ffcdd2
```

## 5. 成本模型架构图

### 5.1 成本模型组件图

```mermaid
graph TB
    subgraph "成本模型层次"
        A[服务器级成本常量<br/>Cost_model_server]
        B[存储引擎级成本常量<br/>Cost_model_se]
        C[表级成本参数<br/>Cost_model_table]
    end
    
    subgraph "成本计算组件"
        D[IO成本计算器<br/>IO_COST]
        E[CPU成本计算器<br/>CPU_COST]
        F[内存成本计算器<br/>MEMORY_COST]
        G[网络成本计算器<br/>NET_COST]
    end
    
    subgraph "统计信息输入"
        H[表统计信息<br/>Table_stats]
        I[索引统计信息<br/>Index_stats]
        J[列统计信息<br/>Column_stats]
        K[直方图信息<br/>Histogram]
    end
    
    subgraph "成本估算输出"
        L[表扫描成本<br/>Scan_cost]
        M[索引访问成本<br/>Index_cost]
        N[JOIN成本<br/>Join_cost]
        O[排序成本<br/>Sort_cost]
    end
    
    A --> D
    A --> E
    B --> D
    B --> E
    C --> F
    
    H --> L
    H --> M
    I --> M
    J --> N
    K --> N
    
    D --> L
    D --> M
    E --> L
    E --> M
    E --> N
    F --> O
    
    style A fill:#e3f2fd
    style D fill:#e8f5e8
    style H fill:#fff3e0
    style L fill:#fce4ec
```

### 5.2 成本计算流程图

```mermaid
flowchart TD
    A[开始成本计算] --> B[获取表统计信息]
    B --> C[获取索引统计信息]
    C --> D[初始化成本模型]
    
    D --> E{计算类型}
    
    E -->|表扫描| F[计算IO页面数]
    E -->|索引访问| G[计算索引页面数]
    E -->|JOIN操作| H[计算连接记录数]
    
    F --> I[IO成本 = 页面数 × 页面读取成本]
    G --> J[索引IO成本 + 回表IO成本]
    H --> K[外表记录数 × 内表访问成本]
    
    I --> L[CPU成本 = 记录数 × 行处理成本]
    J --> M[CPU成本 = 索引记录数 × 处理成本]
    K --> N[CPU成本 = 连接记录数 × 比较成本]
    
    L --> O[总成本 = IO成本 + CPU成本]
    M --> P[总成本 = 索引成本 + 回表成本 + CPU成本]
    N --> Q[总成本 = 外表成本 + 连接成本]
    
    O --> R[返回表扫描成本]
    P --> S[返回索引访问成本]
    Q --> T[返回JOIN成本]
    
    R --> U[成本比较和选择]
    S --> U
    T --> U
    
    U --> V[结束]
    
    style D fill:#e1f5fe
    style I fill:#e8f5e8
    style J fill:#e8f5e8
    style K fill:#e8f5e8
    style U fill:#fff3e0
```

## 6. 执行计划生成流程图

### 6.1 执行计划构建流程

```mermaid
flowchart TD
    A[开始执行计划生成] --> B[分配QEP_TAB数组]
    B --> C[初始化表访问信息]
    
    C --> D{遍历所有表}
    D --> E[设置表访问类型]
    E --> F[配置索引访问参数]
    F --> G[设置过滤条件]
    G --> H[选择记录读取方法]
    
    H --> I{是否最后一个表?}
    I -->|否| J[设置next_select为sub_select]
    I -->|是| K[设置next_select为end_send]
    
    J --> L{还有表未处理?}
    K --> L
    L -->|是| D
    L -->|否| M[设置表间连接关系]
    
    M --> N[优化执行顺序]
    N --> O{需要临时表?}
    
    O -->|是| P[创建临时表计划]
    O -->|否| Q{需要排序?}
    
    P --> Q
    Q -->|是| R[添加排序操作]
    Q -->|否| S[完成执行计划]
    
    R --> S
    S --> T[返回执行计划]
    T --> U[结束]
    
    style B fill:#e3f2fd
    style E fill:#e8f5e8
    style M fill:#fff3e0
    style S fill:#fce4ec
```

### 6.2 记录读取方法选择

```mermaid
flowchart TD
    A[选择记录读取方法] --> B{访问类型判断}
    
    B -->|JT_SYSTEM/JT_CONST| C[rr_quick<br/>直接读取常量记录]
    B -->|JT_EQ_REF/JT_REF| D[rr_index_first<br/>索引定位读取]
    B -->|JT_RANGE| E[rr_quick<br/>范围查询读取]
    B -->|JT_INDEX| F[rr_index_first<br/>索引顺序扫描]
    B -->|JT_ALL| G[rr_sequential<br/>表顺序扫描]
    
    C --> H[设置读取函数指针]
    D --> I[配置索引访问参数]
    E --> J[配置范围查询参数]
    F --> K[配置索引扫描参数]
    G --> L[配置表扫描参数]
    
    H --> M[完成读取方法配置]
    I --> M
    J --> M
    K --> M
    L --> M
    
    M --> N{需要条件过滤?}
    N -->|是| O[包装过滤函数<br/>sub_select_cond]
    N -->|否| P[使用原始读取函数]
    
    O --> Q[最终读取方法确定]
    P --> Q
    Q --> R[结束]
    
    style C fill:#c8e6c9
    style D fill:#e3f2fd
    style E fill:#fff3e0
    style G fill:#ffcdd2
    style O fill:#f3e5f5
```

## 7. 优化器关键数据结构关系图

### 7.1 核心数据结构关系

```mermaid
classDiagram
    class SELECT_LEX {
        +TABLE_LIST *table_list
        +Item *where
        +ORDER *order_list
        +Item *having
        +JOIN *join
        +uint select_number
    }
    
    class JOIN {
        +THD *thd
        +SELECT_LEX *select_lex
        +TABLE_LIST *tables_list
        +JOIN_TAB *join_tab
        +QEP_TAB *qep_tab
        +uint table_count
        +double best_read
        +bool optimized
    }
    
    class JOIN_TAB {
        +TABLE *table
        +TABLE_LIST *table_ref
        +enum join_type type
        +key_map keys
        +uint ref_key
        +double read_time
        +ha_rows records
        +Item *select_cond
    }
    
    class QEP_TAB {
        +TABLE *table
        +QUICK_SELECT_I *quick
        +Item *condition
        +enum join_type type
        +uint ref_key
        +double read_time
        +ha_rows records
        +Next_select_func next_select
    }
    
    class TABLE {
        +handler *file
        +TABLE_SHARE *s
        +KEY *key_info
        +Field **field
        +ha_rows records
        +key_map keys_in_use
    }
    
    SELECT_LEX ||--|| JOIN : contains
    JOIN ||--o{ JOIN_TAB : has
    JOIN ||--o{ QEP_TAB : generates
    JOIN_TAB ||--|| TABLE : references
    QEP_TAB ||--|| TABLE : references
    
    style SELECT_LEX fill:#e3f2fd
    style JOIN fill:#e8f5e8
    style JOIN_TAB fill:#fff3e0
    style QEP_TAB fill:#fce4ec
```

### 7.2 优化器工作流程中的数据流

```mermaid
sequenceDiagram
    participant Parser as SQL解析器
    participant Optimizer as 查询优化器
    participant Statistics as 统计信息系统
    participant CostModel as 成本模型
    participant Executor as 执行器
    
    Parser->>Optimizer: SELECT_LEX对象
    Optimizer->>Statistics: 请求表和索引统计信息
    Statistics-->>Optimizer: 返回统计信息
    
    Optimizer->>Optimizer: 创建JOIN对象
    Optimizer->>Optimizer: 初始化JOIN_TAB数组
    
    loop 为每个表选择访问路径
        Optimizer->>CostModel: 计算各种访问方法成本
        CostModel-->>Optimizer: 返回成本估算
        Optimizer->>Optimizer: 选择最优访问路径
    end
    
    Optimizer->>Optimizer: JOIN顺序优化
    Optimizer->>CostModel: 计算JOIN成本
    CostModel-->>Optimizer: 返回JOIN成本
    
    Optimizer->>Optimizer: 生成QEP_TAB数组
    Optimizer->>Executor: 返回执行计划
    
    Note over Optimizer: 优化过程完成
```

## 8. 学习导航图

### 8.1 学习路径图

```mermaid
graph TD
    A[开始学习优化器] --> B[理解整体架构]
    B --> C[学习核心数据结构]
    C --> D[掌握优化流程]
    
    D --> E[深入成本模型]
    D --> F[研究JOIN算法]
    D --> G[分析索引选择]
    
    E --> H[实践成本计算]
    F --> I[实践JOIN优化]
    G --> J[实践索引优化]
    
    H --> K[综合案例分析]
    I --> K
    J --> K
    
    K --> L[源码调试实践]
    L --> M[优化器扩展开发]
    M --> N[学习完成]
    
    style A fill:#e8f5e8
    style D fill:#e3f2fd
    style K fill:#fff3e0
    style N fill:#fce4ec
```

### 8.2 重点文件学习顺序

```mermaid
flowchart TD
    A[sql/sql_lex.h<br/>数据结构定义] --> B[sql/sql_select.h<br/>JOIN相关结构]
    B --> C[sql/sql_optimizer.cc<br/>优化器主逻辑]
    
    C --> D[sql/opt_range.cc<br/>范围查询优化]
    C --> E[sql/opt_costmodel.cc<br/>成本模型]
    C --> F[sql/sql_executor.cc<br/>执行器实现]
    
    D --> G[sql/sql_join_buffer.cc<br/>JOIN缓冲区]
    E --> H[sql/handler.h<br/>存储引擎接口]
    F --> I[sql/filesort.cc<br/>排序实现]
    
    G --> J[综合理解]
    H --> J
    I --> J
    
    J --> K[实践调试]
    K --> L[深入研究]
    
    style A fill:#e3f2fd
    style C fill:#e8f5e8
    style J fill:#fff3e0
    style L fill:#fce4ec
```

## 总结

通过这些架构图和流程图，我们可以清晰地理解：

1. **整体架构**: MySQL查询优化器采用分层设计，各组件职责明确
2. **优化流程**: 从查询重写到物理优化的完整流程
3. **决策机制**: 基于成本的优化决策和算法选择
4. **数据结构**: 核心数据结构之间的关系和数据流
5. **学习路径**: 系统性学习优化器的推荐路径

这些可视化图表为深入理解MySQL查询优化器提供了重要的参考和指导。建议结合源码阅读和实际调试来加深理解。