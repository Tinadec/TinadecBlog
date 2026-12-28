---
title: Organizing Switchable Themes with CSS Variables
description: Why centralizing palette tokens and spacing scales in CSS variables makes dark and light theming effortless.
pubDate: 2026-06-20
lang: en
category: design
author: Tinadec
tags: [CSS, Theming]
cover: /images/theme-with-css-vars.jpg
featured: true
draft: false
---

Both the main Tinadec site and the blog express every visual decision through CSS custom properties: surfaces, borders, text hierarchy, radii, and container widths.

## Why It Works

- Update the palette in a single place instead of sweeping through components
- Switching between light and dark modes simply swaps variable values
- Article typography and syntax highlighting automatically inherit semantic tokens

```css
:root {
  --bg-primary: #09090b;
  --text-primary: #fafafa;
  --border-muted: rgba(255, 255, 255, 0.08);
}
```

## Adding a Light Mode

Define light values on `:root`, override them inside `.dark`, and toggle the class before first paint via `localStorage` and `prefers-color-scheme` to avoid flash-of-wrong-theme.
