# lbjnin.win

`lbjnin.win` 的 Astro 静态站点（普通多页面网站：首页 / 关于 / 联系 / 404）。

## 目录结构

- `src/layouts/Layout.astro` —— 全站公共布局（导航、页脚、全局样式）
- `src/pages/index.astro` —— 首页
- `src/pages/about.astro` —— 关于
- `src/pages/contact.astro` —— 联系
- `src/pages/404.astro` —— 404 页面
- `public/` —— 原样复制的静态资源（favicon、robots.txt）
- `astro.config.mjs` —— 站点地址 `https://lbjnin.win` 与 sitemap 配置

要改文案，直接编辑 `src/pages/` 下对应的 `.astro` 文件即可。

## 本地开发

需要 Node.js ≥ 22.23.4 和 pnpm。

```bash
pnpm install
pnpm dev       # 本地预览 http://localhost:4321
pnpm build     # 构建到 dist/
pnpm preview   # 预览构建产物
```

> 说明：`.npmrc` 里的 `shamefully-hoist=true` 是为了兼容 Astro 7 + Vite 8（Rolldown）
> 在 pnpm 严格隔离布局下的依赖解析问题，请保留。

## 部署到 Cloudflare Pages

### 方式一：在 Cloudflare 控制台连接 Git 仓库（推荐，后续推送自动部署）

1. 把本项目推送到 GitHub / GitLab 仓库。
2. 打开 Cloudflare 控制台 → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**，选择仓库。
3. 构建配置：
   - Framework preset：`Astro`
   - Build command：`pnpm build`（或 `astro build`）
   - Build output directory：`dist`
   - 环境变量（如需要）：`NODE_VERSION = 22`
4. 部署完成后得到 `https://<project>.pages.dev` 地址。
5. 进入项目 → **Custom domains** → **Set up a custom domain**，填 `lbjnin.win`。
   因为域名托管在 Cloudflare，会自动添加 CNAME 记录。可另外添加 `www.lbjnin.win`。

### 方式二：本地用 wrangler 直接上传（不需要 Git）

```bash
pnpm build
npx wrangler pages deploy dist --project-name=lbjnin-win
```

首次运行会要求登录 Cloudflare 并创建项目。之后同样在项目 **Custom domains** 里绑定 `lbjnin.win`。

## 绑定域名 `lbjnin.win` 后的检查

- 打开 `https://lbjnin.win` 应看到首页。
- `https://lbjnin.win/about/`、`/contact/` 正常。
- `https://lbjnin.win/robots.txt`、`/sitemap-index.xml` 可访问。
- 证书会自动签发（Cloudflare 免费 SSL），通常几分钟内生效。

## 备注

- 站点使用 Astro 7（Vite 8），构建需要 Node ≥ 22.23.4；`Cloudflare Pages` 如默认 Node 版本过低，用环境变量 `NODE_VERSION=22`。
- 构建前若遇到 Astro 遥测写入目录失败，可设置 `ASTRO_TELEMETRY_DISABLED=1`。
- 参考：[Astro Cloudflare Pages 部署指南](https://docs.astro.build/en/guides/deploy/cloudflare/)
