# 冬夜星愿 · 圣诞贺卡（静态托管包）

纯静态单文件，零外部依赖，无需构建、无需 Node 环境。

## 目录
- index.html   全部页面（HTML + CSS + JS + 字体 已内联，约 1.1 MB）

## 各平台部署要点

### GitHub Pages
1. 新建仓库（如 xmas-card），把本目录文件推到 main 分支
2. Settings -> Pages -> Source 选 Deploy from a branch -> main / root
3. 1 分钟后访问 https://<用户名>.github.io/xmas-card/

### Cloudflare Pages
Workers & Pages -> Create -> Pages -> Upload assets -> 拖入本目录 -> Deploy
访问 https://<项目名>.pages.dev

### Netlify
app.netlify.com/drop 拖入本目录（或整个文件夹）即可，可改项目名
访问 https://<项目名>.netlify.app

### Vercel
vercel.com -> Add New Project -> 上传本目录，Framework 选 Other

## 已知限制
- 原站的 /api/* 后端不存在：生成分享链接、二维码、分享记录不可用；
  贺卡制作、配色切换、照片圆球、背景音乐、预览表演正常。
- 生成链接按钮已加提示，点击会说明原因。