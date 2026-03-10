# Architecture

**Analysis Date:** 2026-03-10

## Pattern Overview

**Overall:** Hugo Static Site Generator with HTML template architecture

**Key Characteristics:**
- Server-side rendering using Go templates (Hugo templating)
- Single-page application structure with full page reloads
- CSS framework: Tailwind CSS v4 with PostCSS build pipeline
- Dark mode support via CSS classes and localStorage
- Bootstrap-style component composition with partials
- The site utilizes a custom theme deeply inspired by the premium TailwindUI "Spotlight" template.

## Layers

**Template Layer:**
- Purpose: Renders HTML pages using Hugo's Go templates
- Location: `layouts/`
- Contains: Base templates, partials, and content type templates
- Depends on: Hugo site data, content files in `content/`
- Used by: Hugo build process to generate static HTML

**Content Layer:**
- Purpose: Stores site content in Markdown format
- Location: `content/`
- Contains: Page frontmatter, blog posts, sections, and assets
- Depends on: None (source data)
- Used by: Template layer for rendering

**Asset Layer:**
- Purpose: Manages CSS styles
- Location: `assets/css/`
- Contains: Tailwind CSS imports and custom styles
- Depends on: Tailwind CSS v4, PostCSS plugins
- Used by: Base template via postCSS resource

**Build Layer:**
- Purpose: Compiles CSS and builds static site
- Location: Project root (Hugo CLI)
- Contains: Configuration files (`hugo.toml`, `postcss.config.js`)
- Depends on: Node.js packages, Hugo binary
- Used by: Development and production builds

**Partial Layer:**
- Purpose: Reusable UI components
- Location: `layouts/partials/`
- Contains: Header, footer, and other repeated elements
- Depends on: Template layer context
- Used by: Base templates

## Data Flow

**Page Rendering:**

1. Hugo reads `content/` directory structure
2. Content files (`.md`) with frontmatter are parsed
3. Hugo matches content files to templates in `layouts/`
4. Base template (`baseof.html`) wraps content with header/footer
5. PostCSS processes CSS from `assets/css/main.css`
6. Final HTML is written to `public/` directory

**Navigation Flow:**

1. Header partial renders navigation menu
2. Links point to site routes (/, /about, /blog, /games, /music, /writing)
3. Each route matches content file + template
4. List templates render collections (e.g., blog posts)
5. Single templates render individual pages

## Key Abstractions

**Base Layout:**
- Purpose: Common HTML structure and styling wrapper
- Examples: `layouts/_default/baseof.html`
- Pattern: Template inheritance with define blocks

**List Template:**
- Purpose: Render collections of content (blog posts, sections)
- Examples: `layouts/_default/list.html`
- Pattern: Range over `.Pages`, display title and summary

**Single Template:**
- Purpose: Render individual content pages
- Examples: `layouts/_default/single.html`
- Pattern: Display full content with title and date

**Partial:**
- Purpose: Reusable UI components
- Examples: `layouts/partials/header.html`, `layouts/partials/footer.html`
- Pattern: Pass context (.) to child templates

## Entry Points

**Main Entry Point:**
- Location: `layouts/index.html`
- Triggers: Home page route (/)
- Responsibilities: Render hero section, featured images, latest blog posts, skills section

**Template Entry Points:**
- `layouts/_default/baseof.html`: Base HTML structure, loads CSS
- `layouts/_default/list.html`: Content list rendering (blog, sections)
- `layouts/_default/single.html`: Individual page rendering

## Error Handling

**Strategy:** Hugo provides default error templates for 404 pages. Custom error handling is minimal - relies on Hugo's built-in error handling.

**Patterns:**
- Missing content returns 404
- Template errors halt build with error message
- Missing resources logged during build

## Cross-Cutting Concerns

**Logging:** Not applicable - static site generation

**Validation:** Frontmatter validation via Hugo schema.Draft status controlled by frontmatter `draft` field.

**Authentication:** Not applicable - public static site

---

*Architecture analysis: 2026-03-10*
