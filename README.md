# SuperJPG2

SuperJPG2 是一个纯前端图片放大工具，支持对图片进行 2 倍或 4 倍放大，并提供高质量的放大效果。

## 功能特点

- 图片选择与预览
- 支持 2 倍和 4 倍放大
- 高质量图像处理
- 放大后图片下载

## 技术栈

- Vue 3
- TypeScript
- Ant Design Vue
- pica (高性能图像处理库)

## 本地开发

### 安装依赖

```bash
pnpm install
```

### 启动开发服务器

```bash
pnpm dev
```

### 构建生产版本

```bash
pnpm build
```

## 使用方法

1. 点击"选择图片"按钮上传图片
2. 选择放大倍数（2x 或 4x）
3. 点击"开始放大"按钮处理图片
4. 处理完成后，点击"下载图片"按钮保存处理后的图片

## 注意事项

- 图片放大过程可能需要一定时间，尤其是对大尺寸图片进行 4 倍放大时
- 为获得最佳效果，建议使用清晰度较高的原始图片
- 放大后的图片将以 PNG 格式下载，以保持最佳质量

## Recommended IDE Setup

[VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Type Support for `.vue` Imports in TS

TypeScript cannot handle type information for `.vue` imports by default, so we replace the `tsc` CLI with `vue-tsc` for type checking. In editors, we need [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) to make the TypeScript language service aware of `.vue` types.

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).
