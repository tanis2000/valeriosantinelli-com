# Stack Research: Personal Websites 2025

**Domain:** Personal portfolio/blog websites  
**Researched:** 2026-03-10  
**Confidence:** HIGH

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| **Hugo Extended** | v0.157.0 | Static site generator | Fast builds (seconds for large sites), Go-based performance, extensive module ecosystem (HugoMods, HB Framework), strong community (87k stars), actively maintained with regular releases |
| **Tailwind CSS** | v4.2.1 | CSS framework | Reimagined v4 with 100x+ faster incremental builds, CSS-first configuration, native CSS cascade layers, `@import "tailwindcss"` (zero config), modern color palette (OKLCH), container queries built-in |
| **PostCSS** | v8.5.6 | CSS transformation | Required for Tailwind CSS v4 (plugin), industry standard for CSS processing, lightweight |
| **autoprefixer** | v10.4.24 | Vendor prefixing | Automatically adds vendor prefixes using Can I Use data, minimal config, widely adopted |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `@tailwindcss/typography` | v0.5.19 | Blog post typography | Always for personal blogs — provides beautiful default styles for markdown content |
| `@tailwindcss/container-queries` | Latest | Container query utilities | Built into v4, only needed if using v3 |
| `hugo-remark` / `goldmark` | Built-in | Markdown processing | Hugo Extended includes goldmark by default; use for advanced markdown features |
| `hugo-modules` | Native | Dependency management | Use Hugo modules (v0.40+) for themes and shared partials |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| `hugo server --buildDrafts --watch` | Local development | Built-in dev server with fast refresh |
| `npm run dev` (npm/pnpm/yarn) | Script orchestration | Use package.json scripts for common commands |
| `github-actions` | CI/CD | GitHub's native CI for automated builds and deployments |
| `OVH FTP upload` | Deployment | Target deployment method for this project |

## Installation

```bash
# Install Hugo Extended (required for resource pipeline)
# macOS (Homebrew)
brew install hugo-extended

# Or download from https://github.com/gohugoio/hugo/releases/tag/v0.157.0

# Create new project
hugo new site personal-site
cd personal-site

# Install Tailwind CSS v4 (current project)
npm install tailwindcss @tailwindcss/postcss autoprefixer postcss postcss-cli

# Dev dependencies
npm install -D @tailwindcss/typography

# Initialize Tailwind config (PostCSS plugin)
# Create postcss.config.js
echo 'export default { plugins: ["@tailwindcss/postcss"] };' > postcss.config.js

# Import Tailwind in CSS
echo '@import "tailwindcss";' > assets/css/tailwind.css

# Add Tailwind classes to base template
# In layouts/_default/baseof.html:
# <link href="{{ "css/tailwind.css" | relativeURL }}" rel="stylesheet">
```

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| **Hugo** | **Eleventy** | Eleventy is excellent (19k stars, 16M+ downloads) with great performance, but requires JavaScript for build pipeline; Hugo is better for content-heavy sites with complex taxonomies |
| **Hugo** | **Jekyll** | Jekyll is mature but slower; Hugo is 10-100x faster for large sites |
| **Tailwind CSS v4** | **Tailwind CSS v3** | v4 has 100x+ faster incremental builds and CSS-first config; v3 only if you need v3-specific features not yet in v4 |
| **Tailwind CSS** | **Bootstrap** | Bootstrap is better for rapid prototyping with consistent UI; Tailwind gives more design flexibility for personal sites |
| **GitHub Pages** | **OVH FTP** | GH Pages is easier for GitHub users; OVH is required by this project's constraints |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| **Hugo v0.120 or earlier** | Missing Hugo Modules support, older asset pipeline | Use **v0.157.0** with full module ecosystem |
| **Tailwind CSS v3 with config file** | v4 eliminates need for JavaScript config | Use **v4.2.1** with CSS-first `@theme {}` |
| **Classic Tailwind JIT mode** | v4's incremental builds are 100x+ faster | Use **v4.2.1** native approach |
| **Client-side framework (React/Vue)** | Overkill for personal blog/portfolio; adds bundle size | Use **Hugo** static generation |
| **WordPress** | Database required, security concerns, slower | Use **Hugo** static site generator |
| **Inline styles or manual CSS** | No utility system, harder to maintain | Use **Tailwind CSS** utilities |

## Stack Patterns by Variant

**If prioritizing blazing-fast builds:**
- Use **Hugo Extended** 
- Because it's written in Go and designed for speed; builds large sites in seconds

**If content is primarily markdown (blog, docs):**
- Use **Hugo** with **goldmark** (built-in)
- Because it excels at markdown processing and has no runtime JavaScript dependency

**If design flexibility matters most:**
- Use **Tailwind CSS v4.2.1**
- Because v4 gives full control via CSS variables, no pre-built components lock you in

**If deployment is FTP-only (like OVH):**
- Use **Hugo** static output + CI/CD FTP script
- Because Hugo produces pure HTML/CSS/JS—no server-side processing needed

**If modern CSS features matter:**
- Use **Tailwind CSS v4.2.1** over v3
- Because v4 uses native CSS cascade layers, registered custom properties, `@property`, and `color-mix()`

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| Hugo v0.157.0 | Tailwind CSS v4.2.1 | No conflicts; Hugo handles static asset processing |
| Tailwind CSS v4.2.1 | PostCSS v8.5.6 | Required dependency, no version conflicts |
| Tailwind CSS v4.2.1 | @tailwindcss/postcss v4.2.1 | Must match versions |
| Hugo Extended | libSass | Required for Hugo Pipes Sass processing |

## Sources

- **Hugo v0.157.0** (2026-02-25) — [GitHub Releases](https://github.com/gohugoio/hugo/releases/tag/v0.157.0) — GitInfo support, AVIF/HEIF metadata, WebP defaults update
- **Tailwind CSS v4.2.1** (2026-02-23) — [GitHub Releases](https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.1) — Backwards compatibility fixes, MDX detection
- **Tailwind CSS v4.0** (2025-01-22) — [Blog Post](https://tailwindcss.com/blog/tailwindcss-v4) — Reimagined framework with 5x faster builds, CSS-first config, native CSS features
- **Hugo v0.157.0 changelog** — [GitHub Commit](https://github.com/gohugoio/hugo/commit/7747abb) — Module content support, menu resolution fixes
- **HB Framework** (Hugo Bootstrap) — [hbstack.dev](https://hbstack.dev/) — Modular theme framework, v0.42.2 (2026-01-07)
- **HugoMods ecosystem** — [hugomods.com](https://hugomods.com/) — 100+ Hugo modules for search, SEO, PWA, icons, analytics

---

*Stack research for: Personal portfolio/blog websites*
*Researched: 2026-03-10*
*Confidence: HIGH*
