# 错置之境

把不属于此处的物件放进安静而辽阔的场景，组成一百一十幅竖屏超现实图像，含十幅寺院意象。

[简体中文](README.zh-CN.md)

![Collection preview](./incoming/01-%E6%B7%B1%E6%B0%B4%E5%8C%BA%E7%9A%84%E6%97%A9%E9%A4%90.png)

This repository contains 110 artworks, including 10 temple scenes. The site provides responsive image cards, collection filters, batched loading, a keyboard/touch lightbox, and on-demand downloads. Originals stay in `incoming/`; Sharp generates AVIF, WebP, and JPEG thumbnails and detail renditions during the build.

## Run locally

```bash
pnpm install
pnpm run build
pnpm run preview
```

After updating images, edit `content/images.yml`, then run `pnpm run ingest` and `pnpm run validate`. `public/media/` and `src/data/` are generated. This repository has no automatic hosting or portfolio registration.

The gallery code is adapted from the [MIT-licensed Image Gallery Template](https://github.com/holynova/image-gallery-template); that license applies only to the reused code. Artwork is not licensed for reuse. Please get permission from the rights holder before redistribution.
