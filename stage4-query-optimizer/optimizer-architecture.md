# MySQL查询优化器架构分析

## 概述

MySQL查询优化器是数据库系统的核心组件之一，负责将SQL查询转换为高效的执行计划。本文档深入分析MySQL 8.0.25中查询优化器的整体架构设计、核心组件和工作原理。

## 优化器整体架构

### 架构层次

MySQL查询优化器采用分层架构设计，主要包括以下层次：

```
┌─────────────────────────────────────┐
│           SQL解析层                  │
│    (sql_parse.cc, sql_lex.cc)      │
└─────────────────┬───────────────────┘
                  │
┌─────────────────▼───────────────────┐
│          查询重写层                  │
│     (Query Rewrite Layer)          │
└─────────────────┬───────────────────┘
                  │
┌─────────────────▼───────────────────┐
│         逻辑优化层                   │
│    (Logical Optimization)          │
└─────────────────┬───────────────────┘
                  │
┌─────────────────▼───────────────────┐
│         物理优化层                   │
│   (Physical Optimization)          │
└─────────────────┬───────────────────┘
                  │
┌─────────────────▼───────────────────┐
│         执行计划生成                 │
│    (Execution Plan Generation)     │
└─────────────────────────────────────┘
```

### 核心组件

#### 1. 查询重写器 (Query Rewriter)
- **位置**: `sql/sql_rewrite.cc`
- **功能**: 对SQL查询进行语义等价的重写
- **主要操作**:
  - 子查询展开
  - 视图合并
  - 常量折叠
  - 谓词下推

#### 2. 逻辑优化器 (Logical Optimizer)
- **位置**: `sql/sql_optimizer.cc`
- **功能**: 基于关系代数的逻辑优化
- **主要操作**:
  - JOIN顺序优化
  - 条件简化
  - 等价变换

#### 3. 物理优化器 (Physical Optimizer)
- **位置**: `sql/opt_range.cc`, `sql/sql_select.cc`
- **功能**: 选择具体的物理执行算法
- **主要操作**:
  - 访问路径选择
  - JOIN算法选择
  - 排序算法选择

## 优化器设计理念

### 1. 基于成本的优化 (Cost-Based Optimization)

MySQL优化器采用基于成本的优化策略，通过估算不同执行计划的成本来选择最优方案。

**成本模型组件**:
- **CPU成本**: 处理记录的CPU开销
- **IO成本**: 磁盘读取的IO开销
- **内存成本**: 内存使用的开销
- **网络成本**: 网络传输的开销

**成本计算公式**:
```
总成本 = CPU成本 + IO成本 + 内存成本 + 网络成本
```

### 2. 统计信息驱动

优化器的决策严重依赖于统计信息的准确性：

**表级统计信息**:
- 表的记录数
- 表的大小
- 数据分布情况

**索引级统计信息**:
- 索引的选择性
- 索引的深度
- 索引的大小

**列级统计信息**:
- 列的基数 (Cardinality)
- 列值的分布
- NULL值的比例

### 3. 启发式规则

除了成本模型，优化器还使用启发式规则来指导优化过程：

**常用启发式规则**:
- 选择性高的条件优先执行
- 小表驱动大表
- 索引扫描优于全表扫描
- 避免笛卡尔积

## 核心数据结构

### 1. SELECT_LEX结构

**位置**: `sql/sql_lex.h`

```cpp
class SELECT_LEX {
  // 查询的基本信息
  TABLE_LIST *table_list;        // 表列表
  Item *where;                   // WHERE条件
  ORDER *order_list;             // ORDER BY子句
  Item *having;                  // HAVING条件
  
  // 优化相关信息
  JOIN *join;                    // JOIN对象
  uint select_number;            // 查询编号
  bool is_correlated;            // 是否相关子查询
};
```

### 2. JOIN结构

**位置**: `sql/sql_select.h`

```cpp
class JOIN {
  // 基本信息
  THD *thd;                      // 线程上下文
  SELECT_LEX *select_lex;        // 对应的SELECT_LEX
  TABLE_LIST *tables_list;       // 表列表
  
  // 优化信息
  JOIN_TAB *join_tab;            // JOIN表数组
  uint table_count;              // 表的数量
  double best_read;              // 最优成本
  
  // 执行信息
  bool optimized;                // 是否已优化
  enum_exec_type exec_type;      // 执行类型
};
```

### 3. JOIN_TAB结构

**位置**: `sql/sql_select.h`

```cpp
class JOIN_TAB {
  // 表信息
  TABLE *table;                  // 物理表
  TABLE_LIST *table_ref;         // 表引用
  
  // 访问信息
  enum join_type type;           // JOIN类型
  key_map keys;                  // 可用索引
  uint ref_key;                  // 选择的索引
  
  // 成本信息
  double read_time;              // 读取时间
  ha_rows records;               // 记录数
  double worst_seeks;            // 最坏查找次数
};
```

## 优化过程详解

### 1. 预处理阶段

**函数**: `mysql_prepare_select()`
**位置**: `sql/sql_select.cc`

**主要工作**:
- 解析和验证查询语句
- 展开视图和子查询
- 进行权限检查
- 初始化优化器数据结构

### 2. 逻辑优化阶段

**函数**: `optimize()`
**位置**: `sql/sql_optimizer.cc`

**主要步骤**:

#### 2.1 条件简化
```cpp
// 简化WHERE条件
if (select_lex->where) {
  select_lex->where = select_lex->where->remove_eq_conds(thd, &cond_value);
}
```

#### 2.2 常量表检测
```cpp
// 检测常量表（只有一行的表）
for (JOIN_TAB *tab = join_tab; tab < join_tab + table_count; tab++) {
  if (tab->table->const_table) {
    // 处理常量表
  }
}
```

#### 2.3 外连接转换
```cpp
// 将外连接转换为内连接（如果可能）
if (can_convert_outer_join_to_inner(join_tab)) {
  convert_outer_join_to_inner(join_tab);
}
```

### 3. 物理优化阶段

**函数**: `choose_plan()`
**位置**: `sql/sql_optimizer.cc`

**主要步骤**:

#### 3.1 访问路径选择
```cpp
// 为每个表选择最优访问路径
for (uint i = 0; i < table_count; i++) {
  best_access_path(join_tab + i);
}
```

#### 3.2 JOIN顺序优化
```cpp
// 选择最优的JOIN顺序
if (table_count > 1) {
  optimize_join_order();
}
```

#### 3.3 执行方法选择
```cpp
// 选择具体的执行方法
choose_execution_method();
```

## 成本模型详解

### 1. 成本模型架构

**位置**: `sql/opt_costmodel.cc`

```cpp
class Cost_model_server {
  // 服务器级别的成本常量
  double m_row_evaluate_cost;      // 行评估成本
  double m_key_compare_cost;       // 键比较成本
  double m_memory_temptable_create_cost;  // 内存临时表创建成本
  double m_memory_temptable_row_cost;     // 内存临时表行成本
  double m_disk_temptable_create_cost;    // 磁盘临时表创建成本
  double m_disk_temptable_row_cost;       // 磁盘临时表行成本
};
```

### 2. 成本计算示例

#### 全表扫描成本
```cpp
double table_scan_cost(const JOIN_TAB *tab) {
  const TABLE *table = tab->table;
  const ha_rows records = table->file->stats.records;
  
  // IO成本：读取所有页面
  double io_cost = table->file->scan_time();
  
  // CPU成本：处理所有记录
  double cpu_cost = records * ROW_EVALUATE_COST;
  
  return io_cost + cpu_cost;
}
```

#### 索引扫描成本
```cpp
double index_scan_cost(const JOIN_TAB *tab, uint key_no) {
  const TABLE *table = tab->table;
  const KEY *key_info = &table->key_info[key_no];
  
  // 估算需要读取的记录数
  ha_rows records = estimate_records_for_key(tab, key_no);
  
  // IO成本：索引页面读取 + 数据页面读取
  double io_cost = key_info->rec_per_key[key_info->user_defined_key_parts-1] * 
                   table->file->read_time(key_no, 1, records);
  
  // CPU成本：处理记录
  double cpu_cost = records * ROW_EVALUATE_COST;
  
  return io_cost + cpu_cost;
}
```

## 统计信息系统

### 1. 统计信息收集

**自动收集**:
- 表的记录数在每次DML操作后更新
- 索引统计信息定期重新计算
- 直方图信息按需收集

**手动收集**:
```sql
-- 更新表统计信息
ANALYZE TABLE table_name;

-- 收集直方图信息
ANALYZE TABLE table_name UPDATE HISTOGRAM ON column_name WITH 100 BUCKETS;
```

### 2. 统计信息存储

**系统表**:
- `mysql.innodb_table_stats`: InnoDB表统计信息
- `mysql.innodb_index_stats`: InnoDB索引统计信息
- `mysql.column_statistics`: 列直方图信息

### 3. 统计信息使用

**选择性估算**:
```cpp
double estimate_selectivity(Item *condition, TABLE *table) {
  if (condition->type() == Item::FUNC_ITEM) {
    Item_func *func = (Item_func*)condition;
    if (func->functype() == Item_func::EQ_FUNC) {
      // 等值条件的选择性 = 1 / 列基数
      return 1.0 / get_column_cardinality(table, func->arguments()[0]);
    }
  }
  // 其他条件类型的选择性估算...
}
```

## 优化规则和策略

### 1. 谓词下推 (Predicate Pushdown)

**目标**: 尽早过滤数据，减少后续处理的数据量

**实现位置**: `sql/sql_optimizer.cc`

```cpp
// 将WHERE条件下推到表扫描层
void push_down_predicates(JOIN *join) {
  for (uint i = 0; i < join->table_count; i++) {
    JOIN_TAB *tab = &join->join_tab[i];
    
    // 查找可以下推的条件
    Item *pushdown_cond = extract_pushdown_cond(join->conds, tab->table);
    if (pushdown_cond) {
      tab->select_cond = pushdown_cond;
    }
  }
}
```

### 2. 常量折叠 (Constant Folding)

**目标**: 在编译时计算常量表达式

```cpp
// 常量表达式求值
Item* fold_constants(Item *item) {
  if (item->const_item()) {
    // 如果是常量项，直接求值
    return evaluate_const_item(item);
  }
  
  if (item->type() == Item::FUNC_ITEM) {
    Item_func *func = (Item_func*)item;
    // 递归处理函数参数
    for (uint i = 0; i < func->arg_count; i++) {
      func->arguments()[i] = fold_constants(func->arguments()[i]);
    }
    
    // 如果所有参数都是常量，计算函数值
    if (func->const_item()) {
      return evaluate_const_item(func);
    }
  }
  
  return item;
}
```

### 3. 子查询优化

**策略**:
- **子查询展开**: 将相关子查询转换为JOIN
- **半连接优化**: 优化EXISTS子查询
- **物化优化**: 对非相关子查询进行物化

**实现示例**:
```cpp
// 子查询展开
bool flatten_subquery(SELECT_LEX *parent_select, SELECT_LEX *child_select) {
  if (can_flatten_subquery(child_select)) {
    // 将子查询的表添加到父查询
    merge_table_list(parent_select, child_select);
    
    // 合并WHERE条件
    merge_conditions(parent_select, child_select);
    
    return true;
  }
  return false;
}
```

## 关键函数调用链

### 优化器主流程

```
mysql_execute_command()
  └── mysql_select()
      └── handle_select()
          └── execute_sqlcom_select()
              └── mysql_select()
                  └── JOIN::prepare()
                      ├── setup_tables()
                      ├── setup_wild()
                      ├── setup_fields()
                      └── setup_conds()
                  └── JOIN::optimize()
                      ├── optimize_cond()
                      ├── opt_sum_query()
                      ├── make_join_statistics()
                      ├── get_best_combination()
                      └── make_join_select()
                  └── JOIN::exec()
```

### 成本计算流程

```
get_best_combination()
  └── best_access_path()
      ├── test_if_skip_sort_order()
      ├── test_if_cheaper_ordering()
      └── find_best()
          ├── best_access_path()
          ├── calculate_scan_cost()
          ├── calculate_index_cost()
          └── choose_best_access_method()
```

## 学习要点总结

### 1. 架构理解要点
- 优化器采用分层架构，逻辑优化和物理优化分离
- 基于成本的优化是核心策略
- 统计信息是优化决策的重要依据

### 2. 关键数据结构
- `SELECT_LEX`: 查询的逻辑表示
- `JOIN`: 优化和执行的核心对象
- `JOIN_TAB`: 表的访问信息

### 3. 优化策略
- 谓词下推减少数据传输
- 常量折叠提高执行效率
- 子查询优化改善性能

### 4. 成本模型
- 综合考虑CPU、IO、内存等多种成本
- 依赖准确的统计信息
- 支持存储引擎特定的成本参数

## 深入学习建议

1. **跟踪优化过程**: 使用`optimizer_trace`功能观察优化器的决策过程
2. **分析执行计划**: 通过`EXPLAIN`分析不同查询的执行计划
3. **研究成本计算**: 深入理解不同操作的成本计算方法
4. **对比优化效果**: 分析优化前后的性能差异

## 相关文件索引

### 核心文件
- `sql/sql_optimizer.cc`: 优化器主逻辑
- `sql/opt_range.cc`: 范围条件优化
- `sql/opt_costmodel.cc`: 成本模型
- `sql/sql_select.cc`: SELECT语句处理

### 头文件
- `sql/sql_select.h`: JOIN相关数据结构
- `sql/sql_lex.h`: 词法分析相关结构
- `sql/opt_costmodel.h`: 成本模型接口

### 辅助文件
- `sql/item*.cc`: 表达式处理
- `sql/sql_join_buffer.cc`: JOIN缓冲区
- `sql/filesort.cc`: 排序实现