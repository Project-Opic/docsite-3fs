# docsite-3fs

DeepSeek 3FS vnext 源码分析文档站（Hugo + [Oink](https://github.com/pgsty/oink) 主题）。

线上地址：`https://project-opic.github.io/docsite-3fs/`（GitHub Pages，push main 自动部署）

## 内容

- `content/docs/ch01–ch16` + 附录 A：16 章专业书稿（36 条参考文献，正文上标引用全部可点击锚点）
- `content/docs/ch17.md`：DeepWiki 交叉验证与工程增量
- `content/docs/deepwiki/`：DeepWiki 42 页全量中文译存（人工级精翻，逐页对应 deepwiki.com/deepseek-ai/3FS）
- 架构图以内联 SVG 渲染（与 HTML 电子书同源 `book/diagrams.py` 生成器）

## 本地构建

依赖：Hugo **0.172.0**（Oink v1.9.1 兼容窗口：0.170.0 搜索索引 JSON 转义失效，0.173.0 模板错误）、Go 1.27+

```bash
hugo --cleanDestinationDir   # 产物在 public/
hugo serve                   # 本地预览 http://127.0.0.1:1313
```

## GitHub Pages 部署

`.github/workflows/github-pages.yaml`：push main 自动构建发布（也支持手动 workflow_dispatch）。
构建时以 `actions/configure-pages` 输出的项目页 URL 作为 `--baseURL`，主题模块经 `go mod download` 拉取。
