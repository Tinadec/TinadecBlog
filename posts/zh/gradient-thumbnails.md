---
title: 缺省缩略图：用确定性纹理代替占位图
description: 没有配图时，用文章 slug 生成稳定的单色灰度梯度封面，列表依然克制耐看。
pubDate: 2026-06-14
lang: zh-CN
category: engineering
author: Tinadec
tags: [设计, 工程]
cover: /images/gradient-thumbnails.jpg
draft: false
---

列表页并不是每篇文章都有单独设计的封面图。于是我们做了一个稳定的降级方案：没有配置 `cover` 时，用文章 `slug` 哈希生成一张单色 Zinc 灰度梯度封面。

## 思路

把字符串哈希成稳定的角度与灰度区间，同一篇文章每次构建和刷新呈现的纹理完全一致，不会闪烁。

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

想用真实配图时，把图片放到 `images/` 并在 frontmatter 里添加 `cover: /images/xxx.jpg` 即可覆盖默认封面。
