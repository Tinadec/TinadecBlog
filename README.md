# TinadecBlog

`Tinadec/TinadecBlog` 是 [ai.lincube.top/blog/](https://ai.lincube.top/blog/)（以及 `/en/blog/`）的内容源仓库，同时保留了 Astro 本地预览能力。

## 目录

- `src/content/blog/zh/`：中文 Markdown 文章
- `src/content/blog/en/`：英文 Markdown 文章（保持与中文相同文件名以建立 `hreflang` 关联）
- `public/images/`：文章封面与插图（构建时同步到官网 `/media/blog/`）

## 写作格式

```md
---
title: 文章标题
description: 文章摘要
pubDate: 2026-12-29
lang: zh-CN
category: 产品
author: Tinadec
tags: [Blog, Engineering]
featured: false
draft: false
---

正文内容（推荐使用标准 Markdown）。
```

## 自动发布到官网（Plan B）

1. 在 `Tinadec/TinadecBlog` 仓库 Secret 中添加 `OFFICIAL_WEB_DISPATCH_TOKEN`（需对 `Tinadec/TinadecOfficalWeb` 具备 `contents: write` 或 `repo` 权限的 Fine-grained PAT）。
2. 在 `Tinadec/TinadecOfficalWeb` 仓库 Secret 中添加 `CLOUDFLARE_API_TOKEN`（具备 Workers 部署权限）。
3. 之后每次向 `main` 推送 `src/content/blog/**` 或 `public/images/**` 变更，会自动触发 `TinadecOfficalWeb` 构建并部署到 Cloudflare Workers。

## 本地预览（Astro）

```bash
npm install
npm run dev
```
