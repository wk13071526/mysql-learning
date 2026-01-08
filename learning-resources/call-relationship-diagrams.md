# MySQL 调用关系图

## 概述

本文档提供MySQL源码中关键函数的调用关系可视化图表，帮助开发者理解代码的执行流程和模块间的交互关系。

## 导航链接

- 🏠 [返回主页](README.md)
- 📚 [模块浏览指南](module-browsing-guide.md)
- 🔍 [关键函数索引](key-functions-index.md)
- 📊 [学习进度跟踪](learning-progress.md)

---

## 1. 服务器启动调用关系图

### 主启动流程

```mermaid
graph TD
    A[main] --> B[mysqld_main]
    B --> C[my_init]
    B --> D[init_server_components]
    B --> E[mysqld_socket_acceptor]
    
    C --> C1[my_thread_global_init]
    C --> C2[charset_init]
    C --> C3[my_malloc_init]
    
    D --> D1[plugin_init]
    D --> D2[ha_initialize_handlerton]
    D --> D3[init_ssl]
    D --> D4[network_init]
    
    E --> E1[Connection_acceptor::connection_event_loop]
    
    style A fill:#ff9999
    style B fill:#ffcc99
    style E1 fill:#99ccff
```

### 组件初始化详细流程

```mermaid
graph TD
    A[init_server_components] --> B[plugin_init]
    A --> C[ha_initialize_handlerton]
    A --> D[init_ssl]
    A --> E[network_init]
    
    B --> B1[plugin_load_list]
    B --> B2[plugin_initialize]
    B1 --> B3[plugin_add]
    B2 --> B4[plugin_type_init]
    
    C --> C1[innobase_init]
    C --> C2[myisam_init]
    C --> C3[memory_init]
    
    D --> D1[ssl_start]
    D --> D2[ssl_acceptor_context_init]
    
    E --> E1[create_socket]
    E --> E2[bind_socket]
    E --> E3[listen_socket]
    
    style A fill:#ffcc99
    style B fill:#ccffcc
    style C fill:#ccccff
```

---

## 2. 连接处理调用关系图

### 连接接受和处理流程

```mermaid
graph TD
    A[connection_event_loop] --> B[accept]
    B --> C[create_new_thread]
    C --> D[mysql_thread_create]
    D --> E[handle_connection]
    
    E --> F[login_connection]
    E --> G[do_command]
    
    F --> F1[check_connection]
    F --> F2[acl_authenticate]
    F --> F3[prepare_new_connection_state]
    
    G --> G1[my_net_read]
    G --> G2[dispatch_command]
    
    style A fill:#ff9999
    style E fill:#ffcc99
    style G2 fill:#99ccff
```

### 线程管理详细流程

```mermaid
graph TD
    A[create_new_thread] --> B{thread_cache_size > 0}
    B -->|Yes| C[get_thread_from_cache]
    B -->|No| D[mysql_thread_create]
    
    C --> E[wake_thread]
    D --> F[pthread_create]
    F --> G[handle_connection]
    E --> G
    
    G --> H[thread_scheduler->add_connection]
    H --> I[Per_thread_connection_handler::add_connection]
    I --> J[handle_connection_in_main_thread]
    
    style A fill:#ffcc99
    style G fill:#ccffcc
    style J fill:#ccccff
```

---

## 3. SQL处理调用关系图

### SQL命令分发流程

```mermaid
graph TD
    A[do_command] --> B[my_net_read]
    B --> C[dispatch_command]
    C --> D{command_type}
    
    D -->|COM_QUERY| E[mysql_parse]
    D -->|COM_PREPARE| F[mysql_stmt_prepare]
    D -->|COM_EXECUTE| G[mysql_stmt_execute]
    D -->|COM_QUIT| H[mysql_close_connection]
    
    E --> I[MYSQLlex]
    E --> J[MYSQLparse]
    E --> K[mysql_execute_command]
    
    style A fill:#ff9999
    style C fill:#ffcc99
    style K fill:#99ccff
```

### SQL解析详细流程

```mermaid
graph TD
    A[mysql_parse] --> B[alloc_query]
    B --> C[MYSQLlex]
    C --> D[MYSQLparse]
    D --> E[mysql_execute_command]
    
    C --> C1[lex_one_token]
    C --> C2[get_token]
    C1 --> C3[skip_whitespace]
    C2 --> C4[find_keyword]
    
    D --> D1[sql_yacc.yy rules]
    D1 --> D2[build_ast_node]
    D1 --> D3[semantic_check]
    
    E --> E1{sql_command}
    E1 -->|SQLCOM_SELECT| E2[execute_sqlcom_select]
    E1 -->|SQLCOM_INSERT| E3[mysql_insert]
    E1 -->|SQLCOM_UPDATE| E4[mysql_update]
    E1 -->|SQLCOM_DELETE| E5[mysql_delete]
    
    style A fill:#ffcc99
    style D fill:#ccffcc
    style E fill:#ccccff
```

---

## 4. 查询优化调用关系图

### SELECT查询优化流程

```mermaid
graph TD
    A[execute_sqlcom_select] --> B[open_tables]
    B --> C[JOIN::prepare]
    C --> D[JOIN::optimize]
    D --> E[JOIN::exec]
    
    D --> D1[optimize_cond]
    D --> D2[opt_sum_query]
    D --> D3[make_join_statistics]
    D --> D4[choose_plan]
    
    D1 --> D11[remove_eq_conds]
    D1 --> D12[optimize_const_cond_calls]
    
    D4 --> D41[best_access_path]
    D4 --> D42[get_best_combination]
    D4 --> D43[optimize_keyuse]
    
    E --> E1[sub_select]
    E --> E2[end_send]
    
    style A fill:#ff9999
    style D fill:#ffcc99
    style E fill:#99ccff
```

### 成本计算和计划选择

```mermaid
graph TD
    A[choose_plan] --> B[best_access_path]
    B --> C[calculate_scan_cost]
    B --> D[calculate_index_cost]
    
    C --> C1[handler::scan_time]
    C --> C2[get_sweep_read_cost]
    
    D --> D1[handler::index_scan_cost]
    D --> D2[key_cmp_time]
    
    A --> E[get_best_combination]
    E --> F[greedy_search]
    E --> G[best_extension_by_limited_search]
    
    F --> F1[best_access_path]
    F --> F2[join_tab_cmp]
    
    style A fill:#ffcc99
    style B fill:#ccffcc
    style E fill:#ccccff
```

---

## 5. 查询执行调用关系图

### JOIN执行流程

```mermaid
graph TD
    A[JOIN::exec] --> B[optimize_distinct]
    B --> C[sub_select]
    C --> D[do_select]
    
    D --> E{join_tab_type}
    E -->|JT_SYSTEM| F[join_read_system]
    E -->|JT_CONST| G[join_read_const]
    E -->|JT_EQ_REF| H[join_read_key]
    E -->|JT_REF| I[join_read_always_key]
    E -->|JT_ALL| J[join_read_scan]
    
    F --> K[handler::ha_rnd_pos]
    G --> L[handler::ha_index_read_map]
    H --> M[handler::ha_index_read_map]
    I --> N[handler::ha_index_read_map]
    J --> O[handler::ha_rnd_next]
    
    C --> P[end_send]
    P --> Q[Query_result::send_data]
    
    style A fill:#ff9999
    style C fill:#ffcc99
    style P fill:#99ccff
```

### 表访问方法详细流程

```mermaid
graph TD
    A[join_read_scan] --> B[handler::ha_rnd_init]
    B --> C[handler::ha_rnd_next]
    C --> D{more_records}
    D -->|Yes| E[evaluate_join_record]
    D -->|No| F[handler::ha_rnd_end]
    
    E --> G{condition_match}
    G -->|Yes| H[next_select]
    G -->|No| C
    
    A1[join_read_key] --> B1[handler::ha_index_init]
    B1 --> C1[handler::ha_index_read_map]
    C1 --> D1{record_found}
    D1 -->|Yes| E1[evaluate_join_record]
    D1 -->|No| F1[handler::ha_index_end]
    
    style A fill:#ffcc99
    style A1 fill:#ffcc99
    style H fill:#ccffcc
```

---

## 6. 存储引擎调用关系图

### Handler接口调用流程

```mermaid
graph TD
    A[handler::ha_open] --> B[open]
    A --> C[info]
    A --> D[extra]
    
    E[handler::ha_index_read] --> F[index_init]
    F --> G[index_read]
    G --> H[index_end]
    
    I[handler::ha_write_row] --> J[start_stmt]
    J --> K[write_row]
    K --> L[end_stmt]
    
    M[handler::ha_rnd_next] --> N[rnd_next]
    
    style A fill:#ff9999
    style E fill:#ffcc99
    style I fill:#ccffcc
    style M fill:#ccccff
```

### InnoDB具体实现调用

```mermaid
graph TD
    A[ha_innobase::open] --> B[dict_table_open_on_name]
    B --> C[row_prebuilt_create]
    
    D[ha_innobase::index_read] --> E[row_search_mvcc]
    E --> F[btr_pcur_open]
    F --> G[btr_cur_search_to_nth_level]
    
    H[ha_innobase::write_row] --> I[row_insert_for_mysql]
    I --> J[trx_start_if_not_started]
    J --> K[row_ins]
    
    G --> G1[buf_page_get_gen]
    G --> G2[page_cur_search_with_match]
    
    K --> K1[row_ins_clust_index_entry]
    K --> K2[row_ins_sec_index_entry]
    
    style A fill:#ffcc99
    style E fill:#ccffcc
    style I fill:#ccccff
```

---

## 7. 事务和锁调用关系图

### 事务生命周期管理

```mermaid
graph TD
    A[trx_start_if_not_started] --> B{trx->state}
    B -->|TRX_STATE_NOT_STARTED| C[trx_start_low]
    B -->|TRX_STATE_ACTIVE| D[return]
    
    C --> E[trx_assign_read_view]
    C --> F[trx_sys_mutex_enter]
    
    G[trx_commit] --> H[trx_commit_in_memory]
    H --> I[trx_undo_update_cleanup]
    H --> J[trx_undo_insert_cleanup]
    H --> K[read_view_close_for_mysql]
    
    L[trx_rollback] --> M[trx_rollback_to_savepoint]
    M --> N[trx_undo_prev_version_build]
    
    style A fill:#ff9999
    style G fill:#ffcc99
    style L fill:#ccffcc
```

### 锁获取和释放流程

```mermaid
graph TD
    A[lock_clust_rec_read_check_and_lock] --> B{isolation_level}
    B -->|READ_COMMITTED| C[return]
    B -->|REPEATABLE_READ| D[lock_rec_lock]
    
    D --> E[lock_rec_lock_slow]
    E --> F{lock_exists}
    F -->|No| G[lock_rec_create]
    F -->|Yes| H[lock_rec_enqueue_waiting]
    
    G --> I[lock_rec_add_to_queue]
    H --> J[lock_wait_suspend_thread]
    
    K[lock_rec_unlock] --> L[lock_rec_reset_nth_bit]
    L --> M[lock_rec_grant]
    M --> N[lock_grant]
    
    style A fill:#ff9999
    style D fill:#ffcc99
    style K fill:#ccffcc
```

---

## 8. 缓冲池调用关系图

### 页面获取流程

```mermaid
graph TD
    A[buf_page_get_gen] --> B{page_in_buffer}
    B -->|Yes| C[buf_page_hash_get_low]
    B -->|No| D[buf_read_page]
    
    C --> E[buf_page_get_mutex]
    E --> F[buf_page_set_accessed]
    
    D --> G[buf_LRU_get_free_block]
    G --> H[buf_page_init_for_read]
    H --> I[fil_io]
    
    G --> G1[buf_LRU_scan_and_free_block]
    G1 --> G2{free_block_available}
    G2 -->|No| G3[buf_flush_single_page_from_LRU]
    G2 -->|Yes| G4[return_free_block]
    
    style A fill:#ff9999
    style C fill:#ffcc99
    style D fill:#ccffcc
```

### 页面刷新流程

```mermaid
graph TD
    A[buf_flush_batch] --> B{flush_type}
    B -->|BUF_FLUSH_LRU| C[buf_flush_LRU_list]
    B -->|BUF_FLUSH_LIST| D[buf_flush_flush_list]
    
    C --> E[buf_flush_ready_for_flush]
    D --> E
    E --> F[buf_flush_write_block_low]
    
    F --> G[fil_io]
    G --> H[buf_page_io_complete]
    
    I[buf_flush_page_cleaner_thread] --> J[buf_flush_page_cleaner_coordinator]
    J --> K[buf_flush_do_batch]
    K --> A
    
    style A fill:#ff9999
    style F fill:#ffcc99
    style I fill:#ccffcc
```

---

## 9. 日志系统调用关系图

### Redo日志写入流程

```mermaid
graph TD
    A[log_write_up_to] --> B{lsn > log_sys->flushed_to_disk_lsn}
    B -->|Yes| C[log_write_flush_to_disk_low]
    B -->|No| D[return]
    
    C --> E[log_group_write_buf]
    E --> F[fil_io]
    F --> G[log_flush_complete]
    
    H[mtr_commit] --> I[log_reserve_and_write_fast]
    I --> J{space_available}
    J -->|Yes| K[log_write_low]
    J -->|No| L[log_write_up_to]
    
    K --> M[memcpy_to_log_buffer]
    
    style A fill:#ff9999
    style H fill:#ffcc99
    style K fill:#ccffcc
```

### 崩溃恢复流程

```mermaid
graph TD
    A[recv_recovery_from_checkpoint_start] --> B[recv_find_max_checkpoint]
    B --> C[recv_scan_log_recs]
    C --> D[recv_parse_log_recs]
    
    D --> E{log_record_type}
    E -->|MLOG_REC_INSERT| F[page_cur_insert_rec_low]
    E -->|MLOG_REC_DELETE| G[page_delete_rec]
    E -->|MLOG_COMP_REC_UPDATE| H[btr_cur_update_in_place]
    
    I[recv_apply_hashed_log_recs] --> J[recv_recover_page]
    J --> K[recv_parse_or_apply_log_rec_body]
    
    style A fill:#ff9999
    style C fill:#ffcc99
    style I fill:#ccffcc
```

---

## 10. 综合调用关系图

### MySQL整体执行流程

```mermaid
graph TD
    A[Client Request] --> B[Network Layer]
    B --> C[Connection Handler]
    C --> D[Command Dispatcher]
    D --> E[SQL Parser]
    E --> F[Query Optimizer]
    F --> G[Execution Engine]
    G --> H[Storage Engine Interface]
    H --> I[InnoDB Storage Engine]
    
    I --> J[Buffer Pool]
    I --> K[Transaction System]
    I --> L[Lock Manager]
    I --> M[Log System]
    
    J --> N[Disk I/O]
    M --> N
    
    G --> O[Result Set]
    O --> P[Network Layer]
    P --> Q[Client Response]
    
    style A fill:#ff9999
    style E fill:#ffcc99
    style F fill:#ccffcc
    style I fill:#ccccff
```

### 关键数据流

```mermaid
graph LR
    A[SQL Text] --> B[Tokens]
    B --> C[AST]
    C --> D[Execution Plan]
    D --> E[Row Data]
    E --> F[Result Set]
    
    G[Table Data] --> H[Pages]
    H --> I[Buffer Pool]
    I --> J[Memory]
    
    K[Transactions] --> L[Undo Logs]
    K --> M[Redo Logs]
    M --> N[Disk]
    
    style A fill:#ff9999
    style D fill:#ffcc99
    style F fill:#ccffcc
    style J fill:#ccccff
```

---

## 使用说明

### 图表阅读指南

1. **颜色含义**:
   - 🔴 红色: 入口函数或关键节点
   - 🟡 黄色: 重要的中间处理函数
   - 🟢 绿色: 具体实现函数
   - 🔵 蓝色: 输出或结果函数

2. **箭头含义**:
   - 实线箭头: 直接函数调用
   - 虚线箭头: 条件调用或回调
   - 粗箭头: 主要执行路径

3. **节点形状**:
   - 矩形: 普通函数
   - 菱形: 条件判断
   - 圆角矩形: 数据或状态

### 学习建议

1. **从上到下**: 先理解高层调用关系，再深入具体实现
2. **关注主路径**: 重点关注主要执行路径，忽略异常处理
3. **结合代码**: 对照源码验证调用关系的准确性
4. **动态调试**: 使用GDB等工具跟踪实际的函数调用

### 扩展使用

1. **自定义图表**: 可以基于这些图表创建更详细的调用关系
2. **性能分析**: 结合性能工具分析热点函数
3. **代码导航**: 作为代码阅读的导航地图
4. **架构理解**: 帮助理解MySQL的整体架构设计

---

## 相关资源

- 📚 [模块浏览指南](module-browsing-guide.md) - 按模块组织的代码浏览
- 🔍 [关键函数索引](key-functions-index.md) - 函数详细信息索引
- 📊 [学习进度跟踪](learning-progress.md) - 跟踪学习进度
- 🏠 [学习主页](README.md) - 返回学习方案主页

---

*最后更新: 2024年*
*适用版本: MySQL 8.0.25*
*图表工具: Mermaid*