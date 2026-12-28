---
title: Welcome to the Tinadec Blog
description: Our first sample post explaining the bilingual blog repository layout, authoring rules, and automatic publishing to ai.lincube.top.
pubDate: 2026-06-28
lang: en
category: Company
author: Tinadec
tags: [Blog, Engineering]
featured: true
draft: false
---

Welcome to the Tinadec blog. All articles live in the `Tinadec/TinadecBlog` repository and are built directly into [ai.lincube.top/en/blog/](https://ai.lincube.top/en/blog/) with full Chinese and English support.

Create Markdown files with **matching filenames (slugs)** inside `src/content/blog/zh/` and `src/content/blog/en/`. Each post uses the following frontmatter:

```md
---
title: Post Title
description: Concise summary for cards and SEO metadata
pubDate: 2026-12-29
lang: en
category: Product
author: Your Name
tags: [TagOne, TagTwo]
featured: false
draft: false
---
```

## Authoring & Sync Workflow

- Stick to standard `.md` files (GFM tables, syntax-highlighted code blocks, quotes, and lists work out of the box)
- Place images under `public/images/`; they are synced to `/media/blog/` during the website build
- Pushing to `main` triggers a rebuild of `TinadecOfficalWeb`, emitting static HTML, `hreflang`, sitemap entries, and RSS feeds
- Set `draft: true` to keep a post out of production
