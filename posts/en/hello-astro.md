---
title: Welcome to the Tinadec Blog
description: Our first post introducing the pure-content bilingual repository, hero & cover guidelines, and automated publishing to ai.lincube.top.
pubDate: 2026-06-28
lang: en
category: company
author: Tinadec
tags: [Blog, Engineering]
cover: /images/hello-astro.jpg
featured: true
draft: false
---

Welcome to the Tinadec blog. Every article lives as pure Markdown inside `Tinadec/TinadecBlog` (with the former Astro site archived on the `archive/astro` branch) and builds directly into [ai.lincube.top/en/blog/](https://ai.lincube.top/en/blog/) with full Chinese and English support.

Create Markdown files with **matching filenames (slugs)** inside `posts/zh/` and `posts/en/`. Each post uses this frontmatter:

```md
---
title: Post Title
description: Concise summary for cards and SEO metadata
pubDate: 2026-12-29
lang: en
category: product
author: Your Name
tags: [TagOne, TagTwo]
cover: /images/your-cover.jpg
featured: false
draft: false
---
```

## Authoring & Sync Workflow

- Pure content layout: `blog.config.json` (hero image & bilingual categories), `images/` (media assets), `posts/zh/`, and `posts/en/`
- Reference images as `/images/xxx.jpg`; the build copies them to `/media/blog/`
- Pushing to `main` triggers a rebuild of `TinadecOfficalWeb`, emitting static HTML, category archives, `hreflang`, sitemap entries, and RSS feeds
- Set `draft: true` to keep a post out of production
