# 错置之境

把不属于此处的物件放进安静而辽阔的场景，组成一百一十幅竖屏超现实图像，含十幅寺院意象。

[English](README.md) · 中文

![错置之境作品预览](./incoming/01-%E6%B7%B1%E6%B0%B4%E5%8C%BA%E7%9A%84%E6%97%A9%E9%A4%90.png)

## 内容

共 100 张作品。页面支持响应式图库、筛选、分批加载、灯箱浏览、键盘/触控切换和按需下载。原图保存在 `incoming/`；执行构建后由 Sharp 生成 AVIF、WebP、JPEG 缩略图与详情图。

## 本地预览

```bash
pnpm install
pnpm run build
pnpm run preview
```

更新作品后调整 `content/images.yml`，再运行 `pnpm run ingest` 和 `pnpm run validate`。`public/media/` 与 `src/data/` 是自动生成目录，不要手工编辑。

## GitHub

源码仓库：[holynova/displaced-scenes-gallery](https://github.com/holynova/displaced-scenes-gallery)。本仓库只存源码与原图，不配置自动托管或作品集收录。

图库程序源自 [Image Gallery Template](https://github.com/holynova/image-gallery-template)，其 MIT 许可仅适用于复用的程序代码。图片作品不附带开源复用许可；引用或再发布请先取得权利人许可。
