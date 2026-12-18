# KeyStack Starter

面向 [KeyStack](https://github.com/techstay/hugo-theme-keystack) 机械桌面风格 Hugo 主题的独立 Hugo Module 起步模板（支持英 / 简中 / 日三语）。

[English](README.md) | **简体中文**

## 一键部署

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Ftechstay%2Fkeystack-starter&project-name=keystack-blog&repository-name=keystack-blog)
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/techstay/keystack-starter)

也可以直接在 GitHub 点击 **Use this template** 创建自己的博客仓库。

## 环境要求

- [Hugo Extended](https://gohugo.io/installation/) `0.171.0` 及以上（`vercel.json` 与 `netlify.toml` 已固定为 `0.172.3`）
- [Go](https://go.dev/dl/) `1.23` 及以上（用于拉取 Hugo Module）

## 本地预览

```sh
hugo server
```

打开 <http://localhost:1313/>（英文）、<http://localhost:1313/zh/>（简体中文）或 <http://localhost:1313/ja/>（日语）即可浏览。

## 更新主题

```powershell
# 同步 main 分支最新提交
.\UpdateTheme.ps1

# 或指定发布标签 / 提交哈希
.\UpdateTheme.ps1 v1.0.0
```

跨平台命令：

```sh
GOPROXY=direct hugo mod get github.com/techstay/hugo-theme-keystack@main
hugo mod tidy
```

## 部署说明

- **Vercel**：已配置好 `vercel.json`（自动安装 `golang` 与 `jq` 并调用主题的 `scripts/build.mjs`，自动识别 `VERCEL_PROJECT_PRODUCTION_URL` / `VERCEL_URL` / `KEYSTACK_BASE_URL`；仅在生产环境且配置了 Algolia 密钥时同步搜索索引）。
- **Netlify**：已配置好 `netlify.toml`（发布目录为 `public`）。
- **GitHub Pages**：已自带 `.github/workflows/pages.yml`，在仓库 **Settings → Pages → Source** 中选择 **GitHub Actions** 即可自动部署。

## 许可证

[MIT](LICENSE)
