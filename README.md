# EAT 静态站点

这是可直接部署到 GitHub Pages 的纯静态项目，无需安装依赖或构建。

## 部署

1. 将本目录所有文件推送到 GitHub 仓库。
2. 在仓库 **Settings → Pages** 中选择从分支部署。
3. 选择包含 `index.html` 的分支和根目录，保存即可。

## 目录

- `index.html`：页面结构
- `styles.css`：页面样式与动效
- `app.js`：点击、选中、跳转逻辑
- `assets/images/`：食物及流程图片
- `assets/random/`：点击食物时随机替换的图片
- `assets/svg/`：首页与结果页 SVG

所有资源都使用相对路径，GitHub Pages 可直接访问。
