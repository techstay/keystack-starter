# KeyStack Starter

Clean Hugo Module starter template for the [KeyStack](https://github.com/techstay/hugo-theme-keystack) mechanical desktop Hugo theme (English, Simplified Chinese, and Japanese).

**English** | [简体中文](README.zh-cn.md)

## One-click deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Ftechstay%2Fkeystack-starter&project-name=keystack-blog&repository-name=keystack-blog)
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/techstay/keystack-starter)

Or click **Use this template** on GitHub to create your own repository.

## Requirements

- [Hugo Extended](https://gohugo.io/installation/) `0.171.0` or later (`vercel.json` and `netlify.toml` pin `0.172.3`)
- [Go](https://go.dev/dl/) `1.23` or later (for Hugo Modules)

## Local development

```sh
hugo server
```

Open <http://localhost:1313/> (English), <http://localhost:1313/zh/> (Simplified Chinese), or <http://localhost:1313/ja/> (Japanese).

## Updating the theme

```powershell
# Track latest main commit
.\UpdateTheme.ps1

# Or pin a release tag / commit SHA
.\UpdateTheme.ps1 v1.0.0
```

Or cross-platform:

```sh
GOPROXY=direct hugo mod get github.com/techstay/hugo-theme-keystack@main
hugo mod tidy
```

## Deployment notes

- **Vercel**: Configured via `vercel.json` (`dnf install -y golang jq` and delegates to the theme's `scripts/build.mjs`, which resolves `VERCEL_PROJECT_PRODUCTION_URL` / `VERCEL_URL` / `KEYSTACK_BASE_URL` automatically and runs Algolia sync only in production when credentials are set).
- **Netlify**: Configured via `netlify.toml` (`publish = "public"`).
- **GitHub Pages**: Configured via `.github/workflows/pages.yml` — enable **Settings → Pages → Source → GitHub Actions**.

## License

[MIT](LICENSE)
