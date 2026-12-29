# TinadecBlog

纯粹的双语博客内容仓库，作为 [ai.lincube.top/blog/](https://ai.lincube.top/blog/) 与 [ai.lincube.top/en/blog/](https://ai.lincube.top/en/blog/) 的唯一内容源（旧版 Astro 代码已归档保留在 `archive/astro` 分支）。

## 目录结构

```text
TinadecBlog/
├── blog.config.json              # 博客头图、标题、副标题与双语分类定义
├── images/                       # 头图、文章封面图与正文插图
│   └── hero.jpg
├── papers/                       # PDF 论文存放处 + papers.json 双语元数据
│   ├── papers.json
│   └── README.md
├── posts/
│   ├── zh/                       # 中文 Markdown 文章
│   └── en/                       # 英文 Markdown 文章（同名文件自动配对 hreflang）
└── .github/workflows/
    └── trigger-official-web.yml  # 推送后自动触发官网重建
```

## 存放 PDF 论文

将 `.pdf` 文件放入 `papers/` 目录（非 Markdown），可选在 `papers/papers.json` 中补充中英文标题、摘要、作者、日期与标签，详见 [papers/README.md](./papers/README.md)。推送后会自动同步至官网 `/papers/` 与 `/en/papers/`。

## 新增文章

在 `posts/zh/<slug>.md` 与 `posts/en/<slug>.md` 下创建同名 Markdown 文件：

```md
---
title: 文章标题
description: 文章摘要（用于列表卡片与 SEO 描述）
pubDate: 2026-12-29
lang: zh-CN
category: engineering
author: Tinadec
tags: [Architecture, Runtime]
cover: /images/your-cover.jpg
featured: false
draft: false
---

正文内容（支持标准 Markdown 与 GFM 表格、代码块高亮、引用与列表）。
```

- `category` 使用 `blog.config.json` 中定义的稳定键名（`company`、`product`、`engineering`、`design`），自动映射到中英文名称、分类页 `/blog/category/<key>/` 与 `/en/blog/category/<key>/`。
- 图片统一放到 `images/` 目录，并在文章或 `cover` 中写 `/images/xxx.jpg`，构建时自动同步到官网 `/media/blog/xxx.jpg`。
- 设为 `draft: true` 的文章不会发布到线上。
- 推荐尺寸：博客头图 `hero.jpg` 使用 `1600×720`（或 `16:9`），文章封面使用 `1280×720`（`16:9`）。

## 自动发布配置

1. 在 `Tinadec/TinadecBlog` → **Settings → Secrets** 添加 `OFFICIAL_WEB_DISPATCH_TOKEN`（对 `Tinadec/TinadecOfficalWeb` 拥有 `contents: write` 权限的 Fine-grained PAT）。
2. 在 `Tinadec/TinadecOfficalWeb` → **Settings → Secrets** 添加 `CLOUDFLARE_API_TOKEN`（拥有 Workers 部署权限）。
3. 之后每次向 `main` 推送 `posts/**`、`images/**` 或 `blog.config.json`，都会自动触发官网构建并部署到 Cloudflare Workers。
