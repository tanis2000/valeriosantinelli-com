# Architecture Patterns for Personal Websites

**Domain:** Personal portfolio/blog website (Hugo-based)
**Researched:** 2026-03-10
**Confidence:** HIGH

## Executive Summary

Personal websites based on popular Hugo themes (hugo-PaperMod, hugo-theme-stack, hugo-coder) follow a consistent architecture pattern. This research documents the proven architecture for static personal websites using Hugo with Tailwind CSS.

**Recommendation:** Use Hugo's built-in features (content sections, templates, taxonomies) rather than custom solutions. Keep it simple - static sites don't need complex architectures.

## Recommended Architecture

```
project/
├── archetypes/          # Content templates
├── assets/              # Compiled CSS/JS (Tailwind, etc.)
├── bundles/             # Page bundles (optional)
├── content/             # Content source (Hugo's core)
│   ├── blog/           # Blog posts
│   ├── games/          # Games showcase
│   ├── music/          # Music portfolio
│   └── writing/        # Writing/Articles
├── data/               # YAML/JSON data files (optional)
├── layouts/            # Templates (Hugo's rendering engine)
│   ├── _default/       # Default templates
│   ├── partials/       # Reusable components
│   └── shortcodes/     # Custom shortcodes
├── static/             # Static assets (images, files)
├── themes/             # Hugo themes (if using external themes)
├── config.toml         # Main configuration
└── netlify.toml        # Deployment config (optional)
```

### Component Boundaries

| Component | Responsibility | Communicates With |
|-----------|---------------|-------------------|
| **Content sections** | Organize content by type | Templates via `.Site.Pages` |
| **Templates** | Render content to HTML | Taxonomies, partials, data files |
| **Partials** | Reusable UI components | Template files, passes context |
| **Shortcodes** | Custom markdown syntax | Page content, template context |
| **Taxonomies** | Categorize content (tags, categories) | Templates via `.Site.Taxonomies` |
| **Data files** | YAML/JSON configuration | Templates via `{{ index $.Site.Data }}` |

### Data Flow

1. **Content creation:** User writes markdown in `/content/` subdirectories
2. **Hugo processing:** Hugo reads markdown, applies frontmatter, organizes into sections
3. **Template rendering:** Templates pull content via `.Site.Pages`, format with partials
4. **CSS/JS processing:** Tailwind compiles CSS, Hugo includes in `layouts/partials/head.html`
5. **Static output:** Hugo generates static HTML files in `/public/`
6. **Deployment:** Netlify/GitHub Pages/FTP deploys static files

## Patterns to Follow

### Pattern 1: Content Sections

**What:** Organize content by type using Hugo content directories.

**When:** For personal websites with multiple content types (blog, games, music, writing).

**Example:**
```toml
# config.toml
[menu]
  [[menu.main]]
    name = "Blog"
    url = "/blog/"
    weight = 1
  [[menu.main]]
    name = "Games"
    url = "/games/"
    weight = 2
  [[menu.main]]
    name = "Music"
    url = "/music/"
    weight = 3
  [[menu.main]]
    name = "Writing"
    url = "/writing/"
    weight = 4
```

```markdown
# content/games/game1.md
---
title: "Game Name"
date: 2026-03-01
description: "Game description"
---

Game content here.
```

### Pattern 2: Partial Templates

**What:** Reusable UI components rendered across multiple pages.

**When:** Navigation, footer, meta tags - anything reused.

**Example:**
```html
<!-- layouts/partials/head/meta.html -->
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<meta name="description" content="{{ .Page.Summary }}" />
<title>{{ .Title }}</title>

<!-- layouts/partials/nav/main.html -->
<nav class="nav">
  {{ range .Site.Menus.main }}
    <a href="{{ .URL }}" {{ if .Identifier }}data-nav="{{ .Identifier }}"{{ end }}>
      {{ .Name }}
    </a>
  {{ end }}
</nav>
```

### Pattern 3: Dark Mode via CSS Classes

**What:** Toggle dark mode by adding/removing `dark-` class on HTML element.

**When:** Always - modern personal websites expect dark mode.

**Example:**
```html
<!-- layouts/partials/head/darkmode.html -->
<script>
  const darkModeQuery = '(prefers-color-scheme: dark)';
  const darkModeClass = 'dark';
  
  const setDarkMode = (isDark) => {
    document.documentElement.classList.toggle(darkModeClass, isDark);
    localStorage.setItem('theme', isDark ? 'dark' : 'light');
  };
  
  // Initialize
  const savedTheme = localStorage.getItem('theme');
  const prefersDark = window.matchMedia(darkModeQuery).matches;
  setDarkMode(savedTheme === 'dark' || (!savedTheme && prefersDark));
  
  // Toggle handler
  document.getElementById('theme-toggle').addEventListener('click', () => {
    const isDark = document.documentElement.classList.contains(darkModeClass);
    setDarkMode(!isDark);
  });
</script>
```

```css
/* assets/css/styles.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .text-primary { @apply text-gray-900 dark:text-gray-100; }
  .bg-primary { @apply bg-white dark:bg-gray-900; }
}
```

### Pattern 4: Taxonomy Integration

**What:** Use Hugo's built-in taxonomies for categories/tags.

**When:** Blog content, help users find related content.

**Example:**
```toml
# config.toml
[taxonomies]
  tag = "tags"
  category = "categories"
```

```html
<!-- layouts/_default/single.html -->
{{ $tags := .Params.tags }}
{{ if $tags }}
  <div class="tags">
    {{ range $tags }}
      <a href="{{ `tags/` | relURL }}{{ . | urlquery }}">{{ . }}</a>
    {{ end }}
  </div>
{{ end }}
```

## Anti-Patterns to Avoid

### Anti-Pattern 1: Content Management System (CMS)

**What:** Adding WordPress, Netlify CMS, or other CMS for static content.

**Why bad:** Over-engineering. Static sites work better without backend complexity. Adds maintenance burden, security risks, and performance overhead.

**Instead:** Use markdown files in git, edit with GitHub web interface.

### Anti-Pattern 2: Client-Side Rendering (SPA)

**What:** Building React/Vue single-page app for content delivery.

**Why bad:** SEO suffers, initial load slower, overkill for static content. Hugo generates static HTML that works immediately.

**Instead:** Use Hugo's SSR (server-side rendering) - generates static HTML files.

### Anti-Pattern 3: Complex Database Queries

**What:** Trying to use MongoDB/PostgreSQL for simple content storage.

**Why bad:** Static sites don't need databases. Adds latency, complexity, and cost.

**Instead:** Use markdown files, organized in Hugo content directories.

### Anti-Pattern 4: Inline Styles for Theme Switching

**What:** Using inline styles like `<div style="color: black">` for dark mode.

**Why bad:** Inline styles override CSS classes, making theme switching impossible.

**Instead:** Use CSS classes (`dark:` variants in Tailwind), toggle class on HTML element.

## Scalability Considerations

| Concern | At 100 users | At 10K users | At 1M users |
|---------|--------------|--------------|-------------|
| **Images** | Use WebP, compress | Add CDN (Cloudflare, Netlify) | Image optimization proxy |
| **Search** | Simple query param | Algolia (free tier) | Algolia enterprise |
| **Analytics** | Skip (anti-feature) | Privacy-first (Fathom, Plausible) | Custom analytics |
| **Comments** | Skip (anti-feature) | utteranc.es (GitHub-powered) | Custom comment system |
| **Newsletter** | Email link | Mailchimp API | Custom email system |
| **Deployment** | FTP/GitHub Pages | Netlify/Vercel | CDN + edge functions |

## Sources

- **Hugo-PaperMod (13.2k stars):** Dark mode, responsive, search, taxonomies
- **hugo-theme-stack (6.3k stars):** Card layout, mobile responsive, dark mode
- **hugo-coder (3k stars):** Minimalist, responsive, dark mode
- **HugoBlox Kit (9.9k stars):** Multiple content types, academic focus
- **Hugo documentation:** https://gohugo.io/documentation/
- **W3C accessibility guidelines:** WCAG 2.2 for color contrast, responsive design

## Implementation Recommendations for This Project

Based on the project's current state (Hugo + Tailwind + FTP deployment):

1. **Use Hugo's built-in sections** - Create `/content/games/`, `/content/music/`, `/content/writing/` alongside existing `/content/blog/`

2. **Dark mode via CSS classes** - Configure Tailwind's `darkMode` option, use `dark:` prefix for dark variants

3. **RSS feed** - Use Hugo's built-in RSS generation (`index.xml`), add RSS icon to footer

4. **Navigation menu** - Define main menu in `config.toml`, use partial template for rendering

5. **Mobile responsive** - Add viewport meta tag, use relative units (rem/em), test on mobile devices

---

*Architecture patterns for: Personal portfolio/blog website*
*Researched: 2026-03-10*
