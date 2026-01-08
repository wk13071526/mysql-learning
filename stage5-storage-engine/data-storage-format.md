# InnoDB数据存储格式深入分析

## 学习目标

深入理解InnoDB的数据存储格式，包括表空间和文件组织结构、页面格式和记录结构、索引页面的组织方式，掌握数据在磁盘上的物理存储布局。

## 表空间和文件组织

### 表空间层次结构

```
表空间(Tablespace)
├── 段(Segment)
│   ├── 区(Extent) - 64个连续页面(1MB)
│   │   ├── 页面(Page) - 16KB
│   │   ├── 页面(Page) - 16KB
│   │   └── ...
│   └── 区(Extent)
└── 段(Segment)
```

### 系统表空间结构

#### 1. 系统表空间布局
```cpp
// 位置: storage/innobase/include/fsp0fsp.h
// 系统表空间固定页面分配
#define FSP_XDES_OFFSET         0    // 区描述符页面
#define FSP_IBUF_BITMAP_OFFSET  1    // 插入缓冲位图页
#define FSP_FIRST_INODE_PAGE_NO 2    // 第一个inode页面
#define FSP_IBUF_HEADER_PAGE_NO 3    // 插入缓冲头页面
#define FSP_IBUF_TREE_ROOT_PAGE_NO 4 // 插入缓冲B+树根页面

// 系统表空间特殊页面
#define FSP_TRX_SYS_PAGE_NO     5    // 事务系统页面
#define FSP_FIRST_RSEG_PAGE_NO  6    // 第一个回滚段页面
#define FSP_DICT_HDR_PAGE_NO    7    // 数据字典头页面
```

#### 2. 表空间头页面
```cpp
// 位置: storage/innobase/include/fsp0fsp.h
struct fsp_header_t {
  // 表空间标识
  ulint           space_id;           // 表空间ID
  ulint           not_used;           // 未使用
  ulint           size;               // 表空间大小(页面数)
  ulint           free_limit;         // 空闲限制
  ulint           space_flags;        // 表空间标志
  
  // 空闲区管理
  ulint           frag_n_used;        // 已使用的碎片页数
  flst_base_node_t free;              // 空闲区链表
  flst_base_node_t free_frag;         // 空闲碎片区链表
  flst_base_node_t full_frag;         // 满碎片区链表
  
  // 段管理
  ulint           next_seg_id;        // 下一个段ID
  flst_base_node_t seg_inodes_used;   // 已使用段inode链表
  flst_base_node_t seg_inodes_free;   // 空闲段inode链表
};
```

### 独立表空间结构

#### 1. 独立表空间文件格式
```
.ibd文件结构:
页面0: FSP_HDR页面 - 表空间头信息
页面1: IBUF_BITMAP页面 - 插入缓冲位图
页面2: INODE页面 - 段信息节点
页面3: INDEX页面 - 聚簇索引根页面
页面4+: 数据页面和索引页面
```

#### 2. 段(Segment)管理
```cpp
// 位置: storage/innobase/include/fseg0fseg.h
struct fseg_inode_t {
  // 段标识
  ulint           fseg_id;            // 段ID
  ulint           not_used;           // 未使用
  
  // 区管理
  flst_base_node_t not_full;          // 非满区链表
  flst_base_node_t full;              // 满区链表
  flst_base_node_t free;              // 空闲区链表
  
  // 魔数和碎片页
  ulint           magic_n;            // 魔数
  ulint           frag_arr[FSEG_FRAG_ARR_N_SLOTS]; // 碎片页数组
};
```

## 页面格式详细分析

### 页面通用结构

#### 1. 页面头部(Page Header)
```cpp
// 位置: storage/innobase/include/page0page.h
struct page_header_t {
  // 页面基本信息
  ulint           n_dir_slots;        // 目录槽数量
  ulint           heap_top;           // 堆顶位置
  ulint           n_heap;             // 堆中记录数
  ulint           free;               // 空闲记录链表头
  ulint           garbage;            // 垃圾字节数
  ulint           last_insert;        // 最后插入位置
  ulint           direction;          // 插入方向
  ulint           n_direction;        // 同方向插入数
  ulint           n_recs;             // 页面记录数
  ulint           max_trx_id;         // 最大事务ID
  ulint           level;              // 页面层级
  ulint           index_id;           // 索引ID
  
  // 页面链接
  ulint           prev;               // 前一页面号
  ulint           next;               // 后一页面号
};
```

#### 2. 文件头部(File Header)
```cpp
// 位置: storage/innobase/include/fil0fil.h
struct fil_header_t {
  ulint           checksum;           // 页面校验和
  ulint           offset;             // 页面偏移号
  ulint           prev;               // 前一页面号
  ulint           next;               // 后一页面号
  lsn_t           lsn;                // 页面LSN
  ulint           type;               // 页面类型
  ulint           flush_lsn;          // 刷新LSN
  ulint           space_id;           // 表空间ID
};
```

### 数据页面结构

#### 1. 数据页面布局
```
数据页面(16KB)布局:
┌─────────────────────────────────────┐
│ File Header (38字节)                 │ 文件头
├─────────────────────────────────────┤
│ Page Header (56字节)                 │ 页面头
├─────────────────────────────────────┤
│ Infimum Record (13字节)              │ 最小记录
├─────────────────────────────────────┤
│ Supremum Record (13字节)             │ 最大记录
├─────────────────────────────────────┤
│ User Records                        │ 用户记录
│ (变长，从上往下增长)                   │
├─────────────────────────────────────┤
│ Free Space                          │ 空闲空间
├─────────────────────────────────────┤
│ Page Directory                      │ 页面目录
│ (变长，从下往上增长)                   │
├─────────────────────────────────────┤
│ File Trailer (8字节)                 │ 文件尾
└─────────────────────────────────────┘
```

#### 2. 页面目录结构
```cpp
// 位置: storage/innobase/include/page0page.h
// 页面目录槽结构
typedef byte page_dir_slot_t;

// 目录槽管理
#define PAGE_DIR_SLOT_SIZE      2       // 每个槽2字节
#define PAGE_DIR_SLOT_MIN_N_OWNED 4     // 最小拥有记录数
#define PAGE_DIR_SLOT_MAX_N_OWNED 8     // 最大拥有记录数

// 获取目录槽指向的记录
rec_t* page_dir_slot_get_rec(const page_dir_slot_t* slot) {
  return page + mach_read_from_2(slot);
}
```

## 记录格式深入分析

### Compact记录格式

#### 1. Compact记录结构
```
Compact记录格式:
┌─────────────────────────────────────┐
│ 变长字段长度列表(逆序)                 │
├─────────────────────────────────────┤
│ NULL标志位                          │
├─────────────────────────────────────┤
│ 记录头信息(5字节)                     │
├─────────────────────────────────────┤
│ 列1数据                             │
├─────────────────────────────────────┤
│ 列2数据                             │
├─────────────────────────────────────┤
│ ...                                │
└─────────────────────────────────────┘
```

#### 2. 记录头信息
```cpp
// 位置: storage/innobase/include/rem0rec.h
struct rec_header_t {
  // 第1字节
  unsigned    unused1:1;          // 未使用
  unsigned    unused2:1;          // 未使用
  unsigned    deleted_flag:1;     // 删除标志
  unsigned    min_rec_flag:1;     // 最小记录标志
  unsigned    n_owned:4;          // 拥有的记录数
  
  // 第2-3字节
  unsigned    heap_no:13;         // 堆序号
  unsigned    status:3;           // 记录状态
  
  // 第4-5字节
  unsigned    next_record:16;     // 下一条记录偏移
};

// 记录状态定义
#define REC_STATUS_ORDINARY     0   // 普通记录
#define REC_STATUS_NODE_PTR     1   // 节点指针记录
#define REC_STATUS_INFIMUM      2   // 最小记录
#define REC_STATUS_SUPREMUM     3   // 最大记录
```

### Dynamic记录格式

#### 1. Dynamic格式特点
```cpp
// Dynamic格式改进:
// 1. 变长字段长度用1-5字节表示(而非1-2字节)
// 2. 大字段完全存储在溢出页面
// 3. 原记录只保留20字节前缀

// 溢出页面指针结构
struct blob_header_t {
  ulint       space_id;           // 表空间ID
  ulint       page_no;            // 页面号
  ulint       offset;             // 页面内偏移
  ulint       len;                // 数据长度
};
```

#### 2. 大对象存储
```cpp
// 位置: storage/innobase/btr/btr0btr.cc
dtuple_t* btr_rec_copy_externally_stored_field(
    const rec_t*    rec,            // 记录
    const ulint*    offsets,        // 偏移数组
    ulint           zip_size,       // 压缩大小
    ulint           no,             // 字段序号
    ulint*          len,            // 长度
    mem_heap_t*     heap)           // 内存堆
{
  byte*           data;
  ulint           local_len;
  ulint           extern_len;
  byte*           blob_header;
  
  // 获取本地存储的前缀
  data = rec_get_nth_field(rec, offsets, no, &local_len);
  
  if (local_len >= BTR_EXTERN_FIELD_REF_SIZE) {
    // 获取溢出页面信息
    blob_header = data + local_len - BTR_EXTERN_FIELD_REF_SIZE;
    extern_len = mach_read_from_4(blob_header + BTR_EXTERN_LEN);
    
    // 读取溢出页面数据
    return btr_copy_externally_stored_field_prefix(
             blob_header, extern_len, zip_size, len, heap);
  }
  
  return data;
}
```

## 索引页面组织

### B+树索引页面

#### 1. 非叶子页面结构
```cpp
// 非叶子页面记录格式:
// [键值] + [子页面号]

// 节点指针记录
struct node_ptr_t {
  // 键值部分(变长)
  byte*           key_data;
  
  // 子页面号(4字节)
  ulint           child_page_no;
};

// 获取子页面号
ulint btr_node_ptr_get_child_page_no(
    const rec_t*    rec,            // 节点指针记录
    const ulint*    offsets)        // 偏移数组
{
  const byte*     field;
  ulint           len;
  
  // 获取最后一个字段(子页面号)
  field = rec_get_nth_field(rec, offsets, 
                           rec_offs_n_fields(offsets) - 1, &len);
  
  return mach_read_from_4(field);
}
```

#### 2. 叶子页面结构
```cpp
// 叶子页面记录格式:
// [主键] + [事务ID] + [回滚指针] + [其他列]

// 聚簇索引记录
struct clustered_rec_t {
  // 用户定义的主键列
  byte*           primary_key_cols;
  
  // 系统隐藏列
  trx_id_t        trx_id;         // 事务ID(6字节)
  roll_ptr_t      roll_ptr;       // 回滚指针(7字节)
  
  // 其他用户列
  byte*           other_cols;
};

// 二级索引记录
struct secondary_rec_t {
  // 索引键列
  byte*           index_key_cols;
  
  // 主键列(用于回表)
  byte*           primary_key_cols;
};
```

### 页面分裂和合并

#### 1. 页面分裂算法
```cpp
// 位置: storage/innobase/btr/btr0btr.cc
rec_t* btr_page_split_and_insert(
    ulint           flags,
    btr_cur_t*      cursor,
    ulint**         offsets,
    mem_heap_t**    heap,
    const dtuple_t* tuple,
    ulint           n_ext,
    mtr_t*          mtr)
{
  buf_block_t*    block;
  page_t*         page;
  page_t*         new_page;
  rec_t*          split_rec;
  ulint           insert_size;
  
  block = btr_cur_get_block(cursor);
  page = buf_block_get_frame(block);
  
  // 计算插入记录大小
  insert_size = rec_get_converted_size(cursor->index, tuple, n_ext);
  
  // 选择分裂点
  if (page_get_n_recs(page) <= 1) {
    // 页面记录太少，在中间分裂
    split_rec = page_get_middle_rec(page);
  } else {
    // 根据插入位置选择分裂点
    split_rec = btr_page_get_split_rec(cursor, tuple, n_ext);
  }
  
  // 分配新页面
  new_page = btr_page_alloc_for_split(cursor->index, page, mtr);
  
  // 移动记录到新页面
  page_move_rec_list_end(new_page, page, split_rec, 
                        cursor->index, mtr);
  
  // 更新页面链接
  btr_page_set_next(page, buf_block_get_page_no(new_block), mtr);
  btr_page_set_prev(new_page, buf_block_get_page_no(block), mtr);
  
  return split_rec;
}
```

#### 2. 页面合并算法
```cpp
// 位置: storage/innobase/btr/btr0btr.cc
ibool btr_compress(
    btr_cur_t*      cursor,         // 游标
    ibool           adjust,         // 是否调整
    mtr_t*          mtr)            // 迷你事务
{
  buf_block_t*    block;
  page_t*         page;
  buf_block_t*    merge_block;
  page_t*         merge_page;
  ulint           data_size1, data_size2;
  
  block = btr_cur_get_block(cursor);
  page = buf_block_get_frame(block);
  
  // 检查是否可以与左兄弟合并
  merge_block = btr_block_get(space, zip_size, left_page_no, 
                             RW_X_LATCH, cursor->index, mtr);
  merge_page = buf_block_get_frame(merge_block);
  
  data_size1 = page_get_data_size(page);
  data_size2 = page_get_data_size(merge_page);
  
  if (data_size1 + data_size2 < UNIV_PAGE_SIZE / 2) {
    // 可以合并，移动所有记录
    page_copy_rec_list_start(merge_page, page, 
                            page_get_supremum_rec(page),
                            cursor->index, mtr);
    
    // 释放原页面
    btr_page_free(cursor->index, block, mtr);
    
    return TRUE;
  }
  
  return FALSE;
}
```

## 压缩页面格式

### 压缩页面结构

#### 1. 压缩页面布局
```
压缩页面结构(8KB/4KB/2KB/1KB):
┌─────────────────────────────────────┐
│ 压缩页面头(Compressed Page Header)    │
├─────────────────────────────────────┤
│ 压缩数据(Compressed Data)            │
├─────────────────────────────────────┤
│ 修改日志(Modification Log)           │
├─────────────────────────────────────┤
│ 空闲空间(Free Space)                │
└─────────────────────────────────────┘
```

#### 2. 压缩算法
```cpp
// 位置: storage/innobase/page/page0zip.cc
ibool page_zip_compress(
    page_zip_des_t* page_zip,       // 压缩页面描述符
    const page_t*   page,           // 原始页面
    dict_index_t*   index,          // 索引
    ulint           level,          // 页面层级
    mtr_t*          mtr)            // 迷你事务
{
  byte*           data;
  ulint           size;
  z_stream        c_stream;
  
  // 初始化压缩流
  c_stream.zalloc = NULL;
  c_stream.zfree = NULL;
  c_stream.opaque = NULL;
  
  if (deflateInit2(&c_stream, Z_DEFAULT_COMPRESSION,
                   Z_DEFLATED, 15, 8, Z_DEFAULT_STRATEGY) != Z_OK) {
    return FALSE;
  }
  
  // 设置输入数据
  c_stream.next_in = (Bytef*)page + PAGE_DATA;
  c_stream.avail_in = page_get_data_size(page);
  
  // 设置输出缓冲区
  c_stream.next_out = page_zip->data + PAGE_ZIP_START;
  c_stream.avail_out = page_zip_get_size(page_zip) - PAGE_ZIP_START;
  
  // 执行压缩
  if (deflate(&c_stream, Z_FINISH) != Z_STREAM_END) {
    deflateEnd(&c_stream);
    return FALSE;
  }
  
  deflateEnd(&c_stream);
  
  // 更新压缩页面信息
  page_zip_set_size(page_zip, c_stream.total_out + PAGE_ZIP_START);
  
  return TRUE;
}
```

## 空间管理机制

### 区(Extent)管理

#### 1. 区描述符
```cpp
// 位置: storage/innobase/include/fsp0fsp.h
struct xdes_t {
  ulint           state;              // 区状态
  flst_node_t     list;               // 链表节点
  ulint           bitmap[XDES_BITMAP_SIZE]; // 页面位图
};

// 区状态定义
#define XDES_FREE       1           // 空闲区
#define XDES_FREE_FRAG  2           // 空闲碎片区
#define XDES_FULL_FRAG  3           // 满碎片区
#define XDES_FSEG       4           // 段拥有的区
```

#### 2. 页面分配算法
```cpp
// 位置: storage/innobase/fsp/fsp0fsp.cc
buf_block_t* fsp_alloc_free_page(
    ulint           space,          // 表空间ID
    ulint           zip_size,       // 压缩大小
    ulint           hint,           // 提示页号
    byte            file_direction, // 文件方向
    mtr_t*          mtr)            // 迷你事务
{
  fsp_header_t*   header;
  buf_block_t*    block;
  ulint           page_no;
  
  // 获取表空间头
  header = fsp_get_space_header(space, zip_size, mtr);
  
  // 尝试从碎片区分配
  block = fsp_alloc_free_page_from_free_frag(header, hint, mtr);
  
  if (block) {
    return block;
  }
  
  // 尝试分配新的碎片区
  block = fsp_alloc_free_extent_and_get_page(header, hint, mtr);
  
  return block;
}
```

## 学习要点总结

### 存储层次理解
1. **表空间**: 最高层的存储单位，包含多个段
2. **段**: 逻辑存储单位，对应索引或数据
3. **区**: 物理存储单位，64个连续页面
4. **页面**: 最小I/O单位，默认16KB

### 页面格式掌握
1. **通用结构**: 文件头、页面头、记录、目录、文件尾
2. **记录格式**: Compact、Dynamic等不同格式
3. **索引组织**: B+树的物理存储实现
4. **压缩技术**: 节省存储空间的压缩页面

### 空间管理机制
1. **区管理**: 空闲区、碎片区、满区的状态转换
2. **页面分配**: 从碎片区到完整区的分配策略
3. **空间回收**: 页面删除和空间重用机制
4. **碎片整理**: 页面重组和空间优化

### 性能优化考虑
1. **顺序访问**: 连续页面的物理存储优化
2. **空间利用**: 页面填充因子和空间效率
3. **压缩比例**: 压缩页面的存储和性能平衡
4. **缓存友好**: 页面大小和缓存行的匹配

## 实践建议

1. **工具使用**: 使用innodb_ruby等工具分析页面结构
2. **十六进制分析**: 直接分析.ibd文件的二进制格式
3. **参数调优**: 理解页面大小、压缩等参数的影响
4. **空间监控**: 监控表空间使用情况和碎片程度
5. **性能测试**: 测试不同存储格式的性能差异

## 调试和分析工具

### 1. InnoDB页面分析
```bash
# 使用innodb_space工具分析页面
innodb_space -s ibdata1 space-page-type-regions
innodb_space -s ibdata1 -p 3 page-dump

# 使用hexdump分析二进制格式
hexdump -C table.ibd | head -20
```

### 2. 表空间信息查询
```sql
-- 查看表空间信息
SELECT * FROM INFORMATION_SCHEMA.INNODB_SYS_TABLESPACES;

-- 查看表的存储信息
SELECT * FROM INFORMATION_SCHEMA.INNODB_SYS_TABLES 
WHERE NAME = 'test/user_table';

-- 查看页面类型分布
SELECT * FROM INFORMATION_SCHEMA.INNODB_BUFFER_PAGE_LRU 
WHERE TABLE_NAME = 'user_table';
```

## 下一步学习

完成数据存储格式学习后，建议继续学习：
1. InnoDB架构图的绘制和整理
2. 并发控制机制的深入分析
3. 事务系统和MVCC的实现原理
4. 性能监控和调优技术

通过深入理解InnoDB的数据存储格式，为掌握数据库系统的物理实现和性能优化打下坚实基础。