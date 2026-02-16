# skar0.github.io

Personal website built with Hugo and NightFolio.

## Local preview

```bash
hugo server -D
```

## Production build

```bash
hugo --gc --minify
```

Deployment is handled by `.github/workflows/hugo.yaml`.

## GitHub Pages Setup

The repository is configured for GitHub Actions deployment to Pages.

### 1) Push to `main`

Push your changes to the `main` branch. This triggers `.github/workflows/hugo.yaml`.

### 2) Enable Pages source in GitHub UI

In your repository:

1. Go to `Settings` -> `Pages`
2. Under `Build and deployment` -> `Source`, select `GitHub Actions`
3. Confirm

### 3) Verify Actions workflow

In `Actions`, check the latest run of `Deploy Hugo site to Pages`:

- `build` job succeeds
- `deploy` job succeeds
- `github-pages` environment shows deployed URL

### 4) (Optional) Configure custom domain

In `Settings` -> `Pages`:

1. Set `Custom domain` (e.g. `yourdomain.com`)
2. Enable `Enforce HTTPS` after DNS resolves
3. Verify your domain ownership in GitHub account settings for security

At DNS provider (e.g. GoDaddy), configure either:

- Apex domain (`yourdomain.com`):
  - `A` records to:
    - `185.199.108.153`
    - `185.199.109.153`
    - `185.199.110.153`
    - `185.199.111.153`
  - and optionally `AAAA` records
- `www` subdomain:
  - `CNAME` to `skar0.github.io`

Do not use wildcard DNS records (e.g. `*.yourdomain.com`).
