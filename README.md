# Bian's Travel Map（边的旅行地图）

修改自 [dmego](https://github.com/dmego/home.github.io) 和 [vno](https://github.com/onevcat/vno-jekyll) 模板，纯静态站点，部署在 Cloudflare Workers（Static Assets）。

## 目录结构

```
.
├─ public/                 # 站点根目录（部署内容）
│  ├─ index.html           # 首页：整页跳转到 ./src/map.html
│  └─ src/
│     ├─ map.html          # 地图页（起步示例，可替换为自己的页面）
│     ├─ home.html         # 原个人主页模板
│     └─ 404.html          # 404 页面
├─ wrangler.jsonc          # Cloudflare Workers 配置
├─ package.json
└─ README.md
```

## 页面说明

- 访问站点根路径 `/` 时，`public/index.html` 通过 meta refresh + JS 整页跳转到 `./src/map.html`。
- 其余页面都在 `public/src/` 下：`/src/map.html`、`/src/home.html`、`/src/404.html`。
- 样式、脚本、字体、图片全部通过外部 CDN 加载（`https://npm.elemecdn.com/@mitr-yuzr/vno-dmego-yuzr@latest/...`），仓库内不再保存本地静态资源。
- 因为 `404.html` 位于 `src/`，Cloudflare 的 `not_found_handling: 404-page` 不会自动生效（它只识别站点根目录及请求路径上的 `404.html`），访问不存在的路径会得到 Cloudflare 默认 404 响应；自定义 404 页可直接访问 `/src/404.html`。若希望自动显示它，需要把 `404.html` 放回 `public/` 根目录。

## 修改页面内容

- 首页跳转目标：`public/index.html` 中的 `./src/map.html`
- 地图页：`public/src/map.html`（MapLibre GL JS + OpenFreeMap，均为外部链接）
- 个人主页模板：`public/src/home.html`
  - 头像：当前引用 CDN 上的默认头像，可换成自己的图片地址
  - 背景壁纸 API：`panel-main__inner` 的 `style` 属性
  - 一言 API：由 CDN 上的 `main.js` 提供，需要修改时需改为本地脚本
  - 邮箱 base64 加密：`decryptEmail(...)`
  - 导航/社交链接：占位地址（`你的地址`、`你的github地址` 等）
  - 原模板自带的 Google Analytics 代码已移除；需要时自行加回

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
