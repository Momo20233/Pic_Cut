# Pic Cut

可视化精确图片裁剪工具。上传图片后，可以手动移动固定比例裁剪框，实时预览最终保留内容，并导出指定像素尺寸的 JPG 或 PNG 图片。

## 功能

- 目标宽高输入
- 常用尺寸：854×480、1200×675、1080×1080、750×422
- 固定比例裁剪框
- 图片缩放、裁剪框移动和调整
- 半透明遮罩与实时预览
- JPG / PNG 导出
- JPG 质量设置
- 多张图片逐张处理
- 导出文件名格式：`原文件名_cropped_854x480.jpg`

## 使用方式

直接打开 `index.html` 即可使用。

如果要让所有人通过网页访问，可以在 GitHub 仓库中开启 GitHub Pages：

1. 打开仓库 Settings
2. 进入 Pages
3. Source 选择 `Deploy from a branch`
4. Branch 选择 `main`，目录选择 `/root`
5. 保存后等待 GitHub 生成访问地址

## 技术

- HTML
- CSS
- JavaScript
- Cropper.js
