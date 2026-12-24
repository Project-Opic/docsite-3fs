# docsite-3fs

> 简体中文: [README-zh.md](README-zh.md)

[![GitHub Pages](https://img.shields.io/website?url=https%3A%2F%2Fproject-opic.github.io%2Fdocsite-3fs%2F&label=GitHub%20Pages)](https://project-opic.github.io/docsite-3fs/)
[![Deploy](https://github.com/Project-Opic/docsite-3fs/actions/workflows/github-pages.yaml/badge.svg)](https://github.com/Project-Opic/docsite-3fs/actions/workflows/github-pages.yaml)
[![Hugo](https://img.shields.io/badge/Hugo-0.172.0-FF4088?logo=hugo&logoColor=white)](https://gohugo.io/)
[![Oink](https://img.shields.io/badge/Theme-Oink%20v1.9.1-2E7D32)](https://github.com/pgsty/oink)

[Live Site](https://project-opic.github.io/docsite-3fs/) | [Content](#content) | [Build](#build) | [Deployment](#deployment)

**docsite-3fs is the source-analysis documentation site of the OPIC project**: a full reverse-engineering study of DeepSeek 3FS (`deepseek-ai/3FS`, `vnext` branch @ `721c286b`) written as a 16-chapter evidence-graded book, plus a complete 42-page Chinese translation archive of DeepWiki's 3FS coverage.

The book is built for AI Infra engineers, storage operators and capacity planners: every claim is traced to source code with stable IDs and a reproducible verification chain (`PASS / ERROR = 0`), covering the control plane, data plane, CR/EC state machines, BIBD data placement, physical data models and architecture trade-offs.

This repository contains the Hugo site source, 16 chapters + appendix A (36 references with clickable superscript citations), the DeepWiki cross-validation chapter (ch17), the 42-page translated archive, and inline SVG architecture diagrams generated from the same source as the offline e-book.

## Live Site

**https://project-opic.github.io/docsite-3fs/**

## Content

| Section | Contents |
|---|---|
| [`content/docs/ch01–ch16`](https://project-opic.github.io/docsite-3fs/docs/) | 16-chapter book manuscript + appendix A (36 references, all in-text superscript citations clickable) |
| [`content/docs/ch17.md`](https://project-opic.github.io/docsite-3fs/docs/ch17/) | DeepWiki cross-validation and engineering increments (42-page index with DW citation system) |
| [`content/docs/deepwiki/`](https://project-opic.github.io/docsite-3fs/docs/deepwiki/) | DeepWiki 3FS full 42-page Chinese translation archive (page-by-page, anchored to DeepWiki main @ `aa790ac3`) |

Architecture diagrams are rendered as inline SVG (13 figures, single-source with the HTML e-book via the shared diagram generator); offline search index, dark mode and foldable sidebar are enabled.

## Build

Prerequisites: Hugo **0.172.0** (compatibility window of Oink v1.9.1: 0.170.0 breaks the search-index JSON, 0.173.0 raises a template error), Go 1.27+.

```bash
hugo --cleanDestinationDir   # output in public/
hugo serve                   # local preview at http://127.0.0.1:1313
```

## Deployment

`.github/workflows/github-pages.yaml` builds and publishes on every push to `main` (also supports manual `workflow_dispatch`). The build passes `--baseURL` from `actions/configure-pages`, and the Oink theme module is fetched via `go mod download`.
