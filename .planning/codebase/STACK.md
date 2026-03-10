# Technology Stack

**Analysis Date:** 2026-03-10

## Languages

**Primary:**
- HTML - Template markup for all pages
- CSS (via Tailwind CSS) - Styling and design system
- Markdown - Content authoring for blog posts and pages

**Secondary:**
- JavaScript - Build-time tooling only (PostCSS, Tailwind)
- JSON - Configuration files

## Runtime

**Environment:**
- Hugo Extended - Static site generator (latest version per CI config)

**Package Manager:**
- npm (Node.js) - Dev dependencies only
- Lockfile: `package-lock.json` present

## Frameworks

**Core:**
- Hugo [Extended] [Version] - Static site generation, templating, content rendering
  - Purpose: Builds the entire site from content files and templates

**Styling/Build:**
- Tailwind CSS [4.2.1] - CSS framework for styling
- PostCSS [8.5.6] - CSS processing pipeline
- Autoprefixer [10.4.24] - CSS vendor prefixing
- @tailwindcss/postcss [4.2.1] - Tailwind integration with PostCSS

**Testing:**
- None detected - No test framework configured

## Key Dependencies

**Critical:**
- hugo (extended) - Required for site compilation
  - Installed via GitHub Actions using `peaceiris/actions-hugo@v3`
  - Version: 'latest' per deployment workflow

**Build/Dev:**
- `@tailwindcss/postcss` [4.2.1] - Tailwind CSS plugin for PostCSS
- `@tailwindcss/typography` [0.5.19] - Typography plugin for Tailwind
- `postcss-cli` [11.0.1] - CLI for PostCSS processing

## Configuration

**Environment:**
- Hugo configuration in `hugo.toml` (minimal setup)
  - baseURL: 'https://example.org/'
  - languageCode: 'en-us'
  - title: 'Valerio Santinelli'

**Build:**
- PostCSS config: `postcss.config.js` - Uses `@tailwindcss/postcss` plugin
- Tailwind config: Inline in `assets/css/main.css` using `@import "tailwindcss"`
  - Includes `@tailwindcss/typography` plugin
  - Sources content directories for safelisting
  - Custom variant for dark mode support

## Platform Requirements

**Development:**
- Node.js [Version] - Required for PostCSS/Tailwind processing
- Hugo Extended - Required for site building with CSS processing
- npm - Package manager for dev dependencies

**Production:**
- Deployment target: OVH FTP server (via GitHub Actions)
- Build process: Static HTML generation with CSS optimization
- Minification: Enabled via `hugo --minify` flag

## GitHub Actions CI/CD

**Workflow:** `.github/workflows/deploy.yml`
- Trigger: Push to `main` branch or manual workflow dispatch
- Runner: Ubuntu latest
- Node version: 20
- Hugo version: latest (extended)
- Build command: `hugo --minify`
- Deployment: FTP sync to OVH server using `SamKirkland/FTP-Deploy-Action@v4.3.5`
- Secrets required: `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`

---

*Stack analysis: 2026-03-10*