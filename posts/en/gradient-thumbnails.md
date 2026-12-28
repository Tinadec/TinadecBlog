---
title: Deterministic Monochrome Thumbnails Instead of Placeholders
description: Generating stable Zinc tonal gradients from each post slug so index cards remain crisp even without custom cover art.
pubDate: 2026-06-14
lang: en
category: engineering
author: Tinadec
tags: [Design, Engineering]
cover: /images/gradient-thumbnails.jpg
draft: false
---

Not every post ships with custom illustration. When `cover` is omitted, we hash the post slug into a deterministic monochrome Zinc gradient so every card stays cohesive.

## How It Works

Hashing the slug produces a repeatable angle and tonal band — the same article always renders identically with zero layout flicker.

```ts
export function monochromeSurfaceFor(seed: string) {
  let h = 0;
  for (let i = 0; i < seed.length; i++) {
    h = (h * 31 + seed.charCodeAt(i)) >>> 0;
  }
  const angle = 115 + (h % 90);
  const stop = 14 + (h % 12);
  return `linear-gradient(${angle}deg, hsl(240 5% ${stop + 10}%), hsl(240 6% ${stop}%))`;
}
```

When you have real artwork, drop it into `images/` and set `cover: /images/your-image.jpg` in frontmatter to override the default surface.
