# 错置之境

以错置关系构成 310 幅竖屏超现实图像；最新增加的 100 幅采用极简构图，其中 30 幅描绘傍晚／夜间透出的暖光。全系列含 10 幅寺院意象。

[English](README.md) · 中文

[在线浏览](https://displaced-scenes-gallery.xiaosang.cc/) · [GitHub 源码仓库](https://github.com/holynova/displaced-scenes-gallery)

![错置之境线上图库预览](./assets/readme-preview.png)

## 手机扫码浏览

![错置之境在线图库二维码](./assets/qr.png)

## 内容

共 310 张作品。页面支持响应式图库、筛选、分批加载、键盘和触控友好的灯箱浏览，以及按需下载。用户提供的原图保存在 `incoming/`，本系列 AI 原图保存在 `generated/`；执行构建后由 Sharp 生成 AVIF、WebP、JPEG 缩略图与详情图。

## 本地预览

```bash
pnpm install
pnpm run build
pnpm run preview
```

更新作品后调整 `content/images.yml`，再运行 `pnpm run ingest` 和 `pnpm run validate`。`public/media/` 与 `src/data/` 是自动生成目录，不要手工编辑。

## 发布到 Cloudflare Pages

```bash
pnpm run build
pnpm run deploy:cloudflare -- --project-name displaced-scenes-gallery --branch main
```

## 许可

图库程序源自 [Image Gallery Template](https://github.com/holynova/image-gallery-template)，其 MIT 许可仅适用于复用的程序代码。图片作品不附带开源复用许可；引用或再发布请先取得权利人许可。
