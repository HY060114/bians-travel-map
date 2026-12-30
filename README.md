# Bian's Travel Map（边的旅行地图）

修改自 [dmego](https://github.com/dmego/home.github.io) 和 [vno](https://github.com/onevcat/vno-jekyll) 模板，已整理为自包含的纯静态站点，可直接部署到 Cloudflare Workers（Static Assets）。

## 目录结构

```
.
├─ public/                 # 站点根目录（部署内容）
│  ├─ index.html           # 根路径跳转页 → ./map.html
│  ├─ map.html             # 地图页（起步示例，可替换为自己的页面）
│  ├─ home.html            # 原个人主页模板
│  ├─ 404.html
│  ├─ favicon.ico
│  ├─ apple-touch-icon.jpg
│  └─ assets/
│     ├─ css/
│     ├─ js/
│     ├─ img/
│     └─ fonts/
├─ wrangler.jsonc          # Cloudflare Workers 配置
├─ package.json
└─ README.md
```

## 页面说明

- 访问站点根路径 `/` 时，`public/index.html` 会通过 meta refresh + JS 整页跳转到 `./map.html`（已加 `noindex`）。
- 原主题主页已改名为 `public/home.html`，可通过 `/home.html` 访问。
- `public/map.html` 使用 MapLibre GL JS + OpenFreeMap（免费、无需 API Key）作为起步示例，可直接替换成自己的内容。
- 样式、脚本、字体仍然通过 npm.elemecdn.com CDN 加载（`public/assets` 中保留了一份本地副本，需要离线或换源时可随时切换）。

## 修改主页内容

在 `public/home.html` 中修改标题、头像、链接、备案等（原 README 的说明仍然适用，路径改为 `public/...`）：

- 头像：`public/assets/img/headimg.png`
- 网站图标：`public/favicon.ico`、`public/apple-touch-icon.jpg`
- 背景壁纸 API：`home.html` 中 `panel-main__inner` 的 `style` 属性
- 一言 API：`public/assets/js/main.js`
- 邮箱 base64 加密：`home.html` 中 `decryptEmail(...)`
- 导航/社交链接：`home.html` 中的占位地址（`你的地址`、`你的github地址` 等）
- 原模板自带的 Google Analytics 代码已移除；需要时自行加回

## 本地预览

```powershell
npm install
npm run dev
```

或直接运行 `npx wrangler dev`。

## 部署到 Cloudflare Workers

1. 将仓库推送到 GitHub。
2. Cloudflare Dashboard → Workers & Pages → Create application → GitHub → 选择本仓库。
3. Build command 留空（纯静态无需构建）；Deploy command 保持默认的 `npx wrangler deploy`（或 `npm run deploy`）。
4. 在 Dashboard 中填写的 Worker 名称必须与 `wrangler.jsonc` 的 `name`（`bians-travel-map`）一致，否则构建失败。
5. 之后每次 push 到 `master` 分支会自动构建并部署。

## 致谢

- [dmego](https://github.com/dmego/home.github.io)
- [vno](https://github.com/onevcat/vno-jekyll)
- iconfont 图标
- 原模板作者
