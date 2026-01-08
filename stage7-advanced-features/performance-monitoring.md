# MySQL性能监控系统分析

## 学习目标

深入理解MySQL的性能监控系统，特别是Performance Schema的架构设计、统计信息收集机制和性能指标体系，掌握MySQL性能监控的实现原理和使用方法。

## 核心概念

### 1. 性能监控系统概述

MySQL提供了多层次的性能监控机制：

```
应用层监控
    ↓
SQL层监控 (Performance Schema)
    ↓
存储引擎层监控 (InnoDB监控)
    ↓
系统层监控 (OS指标)
```

### 2. 监控系统的核心组件

- **Performance Schema**: 运行时性能监控框架
- **Information Schema**: 元数据信息查询接口
- **InnoDB监控**: 存储引擎级别的性能指标
- **慢查询日志**: SQL执行性能记录
- **错误日志**: 系统错误和警告信息

## Performance Schema架构分析

### 1. Performance Schema设计理念

**位置**: `storage/perfschema/`

Performance Schema是一个存储引擎，专门用于收集和展示MySQL服务器的性能数据。

**设计原则**:
- 最小化性能开销
- 运行时动态配置
- 标准化的监控接口
- 细粒度的性能数据

### 2. 核心架构组件

```cpp
// Performance Schema的核心架构
class PFS_engine_table {
  // 表定义和数据访问接口
  virtual int rnd_init(bool scan) = 0;
  virtual int rnd_next() = 0;
  virtual int rnd_pos(const void *pos) = 0;
  virtual void reset_position() = 0;
};

// 性能数据收集器
class PFS_instr_class {
  PFS_instr_type m_type;        // 监控类型
  const char *m_name;           // 监控名称
  uint m_name_length;           // 名称长度
  bool m_enabled;               // 是否启用
  bool m_timed;                 // 是否计时
};
```

### 3. 监控对象分类

**关键文件**: `storage/perfschema/pfs_instr_class.h`

```cpp
enum PFS_instr_type {
  PFS_INSTR_TYPE_MUTEX,         // 互斥锁监控
  PFS_INSTR_TYPE_RWLOCK,        // 读写锁监控
  PFS_INSTR_TYPE_COND,          // 条件变量监控
  PFS_INSTR_TYPE_THREAD,        // 线程监控
  PFS_INSTR_TYPE_FILE,          // 文件I/O监控
  PFS_INSTR_TYPE_SOCKET,        // 网络I/O监控
  PFS_INSTR_TYPE_TABLE,         // 表访问监控
  PFS_INSTR_TYPE_STAGE,         // 执行阶段监控
  PFS_INSTR_TYPE_STATEMENT,     // SQL语句监控
  PFS_INSTR_TYPE_TRANSACTION,   // 事务监控
  PFS_INSTR_TYPE_MEMORY,        // 内存使用监控
  PFS_INSTR_TYPE_METADATA,      // 元数据锁监控
  PFS_INSTR_TYPE_IDLE           // 空闲等待监控
};
```

### 4. 数据收集机制

```cpp
// 性能事件记录结构
class PFS_events_waits {
  ulonglong m_timer_start;      // 开始时间
  ulonglong m_timer_end;        // 结束时间
  ulonglong m_timer_wait;       // 等待时间
  uint m_object_type;           // 对象类型
  const char *m_object_name;    // 对象名称
  PFS_events_waits *m_nesting_event; // 嵌套事件
  
  // 事件状态
  enum_event_state m_state;     // 事件状态
  uint m_flags;                 // 事件标志
};

// 统计数据聚合
class PFS_single_stat {
  ulonglong m_count;            // 事件计数
  ulonglong m_sum;              // 总时间
  ulonglong m_min;              // 最小时间
  ulonglong m_max;              // 最大时间
  
  void aggregate(const PFS_single_stat *stat) {
    m_count += stat->m_count;
    m_sum += stat->m_sum;
    if (stat->m_min < m_min) m_min = stat->m_min;
    if (stat->m_max > m_max) m_max = stat->m_max;
  }
};
```

## 统计信息收集机制

### 1. 监控点插桩

**关键宏定义**: `include/mysql/psi/`

```cpp
// 互斥锁监控插桩
#define mysql_mutex_lock(M) \
  inline_mysql_mutex_lock(M, __FILE__, __LINE__)

static inline int inline_mysql_mutex_lock(
  mysql_mutex_t *that,
  const char *src_file, uint src_line) {
  
  // 开始性能监控
  PSI_mutex_locker *locker = PSI_MUTEX_CALL(start_mutex_wait)(
    &state, that->p_psi, PSI_MUTEX_LOCK, src_file, src_line);
  
  // 执行实际的锁操作
  int result = pthread_mutex_lock(&that->m_mutex);
  
  // 结束性能监控
  if (locker != NULL) {
    PSI_MUTEX_CALL(end_mutex_wait)(locker, result);
  }
  
  return result;
}
```

### 2. 文件I/O监控

```cpp
// 文件操作监控
class PFS_file_stat {
  PFS_byte_stat m_read_stat;    // 读取统计
  PFS_byte_stat m_write_stat;   // 写入统计
  PFS_single_stat m_misc_stat;  // 其他操作统计
  
  void aggregate_io(PFS_file_io_stat *stat, uint operation_type) {
    switch (operation_type) {
      case PSI_FILE_READ:
        m_read_stat.aggregate(&stat->m_read);
        break;
      case PSI_FILE_WRITE:
        m_write_stat.aggregate(&stat->m_write);
        break;
      default:
        m_misc_stat.aggregate(&stat->m_misc);
        break;
    }
  }
};

// 文件I/O事件记录
File mysql_file_open(PSI_file_key key, const char *filename,
                     int flags, int mode, myf MyFlags) {
  // 开始文件打开监控
  PSI_file_locker *locker = PSI_FILE_CALL(get_thread_file_name_locker)(
    &state, key, PSI_FILE_OPEN, filename, &locker);
  
  // 执行文件打开操作
  File file = my_open(filename, flags, mode, MyFlags);
  
  // 结束监控并记录结果
  if (locker != NULL) {
    PSI_FILE_CALL(end_file_open_wait_and_bind_to_descriptor)(
      locker, file);
  }
  
  return file;
}
```

### 3. SQL语句监控

```cpp
// SQL语句执行监控
class PFS_statement_stat {
  PFS_single_stat m_timer1_stat;     // 执行时间统计
  PFS_single_stat m_lock_time_stat;  // 锁等待时间统计
  
  ulonglong m_rows_affected;         // 影响行数
  ulonglong m_rows_sent;             // 返回行数
  ulonglong m_rows_examined;         // 扫描行数
  ulonglong m_created_tmp_disk_tables; // 临时磁盘表数
  ulonglong m_created_tmp_tables;    // 临时表数
  ulonglong m_select_full_join;      // 全表连接数
  ulonglong m_select_full_range_join; // 范围连接数
  ulonglong m_select_range;          // 范围查询数
  ulonglong m_select_range_check;    // 范围检查数
  ulonglong m_select_scan;           // 全表扫描数
  ulonglong m_sort_merge_passes;     // 排序合并次数
  ulonglong m_sort_range;            // 范围排序数
  ulonglong m_sort_rows;             // 排序行数
  ulonglong m_sort_scan;             // 排序扫描数
  ulonglong m_no_index_used;         // 未使用索引数
  ulonglong m_no_good_index_used;    // 未使用好索引数
};

// SQL语句监控插桩
PSI_statement_locker* pfs_start_statement_v1(
  PSI_statement_locker_state *state,
  PSI_statement_key key,
  const char *db, uint db_length,
  const char *src_file, uint src_line) {
  
  // 创建语句监控器
  PFS_statement_locker *pfs_locker = new PFS_statement_locker();
  pfs_locker->m_timer_start = get_timer_raw_value_and_function(
    statement_timer, &pfs_locker->m_timer_function);
  
  return reinterpret_cast<PSI_statement_locker*>(pfs_locker);
}
```

### 4. 内存使用监控

```cpp
// 内存分配监控
class PFS_memory_stat {
  volatile int64 m_alloc_count;      // 分配次数
  volatile int64 m_free_count;       // 释放次数
  volatile int64 m_alloc_size;       // 分配大小
  volatile int64 m_free_size;        // 释放大小
  volatile int64 m_current_count;    // 当前分配数
  volatile int64 m_current_size;     // 当前分配大小
  volatile int64 m_high_count;       // 最高分配数
  volatile int64 m_high_size;        // 最高分配大小
  
  void count_alloc(size_t size) {
    PFS_atomic::add_s64(&m_alloc_count, 1);
    PFS_atomic::add_s64(&m_alloc_size, size);
    int64 current_count = PFS_atomic::add_s64(&m_current_count, 1);
    int64 current_size = PFS_atomic::add_s64(&m_current_size, size);
    
    // 更新高水位标记
    if (current_count > m_high_count) {
      m_high_count = current_count;
    }
    if (current_size > m_high_size) {
      m_high_size = current_size;
    }
  }
};
```

## 性能指标设计

### 1. 核心性能表

**关键表结构**: `storage/perfschema/table_*.cc`

#### events_waits_current
```sql
-- 当前等待事件
CREATE TABLE events_waits_current (
  THREAD_ID BIGINT UNSIGNED NOT NULL,
  EVENT_ID BIGINT UNSIGNED NOT NULL,
  END_EVENT_ID BIGINT UNSIGNED,
  EVENT_NAME VARCHAR(128) NOT NULL,
  SOURCE VARCHAR(64),
  TIMER_START BIGINT UNSIGNED,
  TIMER_END BIGINT UNSIGNED,
  TIMER_WAIT BIGINT UNSIGNED,
  SPINS INTEGER UNSIGNED,
  OBJECT_SCHEMA VARCHAR(64),
  OBJECT_NAME VARCHAR(512),
  INDEX_NAME VARCHAR(64),
  OBJECT_TYPE VARCHAR(64),
  OBJECT_INSTANCE_BEGIN BIGINT UNSIGNED NOT NULL,
  NESTING_EVENT_ID BIGINT UNSIGNED,
  NESTING_EVENT_TYPE ENUM('TRANSACTION','STATEMENT','STAGE','WAIT'),
  OPERATION VARCHAR(32) NOT NULL,
  NUMBER_OF_BYTES BIGINT,
  FLAGS INTEGER UNSIGNED
);
```

#### events_statements_summary_by_digest
```sql
-- SQL语句摘要统计
CREATE TABLE events_statements_summary_by_digest (
  SCHEMA_NAME VARCHAR(64),
  DIGEST VARCHAR(32),
  DIGEST_TEXT LONGTEXT,
  COUNT_STAR BIGINT UNSIGNED NOT NULL,
  SUM_TIMER_WAIT BIGINT UNSIGNED NOT NULL,
  MIN_TIMER_WAIT BIGINT UNSIGNED NOT NULL,
  AVG_TIMER_WAIT BIGINT UNSIGNED NOT NULL,
  MAX_TIMER_WAIT BIGINT UNSIGNED NOT NULL,
  SUM_LOCK_TIME BIGINT UNSIGNED NOT NULL,
  SUM_ERRORS BIGINT UNSIGNED NOT NULL,
  SUM_WARNINGS BIGINT UNSIGNED NOT NULL,
  SUM_ROWS_AFFECTED BIGINT UNSIGNED NOT NULL,
  SUM_ROWS_SENT BIGINT UNSIGNED NOT NULL,
  SUM_ROWS_EXAMINED BIGINT UNSIGNED NOT NULL,
  SUM_CREATED_TMP_DISK_TABLES BIGINT UNSIGNED NOT NULL,
  SUM_CREATED_TMP_TABLES BIGINT UNSIGNED NOT NULL,
  SUM_SELECT_FULL_JOIN BIGINT UNSIGNED NOT NULL,
  SUM_SELECT_FULL_RANGE_JOIN BIGINT UNSIGNED NOT NULL,
  SUM_SELECT_RANGE BIGINT UNSIGNED NOT NULL,
  SUM_SELECT_RANGE_CHECK BIGINT UNSIGNED NOT NULL,
  SUM_SELECT_SCAN BIGINT UNSIGNED NOT NULL,
  SUM_SORT_MERGE_PASSES BIGINT UNSIGNED NOT NULL,
  SUM_SORT_RANGE BIGINT UNSIGNED NOT NULL,
  SUM_SORT_ROWS BIGINT UNSIGNED NOT NULL,
  SUM_SORT_SCAN BIGINT UNSIGNED NOT NULL,
  SUM_NO_INDEX_USED BIGINT UNSIGNED NOT NULL,
  SUM_NO_GOOD_INDEX_USED BIGINT UNSIGNED NOT NULL,
  FIRST_SEEN TIMESTAMP NOT NULL DEFAULT '0000-00-00 00:00:00',
  LAST_SEEN TIMESTAMP NOT NULL DEFAULT '0000-00-00 00:00:00'
);
```

### 2. 监控配置管理

```cpp
// 监控配置表
class PFS_setup_instrument {
  char m_name[PFS_MAX_INFO_NAME_LENGTH];  // 监控项名称
  uint m_name_length;                     // 名称长度
  bool m_enabled;                         // 是否启用
  bool m_timed;                          // 是否计时
  
  // 配置更新接口
  static int update_row(TABLE *table, const unsigned char *old_buf,
                       unsigned char *new_buf, Field **fields);
};

// 消费者配置
class PFS_setup_consumer {
  char m_name[PFS_MAX_INFO_NAME_LENGTH];  // 消费者名称
  uint m_name_length;                     // 名称长度
  bool m_enabled;                         // 是否启用
  
  // 消费者层次结构
  enum consumer_class {
    CONSUMER_GLOBAL_INSTRUMENTATION,      // 全局监控
    CONSUMER_THREAD_INSTRUMENTATION,     // 线程监控
    CONSUMER_EVENTS_WAITS_CURRENT,       // 当前等待事件
    CONSUMER_EVENTS_WAITS_HISTORY,       // 等待事件历史
    CONSUMER_EVENTS_WAITS_HISTORY_LONG,  // 等待事件长历史
    CONSUMER_EVENTS_STAGES_CURRENT,      // 当前阶段事件
    CONSUMER_EVENTS_STAGES_HISTORY,      // 阶段事件历史
    CONSUMER_EVENTS_STAGES_HISTORY_LONG, // 阶段事件长历史
    CONSUMER_EVENTS_STATEMENTS_CURRENT,  // 当前语句事件
    CONSUMER_EVENTS_STATEMENTS_HISTORY,  // 语句事件历史
    CONSUMER_EVENTS_STATEMENTS_HISTORY_LONG, // 语句事件长历史
    CONSUMER_EVENTS_TRANSACTIONS_CURRENT, // 当前事务事件
    CONSUMER_EVENTS_TRANSACTIONS_HISTORY, // 事务事件历史
    CONSUMER_EVENTS_TRANSACTIONS_HISTORY_LONG // 事务事件长历史
  };
};
```

### 3. 性能数据聚合

```cpp
// 多维度统计聚合
class PFS_table_stat {
  PFS_table_io_stat m_stat;            // I/O统计
  PFS_table_lock_stat m_lock_stat;     // 锁统计
  
  void aggregate_io(uint operation_type, uint count, ulonglong sum_timer) {
    switch (operation_type) {
      case PSI_TABLE_FETCH_ROW:
        m_stat.m_all_read.aggregate_counted_value(count, sum_timer);
        break;
      case PSI_TABLE_WRITE_ROW:
        m_stat.m_all_write.aggregate_counted_value(count, sum_timer);
        break;
      case PSI_TABLE_UPDATE_ROW:
        m_stat.m_all_write.aggregate_counted_value(count, sum_timer);
        break;
      case PSI_TABLE_DELETE_ROW:
        m_stat.m_all_write.aggregate_counted_value(count, sum_timer);
        break;
    }
  }
};

// 按用户聚合统计
class PFS_user_stat {
  PFS_connection_stat m_connection_stat; // 连接统计
  PFS_statement_stat m_statement_stat;   // 语句统计
  PFS_transaction_stat m_transaction_stat; // 事务统计
  
  void aggregate_stats(const PFS_thread *thread) {
    m_connection_stat.aggregate_from(thread);
    m_statement_stat.aggregate_from(thread);
    m_transaction_stat.aggregate_from(thread);
  }
};
```

## InnoDB性能监控

### 1. InnoDB监控表

**关键文件**: `storage/innobase/handler/i_s.cc`

```cpp
// InnoDB状态监控
static ST_FIELD_INFO innodb_trx_fields_info[] = {
  {STRUCT_FLD(field_name, "trx_id"),
   STRUCT_FLD(field_length, TRX_ID_MAX_LEN + 1),
   STRUCT_FLD(field_type, MYSQL_TYPE_STRING),
   STRUCT_FLD(value, 0),
   STRUCT_FLD(field_flags, 0),
   STRUCT_FLD(old_name, ""),
   STRUCT_FLD(open_method, SKIP_OPEN_TABLE)},
  
  {STRUCT_FLD(field_name, "trx_state"),
   STRUCT_FLD(field_length, TRX_QUE_STATE_STR_MAX_LEN + 1),
   STRUCT_FLD(field_type, MYSQL_TYPE_STRING),
   STRUCT_FLD(value, 0),
   STRUCT_FLD(field_flags, 0),
   STRUCT_FLD(old_name, ""),
   STRUCT_FLD(open_method, SKIP_OPEN_TABLE)},
   
  // ... 更多字段定义
};
```

### 2. 缓冲池监控

```cpp
// 缓冲池状态统计
class buf_pool_stat_t {
  ulint n_page_gets;          // 页面获取次数
  ulint n_pages_read;         // 页面读取次数
  ulint n_pages_written;      // 页面写入次数
  ulint n_pages_created;      // 页面创建次数
  ulint n_ra_pages_read_rnd;  // 随机预读页数
  ulint n_ra_pages_read;      // 线性预读页数
  ulint n_ra_pages_evicted;   // 预读页被驱逐数
  ulint n_pages_made_young;   // 页面变年轻次数
  ulint n_pages_not_made_young; // 页面未变年轻次数
  
  void reset() {
    n_page_gets = 0;
    n_pages_read = 0;
    n_pages_written = 0;
    n_pages_created = 0;
    n_ra_pages_read_rnd = 0;
    n_ra_pages_read = 0;
    n_ra_pages_evicted = 0;
    n_pages_made_young = 0;
    n_pages_not_made_young = 0;
  }
};
```

### 3. 锁监控

```cpp
// 锁等待监控
struct i_s_locks_row_t {
  trx_id_t lock_trx_id;       // 事务ID
  const char* lock_mode;      // 锁模式
  const char* lock_type;      // 锁类型
  const char* lock_table;     // 锁表名
  const char* lock_index;     // 锁索引名
  ulint lock_space;           // 表空间ID
  ulint lock_page;            // 页号
  ulint lock_rec;             // 记录号
  const char* lock_data;      // 锁数据
};

// 锁等待关系监控
struct i_s_lock_waits_row_t {
  const char* requesting_trx_id;  // 请求事务ID
  const char* requested_lock_id;  // 请求锁ID
  const char* blocking_trx_id;    // 阻塞事务ID
  const char* blocking_lock_id;   // 阻塞锁ID
};
```

## 监控系统性能优化

### 1. 最小化监控开销

```cpp
// 条件编译优化
#ifdef HAVE_PSI_INTERFACE
  #define PSI_CALL(M) PSI_server->M
#else
  #define PSI_CALL(M) NULL
#endif

// 运行时开关检查
static inline bool pfs_enabled() {
  return (PSI_server != NULL);
}

// 快速路径优化
static inline PSI_mutex_locker* inline_mysql_mutex_lock(
  mysql_mutex_t *that, const char *src_file, uint src_line) {
  
  // 快速检查是否启用监控
  if (likely(that->p_psi == NULL)) {
    pthread_mutex_lock(&that->m_mutex);
    return NULL;
  }
  
  // 慢路径：完整监控
  return full_mysql_mutex_lock(that, src_file, src_line);
}
```

### 2. 内存管理优化

```cpp
// 预分配监控对象池
class PFS_buffer_container {
  PFS_builtin_memory_class *m_class;    // 内存类别
  void *m_ptr;                          // 缓冲区指针
  size_t m_full_size;                   // 总大小
  size_t m_size;                        // 可用大小
  uint m_count;                         // 对象数量
  
  // 对象分配
  void* allocate(size_t size) {
    if (m_size >= size) {
      void *ptr = m_ptr;
      m_ptr = ((char*)m_ptr) + size;
      m_size -= size;
      return ptr;
    }
    return NULL;
  }
};

// 无锁数据结构
class PFS_atomic_stat {
  volatile int64 m_count;
  volatile int64 m_sum;
  
  void add_value(int64 value) {
    PFS_atomic::add_s64(&m_count, 1);
    PFS_atomic::add_s64(&m_sum, value);
  }
};
```

### 3. 数据采样策略

```cpp
// 采样率控制
class PFS_sampling {
  uint m_sampling_rate;         // 采样率 (1/N)
  uint m_sampling_counter;      // 采样计数器
  
  bool should_sample() {
    if (++m_sampling_counter >= m_sampling_rate) {
      m_sampling_counter = 0;
      return true;
    }
    return false;
  }
};

// 自适应采样
class PFS_adaptive_sampling {
  uint m_current_rate;          // 当前采样率
  uint m_target_overhead;       // 目标开销百分比
  uint m_measured_overhead;     // 实测开销
  
  void adjust_sampling_rate() {
    if (m_measured_overhead > m_target_overhead) {
      m_current_rate *= 2;  // 降低采样率
    } else if (m_measured_overhead < m_target_overhead / 2) {
      m_current_rate /= 2;  // 提高采样率
    }
  }
};
```

## 重点文件清单

### Performance Schema核心文件
- `storage/perfschema/pfs_engine_table.cc` - 表引擎实现
- `storage/perfschema/pfs_instr_class.cc` - 监控类管理
- `storage/perfschema/pfs_events_waits.cc` - 等待事件处理
- `storage/perfschema/pfs_events_statements.cc` - 语句事件处理
- `storage/perfschema/pfs_timer.cc` - 时间测量

### 监控接口文件
- `include/mysql/psi/psi.h` - PSI接口定义
- `include/mysql/psi/mysql_thread.h` - 线程监控接口
- `include/mysql/psi/mysql_file.h` - 文件I/O监控接口
- `include/mysql/psi/mysql_mutex.h` - 互斥锁监控接口

### InnoDB监控文件
- `storage/innobase/handler/i_s.cc` - InnoDB信息表
- `storage/innobase/srv/srv0mon.cc` - InnoDB监控器
- `storage/innobase/buf/buf0buf.cc` - 缓冲池统计

### 配置和管理文件
- `storage/perfschema/table_setup_instruments.cc` - 监控配置表
- `storage/perfschema/table_setup_consumers.cc` - 消费者配置表
- `sql/sql_show.cc` - SHOW语句实现

## 学习练习

### 1. 理论理解练习
1. 分析Performance Schema的设计原则和架构优势
2. 理解不同监控维度的适用场景和性能影响
3. 分析监控数据的聚合策略和存储机制

### 2. 源码分析练习
1. 跟踪一个SQL语句的完整监控流程
2. 分析互斥锁监控的插桩实现机制
3. 理解Performance Schema表的数据生成过程

### 3. 实践应用练习
1. 配置Performance Schema监控特定的性能问题
2. 分析慢查询的详细执行统计信息
3. 监控和优化InnoDB缓冲池的使用效率

## 学习笔记模板

```markdown
## 性能监控系统学习笔记

### 核心架构理解
- Performance Schema设计理念：
- 监控对象分类：
- 数据收集机制：

### 重要组件分析
- PSI接口设计：
- 事件记录结构：
- 统计聚合机制：

### 性能优化策略
- 监控开销控制：
- 内存管理优化：
- 采样策略设计：

### 实际应用经验
- 监控配置最佳实践：
- 性能问题诊断方法：
- 监控数据分析技巧：

### 疑问和思考
1. 
2. 
3. 
```

## 参考资料

1. MySQL官方文档 - Performance Schema章节
2. MySQL源码 - storage/perfschema/目录
3. 《MySQL性能调优与架构设计》- 监控章节
4. Performance Schema相关的技术博客和最佳实践