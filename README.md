# 错置之境

把错位物件嵌入细节饱满的日常与自然场景，组成 210 幅竖屏超现实图像，荒诞而真实，含 10 幅寺院意象。

[简体中文](README.zh-CN.md) · English

[Live gallery](https://displaced-scenes-gallery.xiaosang.cc/) · [Source repository](https://github.com/holynova/displaced-scenes-gallery)

![错置之境 live gallery preview](./assets/readme-preview.png)

## Open on your phone

Scan the QR code to visit the live gallery.

![QR code for 错置之境](./assets/qr.png)

## What's inside

This collection contains 210 artworks. The responsive gallery includes filters, batched loading, a keyboard and touch friendly lightbox, and on-demand downloads. User-provided originals are stored in `incoming/`, while AI-generated originals for this series are stored in `generated/`; Sharp creates AVIF, WebP, and JPEG thumbnails and detail renditions during the build.

## Run locally

```bash
pnpm install
pnpm run build
pnpm run preview
```

After changing the collection, update `content/images.yml`, then run `pnpm run ingest` and `pnpm run validate`. `public/media/` and `src/data/` are generated build inputs and outputs; do not edit them by hand.

## License

The gallery code is adapted from the [MIT-licensed Image Gallery Template](https://github.com/holynova/image-gallery-template); that license applies only to the reused code. The artwork is not licensed for reuse. Please obtain permission from the rights holder before copying or redistributing it.
