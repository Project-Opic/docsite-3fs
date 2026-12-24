---
title: "DW-0. 3FS 系统总览"
description: "Fire-Flyer File System（3FS）总览：面向 AI/ML 工作负载的高性能分布式文件系统，解耦架构、CRAQ 强一致、FDB 无状态元数据、USRBIO 零拷贝 I/O 与性能特征。"
weight: 1
search_keywords: [3FS, 系统总览, CRAQ, USRBIO, KVCache, RDMA]
---

> 译存自 [deepwiki.com/deepseek-ai/3FS](https://deepwiki.com/deepseek-ai/3FS)（主页，锚定 `main` 分支提交 `aa790ac3`）。涉及源码：`AGENTS.md`、`README.md`。

## 目的与范围

本文档全面概览 Fire-Flyer File System（3FS）——一个专为 AI 与机器学习工作负载设计的高性能分布式文件系统。它介绍系统的解耦（disaggregated）架构、关键设计原则与性能特征。

深入技术细节请参阅子页：系统架构（1.1，解耦架构、CRAQ 一致性模型、存储分层与支持的工作负载）、第三方依赖（1.2，RocksDB、FoundationDB、Folly 等外部依赖总览）。

## 什么是 3FS

3FS 是为应对 AI 训练与推理工作负载挑战而设计的分布式文件系统，利用现代 NVMe SSD 与 RDMA 网络提供共享存储层，简化分布式应用开发。

### 高层系统架构

3FS 由集群管理（`src/mgmtd/`）、元数据服务（`src/meta/`）、存储服务（`src/storage/`）与客户端等主要组件构成。

### 关键设计原则

| 原则 | 实现 | 收益 |
| --- | --- | --- |
| **解耦架构** | 聚合数千块 SSD 的吞吐量与数百个存储节点的网络带宽 | 访问与数据本地性无关；计算与存储可弹性伸缩 |
| **强一致性** | 链式复制与分摊查询（CRAQ） | 简化应用逻辑；提供强一致性保证 |
| **无状态元数据** | 元数据服务由 FoundationDB 支撑 | 元数据操作高可用、可水平扩展 |
| **零拷贝 I/O** | 基于共享内存环的 USRBIO API | 绕过 FUSE 瓶颈与内存拷贝开销 |

## 支持的工作负载

3FS 通过灵活的文件接口与高性能数据路径，覆盖多样的 AI/ML 工作负载模式：

- **数据准备（Data Preparation）**：利用层级目录结构高效管理大量中间输出。
- **数据加载器（Dataloaders）**：支持跨计算节点随机访问训练样本，消除预取与数据集 shuffle 的需要。
- **检查点（Checkpointing）**：支持大规模训练的高吞吐并行 checkpoint。
- **推理 KVCache**：作为 DRAM 缓存的低成本替代，提供高吞吐与显著更大的容量。

## 性能特征

3FS 依靠 RDMA 网络与 NVMe SSD 实现卓越性能：

- **集群带宽**：240 节点生产集群上聚合读带宽均值 0.96 TiB/s、峰值 4.67 TiB/s。
- **KVCache**：300 节点实例上维持聚合读带宽均值 6.3 TiB/s（峰值 10.8 TiB/s）、写带宽 530 GiB/s。

### 基准测试设施

- **fio engine for USRBIO**：位于 `benchmarks/fio_usrbio/` 的 FIO 插件，用于标准基准测试。
- **Storage Bench**：存储层压力测试工具。

## 系统组件与技术栈

3FS 采用多语言策略：C++ 承担核心服务与网络，Rust 承担存储引擎与系统工具。

| 类别 | 组件/库 | 用途 |
| --- | --- | --- |
| **核心服务** | C++20 | `mgmtd`、`meta`、`storage` 与 `fuse` |
| **存储引擎** | Rust（`chunk_engine`） | 高性能本地 SSD 管理 |
| **元数据存储** | FoundationDB | 文件元数据的事务性持久化 |
| **网络** | RDMA / InfiniBand | 低延迟、高带宽通信 |
| **客户端接口** | FUSE / USRBIO | POSIX 兼容性与直连高性能 I/O |

## 快速上手

克隆仓库并初始化子模块：

```bash
git clone https://github.com/deepseek-ai/3FS
cd 3FS
git submodule update --init --recursive
```

### 构建要求

- **编译器**：Clang/LLVM 18（`clang-18`、`clang++-18`）
- **Rust**：1.89+（构建镜像使用 Rust 1.100.1）
- **构建系统**：CMake 3.25+ 统一编排 C++（CMake）与 Rust（Cargo）构建

部署详见《集群搭建指南》（DW-11.1）。
