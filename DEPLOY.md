# liury23 — 静态站点

纯静态站点，无构建步骤。Cloudflare Workers 直接部署 `public/` 目录。

## 结构

```
wrangler.jsonc      # Workers 配置（assets.directory = ./public）
public/
  index.html        # 首页
  styles.css        # 样式
```

## 本地预览

```bash
npx wrangler dev
```

## 部署

```bash
npx wrangler deploy
```

## 推到 GitHub 让 Workers Builds 自动构建

```bash
git init
git add .
git commit -m "init: static site"
git branch -M main
git remote add origin git@github.com:<你的用户名>/Liury23.git
git push -u origin main
```

推送后 Workers Builds 会自动触发构建，构建命令留空、部署命令保持 `npx wrangler deploy` 即可。

## 加页面

在 `public/` 下新建 `.html` 文件即可，例如 `public/about.html` → 访问 `/about.html`。

## 自定义域名

构建成功后在 Worker 的 **Domains** 标签页绑定 `liury.dev`（需该域名区域已激活）。
