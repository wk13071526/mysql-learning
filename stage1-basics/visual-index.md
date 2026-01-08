# MySQL源码学习可视化索引

## 概述

本索引提供MySQL源码学习过程中所有可视化图表的快速导航，帮助学习者快速定位所需的架构图和流程图。

## 图表分类索引

### 1. 项目结构图表

#### 1.1 整体结构
- [MySQL顶层目录结构图](./project-structure-diagrams.md#1-mysql顶层目录结构图) - 展示MySQL项目的完整目录结构
- [核心模块详细结构图](./project-structure-diagrams.md#2-核心模块详细结构图) - SQL模块和存储引擎模块的详细结构

#### 1.2 模块组织
- [SQL核心模块结构](./project-structure-diagrams.md#21-sql核心模块结构) - sql/目录的内部组织
- [存储引擎模块结构](./project-structure-diagrams.md#22-存储引擎模块结构) - storage/目录和InnoDB子模块

### 2. 依赖关系图表

#### 2.1 架构依赖
- [整体架构依赖关系](./project-structure-diagrams.md#31-整体架构依赖关系) - MySQL分层架构的依赖关系
- [核心模块交互关系](./project-structure-diagrams.md#32-核心模块交互关系) - 核心模块间的交互流程

#### 2.2 接口依赖
- [存储引擎接口依赖](./project-structure-diagrams.md#33-存储引擎接口依赖) - Handler接口和各存储引擎的关系
- [插件系统接口](./project-structure-diagrams.md#61-插件系统接口) - 插件系统的架构和接口关系

### 3. 数据流向图表

#### 3.1 SQL处理流程
- [SQL处理数据流](./project-structure-diagrams.md#41-sql处理数据流) - 从客户端请求到结果返回的完整流程
- [InnoDB内部数据流](./project-structure-diagrams.md#42-innodb内部数据流) - InnoDB存储引擎内部的数据处理流程

### 4. 构建系统图表

#### 4.1 编译依赖
- [构建系统依赖](./project-structure-diagrams.md#51-构建系统依赖) - CMake构建系统的依赖关系和最终产物

### 5. 学习指导图表

#### 5.1 学习路径
- [推荐学习顺序](./project-structure-diagrams.md#71-推荐学习顺序) - 结构化的MySQL源码学习路径

## 按学习阶段分类

### 第一阶段：基础准备
**推荐图表**：
1. [MySQL顶层目录结构图](./project-structure-diagrams.md#1-mysql顶层目录结构图)
2. [整体架构依赖关系](./project-structure-diagrams.md#31-整体架构依赖关系)
3. [推荐学习顺序](./project-structure-diagrams.md#71-推荐学习顺序)

**学习目标**：建立对MySQL项目整体结构的认知

### 第二阶段：核心模块理解
**推荐图表**：
1. [SQL核心模块结构](./project-structure-diagrams.md#21-sql核心模块结构)
2. [存储引擎模块结构](./project-structure-diagrams.md#22-存储引擎模块结构)
3. [核心模块交互关系](./project-structure-diagrams.md#32-核心模块交互关系)

**学习目标**：深入理解SQL层和存储引擎层的内部结构

### 第三阶段：流程分析
**推荐图表**：
1. [SQL处理数据流](./project-structure-diagrams.md#41-sql处理数据流)
2. [InnoDB内部数据流](./project-structure-diagrams.md#42-innodb内部数据流)

**学习目标**：掌握SQL处理和存储引擎的工作流程

### 第四阶段：接口设计
**推荐图表**：
1. [存储引擎接口依赖](./project-structure-diagrams.md#33-存储引擎接口依赖)
2. [插件系统接口](./project-structure-diagrams.md#61-插件系统接口)

**学习目标**：理解MySQL的可扩展性设计

## 图表使用建议

### 1. 初学者使用指南
- **第一步**：查看[MySQL顶层目录结构图](./project-structure-diagrams.md#1-mysql顶层目录结构图)，建立整体认知
- **第二步**：参考[推荐学习顺序](./project-structure-diagrams.md#71-推荐学习顺序)，制定学习计划
- **第三步**：根据学习进度，查看对应的详细模块图表

### 2. 进阶学习者使用指南
- **架构理解**：重点关注[整体架构依赖关系](./project-structure-diagrams.md#31-整体架构依赖关系)
- **流程分析**：深入研究[SQL处理数据流](./project-structure-diagrams.md#41-sql处理数据流)和[InnoDB内部数据流](./project-structure-diagrams.md#42-innodb内部数据流)
- **接口设计**：分析[存储引擎接口依赖](./project-structure-diagrams.md#33-存储引擎接口依赖)和[插件系统接口](./project-structure-diagrams.md#61-插件系统接口)

### 3. 图表阅读技巧
- **颜色含义**：不同颜色代表不同的模块类型或重要程度
- **箭头方向**：表示依赖关系或数据流向
- **分组框**：表示逻辑上相关的模块组合
- **虚线连接**：表示可选或条件性的关系

## 相关文档链接

- [项目结构分析](./project-structure.md) - 详细的文字描述和分析
- [架构概览](./architecture-overview.md) - MySQL整体架构的深入分析
- [学习方法指导](../learning-methods.md) - 源码学习的方法和技巧

## 更新说明

本索引会随着学习内容的深入而持续更新，新增的图表和分析会及时补充到相应分类中。

---

*最后更新：基于MySQL 8.0.25源码分析*