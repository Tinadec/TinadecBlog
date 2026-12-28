---
title: What Our Blog Pipeline Includes
description: An overview of the hero banner, bilingual routes, category archives, search, static SEO metadata, and RSS feeds.
pubDate: 2026-06-25
lang: en
category: product
author: Tinadec
tags: [Planning, SEO]
cover: /images/blog-plan.jpg
featured: true
draft: false
---

The blog publishing pipeline ships with a complete, lightweight editorial experience:

1. A **Blog Hero Banner** configured directly from `blog.config.json` and `images/hero.jpg`
2. Bilingual index pages at `/blog/` and `/en/blog/` with featured cards, keyword search, and category/tag filtering
3. Dedicated category archives at `/blog/category/[key]/` and `/en/blog/category/[key]/` with independent SEO metadata
4. Bilingual article pages at `/blog/[slug]/` and `/en/blog/[slug]/` with cover art, sticky TOC, and related posts
5. Dedicated RSS feeds at `/blog/rss.xml` and `/en/blog/rss.xml`
6. Per-post `<title>`, `description`, Open Graph tags, `hreflang` alternates, `BlogPosting` JSON-LD, and sitemap entries

## Pure-Content Schema

Categories, titles, subtitles, and the hero image live in `blog.config.json`, while articles stay under `posts/zh/` and `posts/en/`. Matching filenames automatically pair posts with reciprocal `hreflang` links.
