---
title: 3FS 源码分析
linkTitle: 3FS 源码分析
description: DeepSeek 3FS vnext 全量源码逆向工程：从证据基线到 CR/EC 核心链路、物理数据模型与选型权衡的 16 章实证指南
weight: 20
type: docs
outputs: [HTML, print, RSS, markdown, LLMSFULL]
cascade:
  type: docs
  search_keywords: [3FS, DeepSeek, vnext, AI Infra, 源码分析, CRAQ, EC, FoundationDB, USRBIO, KVCache]
search_keywords: [3FS, DeepSeek, vnext, CRAQ, EC, USRBIO]
---

## 读者对象与阅读路径

本书面向 AI Infra 领域的三类工程角色。三者的关注点不同，但共享同一份可复核的证据基线：所有事实锚定 `deepseek-ai/3FS` 的 `vnext` 分支提交 `721c286b1c0ae99b7d2540bf40e2f954514ea707`（2026-12-23）[29](docs/appendix/#ref-29)[34](docs/appendix/#ref-34)。

- **定制开发工程师**：第 1–3 篇 → 第 6–8 篇 → 第 13、15、16 篇。先建立版本基线与五视图，再沿 KVCache 写/读主干深入 CR/EC 状态机、核心数据结构与设计模式。
- **系统运维工程师**：第 1–3 篇 → 第 5、9、10、13 篇。聚焦 Chunk Engine、BIBD 放置与扩容、配置分发与可观测性、以及故障处置与巡检命令。
- **技术选型架构师**：第 1–3 篇 → 第 11–14、16 篇。重点核对物理数据模型、性能/可靠性/容量口径、准入评估表与架构权衡矩阵。

## 版本锚点与口径声明

分析对象为 `deepseek-ai/3FS` 的 `vnext` 分支，锚定提交 `721c286b1c0ae99b7d2540bf40e2f954514ea707`（作者日期 2026-12-23 07:09:16 UTC / 15:09:16 +0800，提交说明 `fix(folly): stop calling nallocx without jemalloc on aarch64 (#538)`），共 2767 个 git 跟踪文件、约 57 MiB[29](docs/appendix/#ref-29)[34](docs/appendix/#ref-34)。核验日期 2026-12-24。

- **证据分级**：L0 一手（仓库源码、配置、官方 README、Git 元数据）；L1 随仓论文；L2 方法论经典与第三方交叉验证；L3 基于显式公式的推算。不同等级的数字严禁混用。
- **未做独立压测**：所有吞吐、延迟、命中率均来自官方 README 或随仓论文，引用时注明实例规模与观测窗口；TTL 与命中率的 README/论文差异显式分列。
- **unknown 显式保留**：FDB 与 RocksDB 值结构无独立 DDL，字段表中的长度、默认值、部分约束写 `unknown`，不伪造精度。
- **只分析不改上游**：按项目治理规则，上游开源项目不得随意修订；如需补丁须先评估必要性、内容与风险并经人工审核[6](docs/appendix/#ref-6)[34](docs/appendix/#ref-34)。
