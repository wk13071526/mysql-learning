# MySQL执行计划生成分析

## 概述

执行计划生成是MySQL查询优化器的核心功能，负责将逻辑查询转换为具体的物理执行计划。本文档深入分析MySQL 8.0.25中执行计划生成的机制，包括JOIN算法选择、索引选择策略和执行计划树构建过程。

## 执行计划生成流程

### 整体流程图

```
SQL查询
    │
    ▼
┌─────────────────┐
│   语法分析       │
│ (Parse Tree)    │
└─────┬───────────┘
      │
      ▼
┌─────────────────┐
│   逻辑优化       │
│ (Logical Plan)  │
└─────┬───────────┘
      │
      ▼
┌─────────────────┐
│   物理优化       │
│ (Physical Plan) │
└─────┬───────────┘
      │
      ▼
┌─────────────────┐
│   执行计划       │
│ (Execution Plan)│
└─────────────────┘
```

### 核心函数调用链

```
JOIN::optimize()
  ├── make_join_statistics()      // 收集统计信息
  ├── get_best_combination()      // 选择最优组合
  │   ├── best_access_path()      // 选择访问路径
  │   ├── choose_join_order()     // 选择JOIN顺序
  │   └── optimize_join_order()   // 优化JOIN顺序
  ├── make_join_select()          // 创建选择条件
  └── alloc_qep_tab()            // 分配执行计划表
```

## JOIN算法选择机制

### 1. 支持的JOIN算法

MySQL支持多种JOIN算法，优化器会根据数据特征和查询条件选择最适合的算法：

#### 1.1 嵌套循环连接 (Nested Loop Join)

**适用场景**:
- 小表驱动大表
- 内表有合适的索引
- 连接条件选择性高

**实现位置**: `sql/sql_executor.cc`

```cpp
// 简单嵌套循环连接
int nested_loop_join(JOIN_TAB *join_tab) {
  JOIN_TAB *outer_tab = join_tab;
  JOIN_TAB *inner_tab = join_tab + 1;
  
  // 外层循环：扫描外表
  while (outer_tab->read_next_row()) {
    // 内层循环：根据连接条件查找内表匹配行
    if (inner_tab->find_matching_rows(outer_tab->current_row())) {
      // 处理匹配的行
      process_matched_rows(outer_tab, inner_tab);
    }
  }
  
  return 0;
}
```

#### 1.2 块嵌套循环连接 (Block Nested Loop Join)

**适用场景**:
- 内表没有合适的索引
- 需要减少内表的扫描次数
- 有足够的内存缓冲区

**实现位置**: `sql/sql_join_buffer.cc`

```cpp
class JOIN_CACHE {
private:
  uchar *buff;                    // 缓冲区
  uint buff_size;                 // 缓冲区大小
  uint records_in_cache;          // 缓存中的记录数
  
public:
  // 将外表记录加入缓存
  bool put_record() {
    if (buff_size - used_space < record_length) {
      return false;  // 缓冲区已满
    }
    
    // 将当前记录写入缓冲区
    write_record_to_buffer();
    records_in_cache++;
    return true;
  }
  
  // 使用缓存中的记录与内表进行连接
  int join_matching_records() {
    for (uint i = 0; i < records_in_cache; i++) {
      restore_record(i);
      // 扫描内表查找匹配记录
      scan_inner_table_for_matches();
    }
    return 0;
  }
};
```

#### 1.3 哈希连接 (Hash Join) - MySQL 8.0新增

**适用场景**:
- 等值连接条件
- 内表较小，可以构建哈希表
- 没有合适的索引

**实现位置**: `sql/hash_join.cc`

```cpp
class HashJoinIterator {
private:
  hash_map<string, vector<row_t>> hash_table;
  
public:
  // 构建阶段：将内表数据构建成哈希表
  bool build_hash_table(TABLE *inner_table) {
    while (inner_table->read_next_row()) {
      string key = extract_join_key(inner_table->current_row());
      hash_table[key].push_back(inner_table->current_row());
    }
    return true;
  }
  
  // 探测阶段：用外表记录探测哈希表
  bool probe_hash_table(TABLE *outer_table) {
    while (outer_table->read_next_row()) {
      string key = extract_join_key(outer_table->current_row());
      auto it = hash_table.find(key);
      if (it != hash_table.end()) {
        // 找到匹配记录
        for (const auto& inner_row : it->second) {
          output_joined_row(outer_table->current_row(), inner_row);
        }
      }
    }
    return true;
  }
};
```

### 2. JOIN算法选择策略

**选择函数**: `choose_join_algorithm()`
**位置**: `sql/sql_optimizer.cc`

```cpp
enum join_algorithm choose_join_algorithm(JOIN_TAB *outer_tab, JOIN_TAB *inner_tab) {
  // 1. 检查是否有等值连接条件
  if (has_equi_join_condition(outer_tab, inner_tab)) {
    
    // 2. 检查内表是否有合适的索引
    if (inner_tab->has_suitable_index()) {
      return NESTED_LOOP_JOIN;
    }
    
    // 3. 检查是否适合哈希连接
    if (can_use_hash_join(outer_tab, inner_tab)) {
      double hash_cost = calculate_hash_join_cost(outer_tab, inner_tab);
      double bnl_cost = calculate_bnl_cost(outer_tab, inner_tab);
      
      if (hash_cost < bnl_cost) {
        return HASH_JOIN;
      }
    }
    
    // 4. 默认使用块嵌套循环连接
    return BLOCK_NESTED_LOOP_JOIN;
  }
  
  // 5. 非等值连接只能使用嵌套循环
  return NESTED_LOOP_JOIN;
}
```

### 3. JOIN顺序优化

#### 3.1 动态规划算法

**函数**: `optimize_join_order()`
**位置**: `sql/sql_optimizer.cc`

```cpp
// 使用动态规划选择最优JOIN顺序
double optimize_join_order(JOIN *join) {
  uint table_count = join->table_count;
  
  // dp[mask] 表示访问mask表示的表集合的最小成本
  vector<double> dp(1 << table_count, DBL_MAX);
  vector<uint> best_order(1 << table_count);
  
  // 初始化：单表访问成本
  for (uint i = 0; i < table_count; i++) {
    uint mask = 1 << i;
    dp[mask] = calculate_table_scan_cost(&join->join_tab[i]);
    best_order[mask] = i;
  }
  
  // 动态规划：计算多表连接的最优成本
  for (uint size = 2; size <= table_count; size++) {
    for (uint mask = 0; mask < (1 << table_count); mask++) {
      if (__builtin_popcount(mask) != size) continue;
      
      // 枚举所有可能的分割点
      for (uint submask = mask; submask > 0; submask = (submask - 1) & mask) {
        if (submask == mask) continue;
        
        uint complement = mask ^ submask;
        double cost = dp[submask] + dp[complement] + 
                     calculate_join_cost(submask, complement);
        
        if (cost < dp[mask]) {
          dp[mask] = cost;
          best_order[mask] = encode_join_order(submask, complement);
        }
      }
    }
  }
  
  // 重构最优JOIN顺序
  reconstruct_join_order(join, best_order[(1 << table_count) - 1]);
  
  return dp[(1 << table_count) - 1];
}
```

#### 3.2 贪心算法

对于表数量较多的情况，使用贪心算法避免指数级复杂度：

```cpp
// 贪心算法选择JOIN顺序
void greedy_join_order(JOIN *join) {
  vector<bool> used(join->table_count, false);
  vector<uint> join_order;
  
  // 选择最小的表作为起始表
  uint current_table = find_smallest_table(join);
  used[current_table] = true;
  join_order.push_back(current_table);
  
  // 贪心选择下一个表
  for (uint i = 1; i < join->table_count; i++) {
    uint best_table = UINT_MAX;
    double best_cost = DBL_MAX;
    
    for (uint j = 0; j < join->table_count; j++) {
      if (used[j]) continue;
      
      double cost = calculate_incremental_join_cost(join_order, j);
      if (cost < best_cost) {
        best_cost = cost;
        best_table = j;
      }
    }
    
    used[best_table] = true;
    join_order.push_back(best_table);
  }
  
  // 应用选择的JOIN顺序
  apply_join_order(join, join_order);
}
```

## 索引选择策略

### 1. 索引选择框架

**函数**: `best_access_path()`
**位置**: `sql/sql_optimizer.cc`

```cpp
void best_access_path(JOIN_TAB *tab) {
  TABLE *table = tab->table;
  double best_cost = DBL_MAX;
  uint best_key = MAX_KEY;
  
  // 1. 考虑全表扫描
  double scan_cost = calculate_table_scan_cost(tab);
  if (scan_cost < best_cost) {
    best_cost = scan_cost;
    tab->type = JT_ALL;  // 全表扫描
  }
  
  // 2. 考虑所有可用的索引
  for (uint key_no = 0; key_no < table->s->keys; key_no++) {
    if (!table->keys_in_use_for_query.is_set(key_no)) continue;
    
    // 计算使用该索引的成本
    double index_cost = calculate_index_cost(tab, key_no);
    
    if (index_cost < best_cost) {
      best_cost = index_cost;
      best_key = key_no;
      tab->type = determine_access_type(key_no);
    }
  }
  
  // 3. 设置最优访问路径
  if (best_key != MAX_KEY) {
    tab->ref.key = best_key;
    tab->ref.key_length = calculate_key_length(table, best_key);
  }
  
  tab->read_time = best_cost;
}
```

### 2. 索引类型和访问方法

#### 2.1 索引访问类型

```cpp
enum join_type {
  JT_UNKNOWN = -1,
  JT_SYSTEM = 0,      // 系统表（只有一行）
  JT_CONST,           // 常量表（主键或唯一索引等值查询）
  JT_EQ_REF,          // 唯一索引等值查询
  JT_REF,             // 非唯一索引等值查询
  JT_FULLTEXT,        // 全文索引
  JT_REF_OR_NULL,     // 索引查询包含NULL值
  JT_INDEX_MERGE,     // 索引合并
  JT_UNIQUE_SUBQUERY, // 唯一子查询
  JT_INDEX_SUBQUERY,  // 索引子查询
  JT_RANGE,           // 范围查询
  JT_INDEX,           // 索引扫描
  JT_ALL              // 全表扫描
};
```

#### 2.2 访问类型选择逻辑

```cpp
enum join_type determine_access_type(JOIN_TAB *tab, uint key_no) {
  TABLE *table = tab->table;
  KEY *key_info = &table->key_info[key_no];
  
  // 1. 检查是否为常量表访问
  if (tab->const_keys.is_set(key_no)) {
    if (key_info->flags & HA_NOSAME) {
      return JT_CONST;    // 唯一索引常量访问
    }
  }
  
  // 2. 检查等值引用
  if (tab->eq_ref_keys.is_set(key_no)) {
    return JT_EQ_REF;     // 唯一索引等值引用
  }
  
  // 3. 检查普通引用
  if (tab->ref_keys.is_set(key_no)) {
    return JT_REF;        // 非唯一索引引用
  }
  
  // 4. 检查范围查询
  if (tab->range_keys.is_set(key_no)) {
    return JT_RANGE;      // 范围查询
  }
  
  // 5. 默认为索引扫描
  return JT_INDEX;        // 索引扫描
}
```

### 3. 范围查询优化

**位置**: `sql/opt_range.cc`

#### 3.1 范围条件分析

```cpp
class QUICK_RANGE_SELECT {
private:
  QUICK_RANGE *ranges;    // 范围数组
  uint range_count;       // 范围数量
  
public:
  // 构建范围查询计划
  static QUICK_RANGE_SELECT* get_quick_select(
    PARAM *param, uint idx, SEL_ARG *tree) {
    
    // 1. 分析范围条件
    vector<QUICK_RANGE*> range_list;
    build_range_list(tree, &range_list);
    
    // 2. 估算范围查询成本
    double cost = estimate_range_cost(param, idx, range_list);
    
    // 3. 创建范围查询对象
    if (cost < param->table->file->scan_time()) {
      return new QUICK_RANGE_SELECT(param, idx, range_list);
    }
    
    return nullptr;
  }
  
  // 执行范围查询
  int get_next() {
    while (current_range < range_count) {
      if (file->read_range_next() == 0) {
        return 0;  // 找到记录
      }
      
      // 当前范围结束，移动到下一个范围
      current_range++;
      if (current_range < range_count) {
        file->read_range_first(ranges[current_range]);
      }
    }
    
    return HA_ERR_END_OF_FILE;
  }
};
```

#### 3.2 索引合并优化

```cpp
// 索引合并：使用多个索引的结果进行合并
class QUICK_INDEX_MERGE_SELECT {
private:
  vector<QUICK_SELECT_I*> quick_selects;  // 多个索引查询
  Unique *unique;                         // 去重结构
  
public:
  // 执行索引合并
  int get_next() {
    // 1. 从所有索引查询中获取rowid
    for (auto& quick : quick_selects) {
      while (quick->get_next() == 0) {
        // 将rowid加入去重结构
        unique->unique_add(quick->last_rowid);
      }
    }
    
    // 2. 对rowid进行排序和去重
    unique->get(table);
    
    // 3. 按rowid顺序读取完整记录
    return read_next_from_unique();
  }
};
```

## 执行计划树构建

### 1. 执行计划表示

#### 1.1 QEP_TAB结构

```cpp
// 查询执行计划表 (Query Execution Plan Table)
class QEP_TAB {
public:
  TABLE *table;                   // 物理表
  QUICK_SELECT_I *quick;          // 快速选择方法
  Item *condition;                // 过滤条件
  
  // 访问方法信息
  enum join_type type;            // 访问类型
  uint ref_key;                   // 使用的索引
  store_key **ref_array;          // 索引键值
  
  // 成本信息
  double read_time;               // 读取时间
  ha_rows records;                // 预估记录数
  
  // 执行方法
  Next_select_func next_select;   // 下一步执行函数
  READ_RECORD read_record;        // 记录读取方法
};
```

#### 1.2 执行计划构建

```cpp
// 构建查询执行计划
bool JOIN::make_join_plan() {
  // 1. 分配QEP_TAB数组
  if (!(qep_tab = new QEP_TAB[table_count])) {
    return true;  // 内存分配失败
  }
  
  // 2. 为每个表构建执行计划
  for (uint i = 0; i < table_count; i++) {
    QEP_TAB *tab = &qep_tab[i];
    JOIN_TAB *join_tab = &this->join_tab[i];
    
    // 复制基本信息
    tab->table = join_tab->table;
    tab->type = join_tab->type;
    tab->condition = join_tab->select_cond;
    
    // 设置访问方法
    setup_access_method(tab, join_tab);
    
    // 设置执行函数
    setup_execution_method(tab);
  }
  
  // 3. 设置表间的连接关系
  setup_join_execution_plan();
  
  return false;
}
```

### 2. 执行方法设置

#### 2.1 记录读取方法

```cpp
void setup_read_record(QEP_TAB *tab) {
  READ_RECORD *info = &tab->read_record;
  TABLE *table = tab->table;
  
  switch (tab->type) {
    case JT_SYSTEM:
    case JT_CONST:
      // 常量表：直接读取
      info->read_record = rr_quick;
      break;
      
    case JT_EQ_REF:
    case JT_REF:
      // 索引引用：使用索引查找
      info->read_record = rr_index_first;
      break;
      
    case JT_RANGE:
      // 范围查询：使用快速选择
      info->read_record = rr_quick;
      break;
      
    case JT_INDEX:
      // 索引扫描：顺序扫描索引
      info->read_record = rr_index_first;
      break;
      
    case JT_ALL:
    default:
      // 全表扫描：顺序扫描表
      info->read_record = rr_sequential;
      break;
  }
}
```

#### 2.2 连接执行方法

```cpp
void setup_join_execution_plan(JOIN *join) {
  QEP_TAB *tab = join->qep_tab;
  
  for (uint i = 0; i < join->table_count; i++) {
    if (i == join->table_count - 1) {
      // 最后一个表：输出结果
      tab[i].next_select = end_send;
    } else {
      // 中间表：继续下一个表的处理
      tab[i].next_select = sub_select;
    }
    
    // 设置特殊的执行方法
    if (tab[i].quick) {
      tab[i].next_select = sub_select_quick;
    }
    
    if (tab[i].condition) {
      tab[i].next_select = sub_select_cond;
    }
  }
}
```

### 3. 执行计划优化

#### 3.1 排序优化

```cpp
// 检查是否可以利用索引避免排序
bool test_if_skip_sort_order(QEP_TAB *tab, ORDER *order) {
  TABLE *table = tab->table;
  
  // 1. 检查当前访问方法是否已经有序
  if (tab->type == JT_INDEX || tab->type == JT_RANGE) {
    KEY *key_info = &table->key_info[tab->ref_key];
    
    // 2. 检查索引列是否匹配ORDER BY列
    if (match_index_to_order(key_info, order)) {
      // 可以跳过排序
      tab->skip_sort = true;
      return true;
    }
  }
  
  return false;
}
```

#### 3.2 临时表优化

```cpp
// 决定是否需要临时表
bool need_tmp_table(JOIN *join) {
  // 1. 有GROUP BY但没有ORDER BY
  if (join->group_list && !join->order) {
    return true;
  }
  
  // 2. 有DISTINCT
  if (join->select_distinct) {
    return true;
  }
  
  // 3. 有复杂的聚合函数
  if (join->sum_funcs && has_complex_aggregation(join)) {
    return true;
  }
  
  // 4. 子查询需要物化
  if (join->select_lex->is_subquery() && need_materialization(join)) {
    return true;
  }
  
  return false;
}
```

## 成本估算详解

### 1. 表扫描成本

```cpp
double calculate_table_scan_cost(JOIN_TAB *tab) {
  TABLE *table = tab->table;
  ha_rows records = table->file->stats.records;
  
  // IO成本：读取所有数据页
  double io_cost = table->file->scan_time();
  
  // CPU成本：处理所有记录
  double cpu_cost = records * server_cost_constants.row_evaluate_cost;
  
  // 条件过滤成本
  double filter_cost = 0;
  if (tab->select_cond) {
    filter_cost = records * server_cost_constants.row_evaluate_cost * 0.1;
  }
  
  return io_cost + cpu_cost + filter_cost;
}
```

### 2. 索引访问成本

```cpp
double calculate_index_cost(JOIN_TAB *tab, uint key_no) {
  TABLE *table = tab->table;
  KEY *key_info = &table->key_info[key_no];
  
  // 估算通过索引访问的记录数
  ha_rows index_records = estimate_index_records(tab, key_no);
  
  // 索引查找成本
  double seek_cost = server_cost_constants.disk_seek_base_cost;
  
  // 索引读取成本
  double index_read_cost = index_records * 
    server_cost_constants.disk_seek_base_cost / key_info->rec_per_key[0];
  
  // 数据页读取成本（如果需要回表）
  double data_read_cost = 0;
  if (need_table_access(tab, key_no)) {
    data_read_cost = index_records * table->file->read_time(key_no, 1, 1);
  }
  
  // CPU处理成本
  double cpu_cost = index_records * server_cost_constants.row_evaluate_cost;
  
  return seek_cost + index_read_cost + data_read_cost + cpu_cost;
}
```

### 3. JOIN成本估算

```cpp
double calculate_join_cost(JOIN_TAB *outer_tab, JOIN_TAB *inner_tab) {
  ha_rows outer_records = outer_tab->records;
  ha_rows inner_records = inner_tab->records;
  
  double join_cost = 0;
  
  switch (inner_tab->type) {
    case JT_EQ_REF:
      // 唯一索引查找：每个外表记录对应一次索引查找
      join_cost = outer_records * server_cost_constants.disk_seek_base_cost;
      break;
      
    case JT_REF:
      // 非唯一索引查找：考虑索引选择性
      double selectivity = 1.0 / inner_tab->table->key_info[inner_tab->ref_key].rec_per_key[0];
      join_cost = outer_records * inner_records * selectivity * 
                  server_cost_constants.row_evaluate_cost;
      break;
      
    case JT_ALL:
      // 全表扫描：嵌套循环成本
      join_cost = outer_records * inner_records * 
                  server_cost_constants.row_evaluate_cost;
      break;
      
    default:
      join_cost = outer_records * inner_records * 
                  server_cost_constants.row_evaluate_cost * 0.5;
      break;
  }
  
  return join_cost;
}
```

## 执行计划示例分析

### 1. 简单查询执行计划

```sql
SELECT * FROM users WHERE age > 25 AND city = 'Beijing';
```

**执行计划生成过程**:

1. **索引分析**:
   - 检查age列索引：范围查询，选择性中等
   - 检查city列索引：等值查询，选择性高
   - 检查(city, age)复合索引：最优选择

2. **访问路径选择**:
   ```cpp
   // 比较不同访问路径的成本
   double full_scan_cost = calculate_table_scan_cost(users_tab);
   double age_index_cost = calculate_index_cost(users_tab, age_index);
   double city_index_cost = calculate_index_cost(users_tab, city_index);
   double compound_index_cost = calculate_index_cost(users_tab, city_age_index);
   
   // 选择成本最低的访问路径
   if (compound_index_cost < min(full_scan_cost, age_index_cost, city_index_cost)) {
     users_tab->type = JT_RANGE;
     users_tab->ref_key = city_age_index;
   }
   ```

3. **最终执行计划**:
   ```
   QEP_TAB[0]:
     table: users
     type: JT_RANGE
     key: city_age_index
     condition: age > 25 AND city = 'Beijing'
     next_select: end_send
   ```

### 2. 多表连接执行计划

```sql
SELECT u.name, o.total 
FROM users u 
JOIN orders o ON u.id = o.user_id 
WHERE u.city = 'Beijing' AND o.status = 'completed';
```

**执行计划生成过程**:

1. **表访问路径选择**:
   ```cpp
   // users表：使用city索引
   users_tab->type = JT_REF;
   users_tab->ref_key = city_index;
   
   // orders表：使用user_id索引进行连接
   orders_tab->type = JT_REF;
   orders_tab->ref_key = user_id_index;
   ```

2. **JOIN顺序优化**:
   ```cpp
   // 比较两种JOIN顺序的成本
   double cost1 = calculate_join_cost(users_tab, orders_tab);  // users -> orders
   double cost2 = calculate_join_cost(orders_tab, users_tab);  // orders -> users
   
   if (cost1 < cost2) {
     // 选择users作为驱动表
     join_order = {users_tab, orders_tab};
   }
   ```

3. **最终执行计划**:
   ```
   QEP_TAB[0]:  // 驱动表
     table: users
     type: JT_REF
     key: city_index
     condition: city = 'Beijing'
     next_select: sub_select
   
   QEP_TAB[1]:  // 被驱动表
     table: orders
     type: JT_REF
     key: user_id_index
     condition: status = 'completed'
     next_select: end_send
   ```

## 学习要点总结

### 1. 执行计划生成核心概念
- **访问路径选择**: 为每个表选择最优的数据访问方法
- **JOIN算法选择**: 根据数据特征选择合适的连接算法
- **JOIN顺序优化**: 通过动态规划或贪心算法确定最优连接顺序

### 2. 关键优化策略
- **索引优先**: 优先使用索引访问，避免全表扫描
- **小表驱动**: 使用小表作为驱动表，减少连接成本
- **条件下推**: 尽早应用过滤条件，减少数据传输

### 3. 成本模型要素
- **IO成本**: 磁盘读取的主要开销
- **CPU成本**: 记录处理和条件评估的开销
- **内存成本**: 临时表和缓冲区的开销

### 4. 执行计划表示
- **QEP_TAB**: 查询执行计划的核心数据结构
- **访问类型**: 不同的表访问方法和特征
- **执行函数**: 具体的记录读取和处理方法

## 深入学习建议

1. **使用EXPLAIN分析**: 通过EXPLAIN命令观察不同查询的执行计划
2. **开启优化器跟踪**: 使用optimizer_trace查看优化器的决策过程
3. **性能测试对比**: 分析不同执行计划的实际性能差异
4. **源码调试跟踪**: 通过GDB跟踪执行计划生成的完整过程

## 相关文件索引

### 核心实现文件
- `sql/sql_optimizer.cc`: 优化器主逻辑和执行计划生成
- `sql/opt_range.cc`: 范围查询和索引选择优化
- `sql/sql_executor.cc`: 执行计划执行和JOIN算法实现
- `sql/sql_join_buffer.cc`: 块嵌套循环连接实现

### 数据结构定义
- `sql/sql_select.h`: JOIN、QEP_TAB等核心结构定义
- `sql/sql_class.h`: 查询上下文和执行状态
- `sql/handler.h`: 存储引擎接口和统计信息

### 成本模型相关
- `sql/opt_costmodel.cc`: 成本模型实现
- `sql/opt_costmodel.h`: 成本常量和接口定义