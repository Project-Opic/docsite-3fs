# docsite-3fs

> English: [README.md](README.md)

[![GitHub Pages](https://img.shields.io/website?url=https%3A%2F%2Fproject-opic.github.io%2Fdocsite-3fs%2F&label=GitHub%20Pages)](https://project-opic.github.io/docsite-3fs/)
[![Deploy](https://github.com/Project-Opic/docsite-3fs/actions/workflows/github-pages.yaml/badge.svg)](https://github.com/Project-Opic/docsite-3fs/actions/workflows/github-pages.yaml)
[![Hugo](https://img.shields.io/badge/Hugo-0.172.0-FF4088?logo=hugo&logoColor=white)](https://gohugo.io/)
[![Oink](https://img.shields.io/badge/Theme-Oink%20v1.9.1-2E7D32)](https://github.com/pgsty/oink)

[线上站点](https://project-opic.github.io/docsite-3fs/) | [内容](#内容) | [构建](#构建) | [部署](#部署)

**docsite-3fs 是 OPIC 项目的源码分析文档站**：对 DeepSeek 3FS（`deepseek-ai/3FS`，`vnext` 分支 @ `721c286b`）的全量逆向工程研究，以证据分级方式写成 16 章专业书稿，并附 DeepWiki 3FS 全部 42 页的完整中文译存。

书稿面向 AI Infra 定制开发工程师、存储系统运维工程师与技术选型架构师：所有结论均可溯源到源码，建立稳定 ID 与可复核证据链（自动校验 `PASS / ERROR = 0`），覆盖控制面、数据面、CR/EC 状态机、BIBD 数据放置、物理数据模型与架构权衡。

本仓库包含 Hugo 站点源码、16 章正文 + 附录 A（36 条参考文献，正文上标引用全部可点击）、DeepWiki 交叉验证章（ch17）、42 页译存档案，以及与离线电子书同源生成的内联 SVG 架构图。

## 线上站点

**https://project-opic.github.io/docsite-3fs/**

## 内容

| 栏目 | 说明 |
|---|---|
| [`content/docs/ch01–ch16`](https://project-opic.github.io/docsite-3fs/docs/) | 16 章专业书稿 + 附录 A（36 条参考文献，正文上标引用全部可点击锚点） |
| [`content/docs/ch17.md`](https://project-opic.github.io/docsite-3fs/docs/ch17/) | DeepWiki 交叉验证与工程增量（DW 引用体系 + 42 页译存索引） |
| [`content/docs/deepwiki/`](https://project-opic.github.io/docsite-3fs/docs/deepwiki/) | DeepWiki 3FS 全部 42 页中文译存（逐页精翻，锚定 DeepWiki main @ `aa790ac3`） |

架构图以内联 SVG 渲染（13 幅，与 HTML 电子书同一生成器单一内容源）；离线搜索、暗色模式与折叠侧栏已启用。

## 构建

依赖：Hugo **0.172.0**（Oink v1.9.1 兼容窗口：0.170.0 搜索索引 JSON 转义失效，0.173.0 模板错误）、Go 1.27+。

```bash
hugo --cleanDestinationDir   # 产物在 public/
hugo serve                   # 本地预览 http://127.0.0.1:1313
```

## 部署

`.github/workflows/github-pages.yaml`：push main 自动构建发布（也支持手动 workflow_dispatch）。
构建时以 `actions/configure-pages` 输出的项目页 URL 作为 `--baseURL`，主题模块经 `go mod download` 拉取。
