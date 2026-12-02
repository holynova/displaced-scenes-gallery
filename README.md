# 错置之境

A collection of 310 vertical surreal images where everyday objects meet unexpected natural and architectural settings. The newest 100 use minimalist compositions, including 30 dusk and night scenes with warm light spilling into cool surroundings; the full collection also includes 10 temple-inspired scenes.

[简体中文](README.zh-CN.md) · English

[Live gallery](https://displaced-scenes-gallery.xiaosang.cc/) · [Source repository](https://github.com/holynova/displaced-scenes-gallery)

![错置之境 live gallery preview](./assets/readme-preview.png)

## Open on your phone

Scan the QR code to visit the live gallery.

![QR code for 错置之境](./assets/qr.png)

## What's inside

This collection contains 310 artworks. The responsive gallery includes filters, batched loading, a keyboard and touch friendly lightbox, and on-demand downloads. User-provided originals are stored in `incoming/`, while AI-generated originals for this series are stored in `generated/`; Sharp creates AVIF, WebP, and JPEG thumbnails and detail renditions during the build.

## Run locally

```bash
pnpm install
pnpm run build
pnpm run preview
```

After changing the collection, update `content/images.yml`, then run `pnpm run ingest` and `pnpm run validate`. `public/media/` and `src/data/` are generated build inputs and outputs; do not edit them by hand.

## Deploy to Cloudflare Pages

```bash
pnpm run build
pnpm run deploy:cloudflare -- --project-name displaced-scenes-gallery --branch main
```

## License

The gallery code is adapted from the [MIT-licensed Image Gallery Template](https://github.com/holynova/image-gallery-template); that license applies only to the reused code. The artwork is not licensed for reuse. Please obtain permission from the rights holder before copying or redistributing it.
