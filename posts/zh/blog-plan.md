---
title: 这个博客框架包含哪些能力
description: 梳理纯文本内容仓库已经打通的头图、双语路由、分类归档、全文搜索、静态 SEO 与 RSS 能力。
pubDate: 2026-06-25
lang: zh-CN
category: product
author: Tinadec
tags: [规划, SEO]
cover: /images/blog-plan.jpg
featured: true
draft: false
---

这套博客发布链路已经具备完整且轻量的内容能力：

1. 顶部 **博客头图（Hero Banner）**，由内容仓库 `blog.config.json` 与 `images/hero.jpg` 统一驱动
2. `/blog/` 与 `/en/blog/` 中英文文章列表（精选卡片 + 关键词搜索 + 分类与标签筛选）
3. `/blog/category/[key]/` 与 `/en/blog/category/[key]/` 独立分类归档页（可直链收藏、独立 SEO）
4. `/blog/[slug]/` 与 `/en/blog/[slug]/` 双语文章详情页、封面图、吸顶目录与同分类推荐
5. `/blog/rss.xml` 与 `/en/blog/rss.xml` 双语 RSS 订阅源
6. 每篇文章自动生成 `<title>`、`description`、Open Graph、`hreflang`、`BlogPosting` JSON-LD 与站点地图条目

## 纯文本内容规范

所有分类、标题、副标题和头图均定义在 `blog.config.json`，文章正文位于 `posts/zh/` 与 `posts/en/`。中英文文章保持同名文件即可自动建立 `hreflang` 互链。
