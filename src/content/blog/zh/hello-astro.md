---
title: 欢迎来到 Tinadec 博客
description: 第一篇示例文章，介绍双语博客的内容仓库结构、写作规范与官网自动同步方式。
pubDate: 2026-06-28
lang: zh-CN
category: 公司
author: Tinadec
tags: [Blog, 工程]
featured: true
draft: false
---

这是第一篇示例文章。博客内容统一维护在 `Tinadec/TinadecBlog` 仓库中，并在官网 [ai.lincube.top/blog/](https://ai.lincube.top/blog/) 自动构建发布，提供中英文双语访问。

你可以在 `src/content/blog/zh/`（中文）和 `src/content/blog/en/`（英文）目录下按**相同文件名（slug）**新增 Markdown 文件，每篇文章包含 frontmatter：

```md
---
title: 文章标题
description: 文章摘要
pubDate: 2026-12-29
lang: zh-CN
category: 产品
author: 你的名字
tags: [标签一, 标签二]
featured: false
draft: false
---
```

## 内容与同步机制

- 统一使用纯 `.md`（支持 GFM 表格、代码高亮、引用与列表）
- 图片资源放到 `public/images/`，构建时自动同步到官网 `/media/blog/`
- 推送 `main` 分支后触发 `TinadecOfficalWeb` 重建并生成完整静态 SEO 页面、站点地图与 RSS
- 将 `draft: true` 设为草稿即可跳过线上发布
