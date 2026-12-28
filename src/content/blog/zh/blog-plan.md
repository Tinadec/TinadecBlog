---
title: 这个博客框架包含哪些能力
description: 梳理博客已经准备好的页面、双语路由、静态 SEO 与 RSS 能力。
pubDate: 2026-06-25
lang: zh-CN
category: 产品
author: Tinadec
tags: [规划, SEO]
featured: true
draft: false
---

这个博客内容链路先把基础能力全部打通：

1. `/blog/` 与 `/en/blog/` 中英文文章列表（精选卡片 + 分类/标签筛选）
2. `/blog/[slug]/` 与 `/en/blog/[slug]/` 双语文章详情页与目录大纲
3. `/blog/rss.xml` 与 `/en/blog/rss.xml` 双语 RSS 订阅源
4. 每篇文章自动生成独立的 `<title>`、`description`、Open Graph、`hreflang` 与 `BlogPosting` JSON-LD
5. 自动写入官网 `sitemap.xml`，并向非 JS 爬虫输出完整正文

## 内容集合

文章 schema 定义在 `src/content.config.ts`，包含标题、摘要、发布日期、更新日期、语言、分类、作者、标签、是否精选、是否草稿和封面图字段。

中英文文章保持同名文件即可自动关联 `hreflang` 互链。
