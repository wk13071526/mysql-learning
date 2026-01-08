# MySQL复制机制分析

## 学习目标

深入理解MySQL复制机制的设计原理和实现细节，包括Binlog的格式设计、主从复制的工作流程以及GTID机制的创新思想。

## 核心概念

### 1. 复制架构概述

MySQL复制是一种数据同步机制，允许将一个MySQL服务器（主服务器）的数据自动复制到一个或多个MySQL服务器（从服务器）。

```
主服务器 (Master)
    ↓ (写入Binlog)
二进制日志 (Binary Log)
    ↓ (读取并传输)
从服务器 (Slave)
    ↓ (应用日志事件)
数据同步完成
```

### 2. 复制的核心组件

- **Binary Log (Binlog)**: 记录所有修改数据的SQL语句或行变更
- **Relay Log**: 从服务器上存储从主服务器接收的日志事件
- **IO Thread**: 负责从主服务器读取binlog并写入relay log
- **SQL Thread**: 负责读取relay log并执行其中的事件

## Binlog设计和格式分析

### 1. Binlog的作用

**位置**: `sql/binlog.cc`, `sql/log_event.cc`

Binlog主要用于：
- 主从复制的数据传输
- 数据恢复和时间点恢复
- 数据审计和变更跟踪

### 2. Binlog格式类型

#### Statement格式
```cpp
// 记录执行的SQL语句
// 优点：日志量小
// 缺点：可能导致主从数据不一致（如使用NOW()函数）
```

#### Row格式
```cpp
// 记录每行数据的实际变更
// 优点：保证主从数据一致性
// 缺点：日志量较大
```

#### Mixed格式
```cpp
// 根据语句类型自动选择Statement或Row格式
// 平衡了日志大小和数据一致性
```

### 3. Binlog事件结构

**关键文件**: `sql/log_event.h`

```cpp
class Log_event {
  // 事件头部信息
  uint32 timestamp;        // 事件时间戳
  uchar type_code;         // 事件类型
  uint32 server_id;        // 服务器ID
  uint32 data_len;         // 数据长度
  uint32 log_pos;          // 日志位置
  uint16 flags;            // 事件标志
  
  // 事件数据部分
  virtual int write_data_header(IO_CACHE* file) = 0;
  virtual int write_data_body(IO_CACHE* file) = 0;
};
```

### 4. 主要事件类型

```cpp
enum Log_event_type {
  UNKNOWN_EVENT = 0,
  START_EVENT_V3 = 1,
  QUERY_EVENT = 2,           // SQL语句事件
  STOP_EVENT = 3,
  ROTATE_EVENT = 4,          // 日志轮转事件
  INTVAR_EVENT = 5,
  LOAD_EVENT = 6,
  SLAVE_EVENT = 7,
  CREATE_FILE_EVENT = 8,
  APPEND_BLOCK_EVENT = 9,
  EXEC_LOAD_EVENT = 10,
  DELETE_FILE_EVENT = 11,
  NEW_LOAD_EVENT = 12,
  RAND_EVENT = 13,
  USER_VAR_EVENT = 14,
  FORMAT_DESCRIPTION_EVENT = 15,
  XID_EVENT = 16,            // 事务提交事件
  BEGIN_LOAD_QUERY_EVENT = 17,
  EXECUTE_LOAD_QUERY_EVENT = 18,
  TABLE_MAP_EVENT = 19,      // 表映射事件
  WRITE_ROWS_EVENT = 23,     // 插入行事件
  UPDATE_ROWS_EVENT = 24,    // 更新行事件
  DELETE_ROWS_EVENT = 25,    // 删除行事件
  INCIDENT_EVENT = 26,
  HEARTBEAT_LOG_EVENT = 27,  // 心跳事件
  GTID_LOG_EVENT = 33,       // GTID事件
  ANONYMOUS_GTID_LOG_EVENT = 34,
  PREVIOUS_GTIDS_LOG_EVENT = 35
};
```

## 主从复制实现原理

### 1. 复制初始化过程

**关键函数**: `sql/rpl_master.cc:mysql_binlog_send()`

```cpp
// 主服务器端处理从服务器的连接请求
int mysql_binlog_send(THD* thd, char* log_ident, my_off_t pos,
                      ushort flags) {
  // 1. 验证从服务器权限
  // 2. 定位binlog文件和位置
  // 3. 开始发送binlog事件
  // 4. 处理网络传输和错误恢复
}
```

### 2. IO线程工作流程

**关键文件**: `sql/rpl_slave.cc`

```cpp
extern "C" void *handle_slave_io(void *arg) {
  // 1. 连接到主服务器
  // 2. 发送复制请求
  // 3. 接收binlog事件
  // 4. 写入relay log
  // 5. 更新master.info文件
  
  while (!io_slave_killed(thd, mi)) {
    // 读取网络数据
    if (read_event(mysql, mi, &suppress_warnings)) {
      // 处理网络错误和重连
    }
    
    // 写入relay log
    if (queue_event(mi, event_buf, event_len)) {
      // 处理写入错误
    }
  }
}
```

### 3. SQL线程执行流程

```cpp
extern "C" void *handle_slave_sql(void *arg) {
  // 1. 读取relay log事件
  // 2. 解析事件内容
  // 3. 执行SQL语句或行变更
  // 4. 更新relay-log.info文件
  
  while (!sql_slave_killed(thd, rli)) {
    // 从relay log读取事件
    Log_event *ev = next_event(rli);
    
    // 执行事件
    if (ev->exec_event(rli)) {
      // 处理执行错误
    }
    
    // 更新执行位置
    if (update_log_pos(rli)) {
      // 处理位置更新错误
    }
  }
}
```

### 4. 复制状态监控

**关键表**: `SHOW SLAVE STATUS`

```cpp
// 主要监控指标
struct Master_info {
  char master_log_name[FN_REFLEN];     // 主服务器当前binlog文件
  my_off_t master_log_pos;             // 主服务器当前位置
  char relay_log_name[FN_REFLEN];      // 当前relay log文件
  my_off_t relay_log_pos;              // 当前relay log位置
  my_off_t exec_master_log_pos;        // 已执行的主服务器位置
  
  // 复制延迟计算
  time_t last_heartbeat;               // 最后心跳时间
  uint32 seconds_behind_master;        // 复制延迟秒数
};
```

## GTID机制设计思想

### 1. GTID概念和优势

**Global Transaction Identifier (GTID)** 是MySQL 5.6引入的全局事务标识符。

```cpp
// GTID格式: server_uuid:transaction_id
// 例如: 3E11FA47-71CA-11E1-9E33-C80AA9429562:23
```

**优势**:
- 简化复制拓扑管理
- 支持自动故障转移
- 确保事务的全局唯一性
- 简化复制位置管理

### 2. GTID实现机制

**关键文件**: `sql/rpl_gtid.h`, `sql/rpl_gtid.cc`

```cpp
class Gtid {
  rpl_sidno sidno;          // 服务器ID编号
  rpl_gno gno;              // 事务编号
  
public:
  // GTID比较和操作
  int compare(const Gtid &other) const;
  bool equals(const Gtid &other) const;
  void print(char *buf) const;
};

class Gtid_set {
  // GTID集合管理
  Interval_iterator interval_iterator;
  
public:
  // 添加GTID到集合
  enum_return_status add_gtid_text(const char *text);
  
  // 检查GTID是否在集合中
  bool contains_gtid(const Gtid &gtid) const;
  
  // 计算两个集合的差集
  enum_return_status add_gtid_set(const Gtid_set *other);
};
```

### 3. GTID在复制中的应用

```cpp
// 1. 事务提交时生成GTID
int MYSQL_BIN_LOG::write_gtid(THD *thd, binlog_cache_data *cache_data) {
  // 分配新的GTID
  Gtid gtid;
  gtid_state->acquire_ownership(thd, &gtid);
  
  // 写入GTID事件到binlog
  Gtid_log_event gtid_event(thd, gtid);
  gtid_event.write(&log_file);
}

// 2. 从服务器处理GTID事件
int Gtid_log_event::do_apply_event(Relay_log_info const *rli) {
  // 检查GTID是否已执行
  if (gtid_state->is_executed(&gtid)) {
    // 跳过已执行的事务
    return 0;
  }
  
  // 标记GTID为正在执行
  gtid_state->acquire_ownership(thd, &gtid);
  return 0;
}
```

### 4. GTID自动定位

```cpp
// 基于GTID的复制位置自动确定
int find_first_log_not_in_gtid_set(char *binlog_file_name,
                                   const Gtid_set *gtid_set,
                                   Gtid *first_gtid,
                                   const char **errmsg) {
  // 1. 扫描binlog文件
  // 2. 读取Previous_gtids_log_event
  // 3. 比较GTID集合
  // 4. 确定起始位置
}
```

## 复制性能优化

### 1. 并行复制

**MySQL 5.6+** 引入了基于数据库的并行复制：

```cpp
// 多个SQL线程并行执行不同数据库的事务
class Relay_log_info {
  // 工作线程池
  Slave_worker **workers;
  uint slave_parallel_workers;
  
  // 任务分发逻辑
  int assign_to_worker(Log_event *ev);
};
```

**MySQL 5.7+** 进一步支持基于逻辑时钟的并行复制：

```cpp
// 基于last_committed和sequence_number的并行执行
class Gtid_log_event {
  int64 last_committed;     // 最后提交的事务序号
  int64 sequence_number;    // 当前事务序号
};
```

### 2. 半同步复制

**关键文件**: `plugin/semisync/`

```cpp
// 主服务器等待至少一个从服务器确认接收
class ReplSemiSyncMaster {
  // 等待从服务器ACK
  int commitTrx(const char* trx_wait_binlog_name,
                my_off_t trx_wait_binlog_pos);
  
  // 处理从服务器的确认
  int handleAck(uint32 server_id, 
                const char* log_file_name,
                my_off_t log_file_pos);
};
```

## 复制监控和故障处理

### 1. 复制延迟监控

```cpp
// 计算复制延迟
void show_master_info_get_fields(THD *thd, List<Item> *field_list,
                                Master_info *mi, Relay_log_info *rli) {
  // Seconds_Behind_Master计算
  long time_diff = ((long)(time(0) - mi->last_heartbeat) -
                   mi->clock_diff_with_master);
}
```

### 2. 复制错误处理

```cpp
// 复制错误处理策略
enum enum_slave_exec_mode {
  SLAVE_EXEC_MODE_STRICT,      // 严格模式，遇错停止
  SLAVE_EXEC_MODE_IDEMPOTENT   // 幂等模式，跳过某些错误
};

// 错误跳过机制
class Relay_log_info {
  // 可跳过的错误代码列表
  Bitmap slave_skip_error_map;
  
  // 检查是否可以跳过错误
  bool shall_skip_error(int error_code);
};
```

## 重点文件清单

### 复制核心文件
- `sql/binlog.cc` - Binlog实现
- `sql/log_event.cc` - 日志事件处理
- `sql/rpl_master.cc` - 主服务器复制逻辑
- `sql/rpl_slave.cc` - 从服务器复制逻辑
- `sql/rpl_gtid.cc` - GTID实现

### 复制相关头文件
- `sql/log_event.h` - 日志事件定义
- `sql/rpl_gtid.h` - GTID相关定义
- `sql/rpl_mi.h` - Master_info结构
- `sql/rpl_rli.h` - Relay_log_info结构

### 插件和扩展
- `plugin/semisync/` - 半同步复制插件

## 学习练习

### 1. 理论理解练习
1. 分析不同binlog格式的适用场景
2. 理解GTID相比传统复制的优势
3. 分析并行复制的实现原理和限制

### 2. 源码分析练习
1. 跟踪一个INSERT语句从执行到写入binlog的完整流程
2. 分析IO线程和SQL线程的协作机制
3. 理解GTID事件的生成和处理过程

### 3. 架构思考练习
1. 设计一个支持多主复制的架构方案
2. 分析复制延迟的产生原因和优化方法
3. 思考如何实现跨数据中心的复制方案

## 学习笔记模板

```markdown
## 复制机制学习笔记

### 关键概念理解
- Binlog格式选择：
- GTID机制优势：
- 复制延迟原因：

### 重要函数分析
- mysql_binlog_send()：
- handle_slave_io()：
- handle_slave_sql()：

### 架构设计思考
- 复制拓扑设计：
- 性能优化策略：
- 故障处理机制：

### 疑问和思考
1. 
2. 
3. 
```

## 参考资料

1. MySQL官方文档 - Replication章节
2. MySQL源码 - sql/rpl_*.cc文件
3. 《MySQL技术内幕：InnoDB存储引擎》- 复制章节
4. MySQL复制相关的技术博客和论文