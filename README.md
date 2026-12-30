# Bian's Travel Map（边的旅行地图）

修改自 [dmego](https://github.com/dmego/home.github.io) 和 [vno](https://github.com/onevcat/vno-jekyll) 模板，纯静态站点，部署在 Cloudflare Workers（Static Assets）。

## 目录结构

```
.
├─ public/                 # 站点根目录（部署内容）
│  ├─ index.html           # 首页（个人主页模板，访问 / 直接显示）
│  ├─ 404.html             # 404 页面（保留在根目录以启用 Cloudflare 404-page）
│  ├─ favicon.ico
│  ├─ apple-touch-icon.jpg
│  ├─ assets/              # 本地样式、脚本、字体、图片
│  └─ src/
│     └─ map.html          # 地图页（/src/map.html）
├─ wrangler.jsonc          # Cloudflare Workers 配置
├─ package.json
└─ README.md
```

## 页面与目录约定

- `/` 由 `public/index.html` 直接呈现（原 `home.html` 个人主页模板）。
- 除首页外，新增的 HTML 页面统一放到 `public/src/`，例如 `public/src/map.html` 对应 `/src/map.html`。这样 `public/` 根目录保持干净，对 Cloudflare 部署没有影响；只是页面内引用根目录资源时要写成 `../assets/...` 或 `/assets/...`。
- `404.html` 是特例：Cloudflare 的 `not_found_handling: 404-page` 只识别站点根目录（或请求路径）上的 `404.html`，因此它保留在 `public/` 根目录，不放进 `src/`。
- 资源引用：`vno.css`、jQuery、樱花脚本、`main.js` 使用 `npm.elemecdn.com` CDN；`iconfont.css`、头像、favicon、apple-touch-icon 使用本地文件。

## 修改页面内容

- 首页（原 `home.html`）：`public/index.html`
  - 头像：`./assets/img/headimg.png`
  - 网站图标：`./favicon.ico`、`./apple-touch-icon.jpg`
  - 背景壁纸 API：`panel-main__inner` 的 `style` 属性
  - 一言 API：`assets/js/main.js`
  - 邮箱 base64 加密：`decryptEmail(...)`
  - 导航/社交链接：占位地址（`你的地址`、`你的github地址` 等）
  - 原模板自带的 Google Analytics 代码已移除；需要时自行加回
- 地图页：`public/src/map.html`（MapLibre GL JS + OpenFreeMap，外部 CDN；图标引用 `../favicon.ico`）

## 本地预览

```powershell
npm install
npm run dev
```

或直接运行 `npx wrangler dev`。

## 部署到 Cloudflare Workers

1. 将仓库推送到 GitHub 的 `main` 分支。
2. Cloudflare Dashboard → Workers & Pages → Create application → GitHub → 选择本仓库。
3. Build command 留空（纯静态无需构建）；Deploy command 保持默认的 `npx wrangler deploy`（或 `npm run deploy`）。
4. 在 Dashboard 中填写的 Worker 名称必须与 `wrangler.jsonc` 的 `name`（`bians-travel-map`）一致，否则构建失败。
5. 之后每次 push 到 `main` 分支会自动构建并部署。

## 致谢

- [dmego](https://github.com/dmego/home.github.io)
- [vno](https://github.com/onevcat/vno-jekyll)
- iconfont 图标
- 原模板作者
