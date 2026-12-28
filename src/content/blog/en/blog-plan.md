---
title: What Our Blog Pipeline Includes
description: An overview of the bilingual routes, static SEO metadata, sitemap integration, and RSS feeds built into the blog.
pubDate: 2026-06-25
lang: en
category: Product
author: Tinadec
tags: [Planning, SEO]
featured: true
draft: false
---

The blog publishing pipeline ships with the core primitives ready from day one:

1. Bilingual index pages at `/blog/` and `/en/blog/` with featured cards plus category and tag filters
2. Bilingual article views at `/blog/[slug]/` and `/en/blog/[slug]/` with sticky tables of contents
3. Dedicated RSS feeds at `/blog/rss.xml` and `/en/blog/rss.xml`
4. Per-post `<title>`, `description`, Open Graph tags, `hreflang` alternates, and `BlogPosting` JSON-LD
5. Automatic `sitemap.xml` entries and full semantic HTML inside `#app` for non-JS crawlers

## Content Schema

The schema is defined in `src/content.config.ts` and validates titles, descriptions, publish/update dates, language, categories, authors, tags, featured/draft flags, and cover images.

Matching filenames across `zh/` and `en/` automatically pair articles with reciprocal `hreflang` links.
