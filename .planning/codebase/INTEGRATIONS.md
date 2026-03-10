# External Integrations

**Analysis Date:** 2026-03-10

## APIs & External Services

**No external APIs detected** - The site uses pure static content with no server-side API calls or external data fetching.

## Data Storage

**No external databases** - All content is stored as Markdown files in the repository.

**File Storage:**
- Local filesystem only (Hugo's static asset system)
- Images stored in `static/images/` directory
- No CDN or cloud storage integration detected

**Caching:**
- None configured - No cache headers or CDN integration

## Authentication & Identity

**No authentication system** - The site is publicly accessible without user authentication.

## Monitoring & Observability

**Error Tracking:**
- None configured

**Logs:**
- None configured - No analytics or logging integration detected

## CI/CD & Deployment

**Hosting:**
- Deployment target: OVH FTP server (via GitHub Actions)
- No detected hosting platform integration (Netlify, Vercel, etc.)
- Site is built and deployed via FTP sync

**CI Pipeline:**
- GitHub Actions (`.github/workflows/deploy.yml`)
- Build runner: Ubuntu latest
- Node.js version: 20
- Hugo version: latest (extended)
- Build command: `hugo --minify`

## Environment Configuration

**Required env vars:**
- `FTP_SERVER` - FTP host for deployment
- `FTP_USERNAME` - FTP authentication username
- `FTP_PASSWORD` - FTP authentication password

**Secrets location:**
- GitHub Secrets (repository-level secrets)
- Stored as `secrets` in workflow configuration

## Webhooks & Callbacks

**Incoming:**
- None configured

**Outgoing:**
- None configured

---

*Integration audit: 2026-03-10*