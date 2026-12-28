---
title: 用 CSS 变量组织一套可切换的主题
description: 为什么把配色和尺寸都收敛到 CSS 变量里，换肤会变得非常简单。
pubDate: 2026-06-20
lang: zh-CN
category: design
author: Tinadec
tags: [CSS, 主题]
cover: /images/theme-with-css-vars.jpg
featured: true
draft: false
---

官网与博客把所有视觉相关的值都收敛到了 CSS 变量里：背景、表面、边框、文字、强调色、圆角与容器宽度。

## 好处

- 换配色只改一处，不用全局搜索替换
- 深色/浅色切换只是换一组变量
- 组件里只引用语义变量，文章排版与代码高亮也能自动跟随主题

```css
:root {
  --bg-primary: #09090b;
  --text-primary: #fafafa;
  --border-muted: rgba(255, 255, 255, 0.08);
}
```

## 想做浅色版？

在 `:root` 中定义浅色数值，在 `.dark` 中覆盖为深色数值，再配合 `localStorage` 与 `prefers-color-scheme` 即可实现零闪烁切换。
