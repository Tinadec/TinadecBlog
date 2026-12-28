---
title: 欢迎来到 Tinadec 博客
description: 第一篇示例文章，介绍纯文本双语内容仓库结构、头图与封面图规范，以及官网自动同步方式。
pubDate: 2026-06-28
lang: zh-CN
category: company
author: Tinadec
tags: [Blog, 工程]
cover: /images/hello-astro.jpg
featured: true
draft: false
---

这是第一篇示例文章。博客内容全部以纯文本 Markdown 维护在 `Tinadec/TinadecBlog` 仓库中（旧版 Astro 工程已归档在 `archive/astro` 分支），并在官网 [ai.lincube.top/blog/](https://ai.lincube.top/blog/) 自动构建发布，提供中英文双语访问。

你可以在 `posts/zh/`（中文）和 `posts/en/`（英文）目录下按**相同文件名（slug）**新增 Markdown 文件，每篇文章包含 frontmatter：

```md
---
title: 文章标题
description: 文章摘要
pubDate: 2026-12-29
lang: zh-CN
category: product
author: 你的名字
tags: [标签一, 标签二]
cover: /images/your-cover.jpg
featured: false
draft: false
---
```

## 内容与同步机制

- 仓库保持纯粹内容结构：`blog.config.json`（头图与双语分类）、`images/`（图片资源）、`posts/zh/` 与 `posts/en/`
- `cover` 与正文插图统一引用 `/images/xxx.jpg`，构建时自动同步至官网 `/media/blog/`
- 推送 `main` 分支后触发 `TinadecOfficalWeb` 重建并生成完整静态 SEO 页面、分类页、站点地图与 RSS
- 将 `draft: true` 设为草稿即可跳过线上发布
