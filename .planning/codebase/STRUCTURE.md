# Codebase Structure

**Analysis Date:** 2026-03-10

## Directory Layout

```
valeriosantinelli-hugo-ai/
├── .git/                     # Git repository
├── .gemini/                  # AI prompt templates and configurations
├── content/                  # Markdown content files
│   ├── about.md             # About page
│   ├── blog/                # Blog section
│   │   ├── _index.md        # Blog list page
│   │   └── [post]/          # Individual blog posts
│   ├── games/               # Games section
│   │   └── _index.md        # Games list page
│   ├── music/               # Music section
│   │   └── _index.md        # Music list page
│   ├── management/          # Management section
│   │   └── _index.md        # Management page
│   ├── writing/             # Writing section
│   │   └── _index.md        # Writing list page
│   └── home-page/           # Additional home page content
│       └── index.md
├── layouts/                  # HTML templates
│   ├── _default/            # Default template types
│   │   ├── baseof.html      # Base HTML structure
│   │   ├── list.html        # List page template
│   │   └── single.html      # Single page template
│   ├── index.html           # Home page template
│   └── partials/            # Reusable components
│       ├── header.html      # Navigation and header
│       └── footer.html      # Footer links and copyright
├── assets/                   # Source assets
│   └── css/                 # CSS source files
│       └── main.css         # Tailwind CSS configuration
├── public/                   # Generated static site (gitignored)
├── resources/                # Generated resources (gitignored)
├── node_modules/             # NPM dependencies (gitignored)
├── hugo.toml                 # Hugo configuration
├── postcss.config.js         # PostCSS configuration
├── package-lock.json         # NPM lockfile
├── .gitignore                # Git ignore rules
├── wp_export.xml             # WordPress export file (migration artifact)
├── wp-md-export/             # Migration directory (gitignored)
└── download_wp.py            # WordPress migration script
```

## Directory Purposes

**content/**
- Purpose: Stores all site content in Markdown format
- Contains: Page frontmatter, blog posts, section indexes
- Key files: `about.md`, `blog/_index.md`

**layouts/**
- Purpose: Contains HTML templates for rendering content
- Contains: Base templates, partials, list/single templates
- Key files: `baseof.html`, `index.html`, `partials/header.html`

**assets/**
- Purpose: Source files for asset pipeline
- Contains: CSS files processed by PostCSS/Tailwind
- Key files: `css/main.css`

**.gemini/**
- Purpose: AI assistant prompt templates (not part of site)
- Contains: Template files for codebase documentation

**Configuration Files:**
- Purpose: Project configuration
- Contains: Build settings, dependencies, ignore rules
- Key files: `hugo.toml`, `postcss.config.js`, `.gitignore`

## Key File Locations

**Entry Points:**
- `layouts/index.html`: Home page template (Hugo renders this for `/`)
- `layouts/_default/baseof.html`: Base HTML structure wrapping all pages
- `layouts/_default/list.html`: Template for content lists (blog, sections)
- `layouts/_default/single.html`: Template for individual pages

**Configuration:**
- `hugo.toml`: Hugo site configuration (baseURL, language, title)
- `postcss.config.js`: PostCSS configuration for Tailwind CSS

**Content:**
- `content/blog/_index.md`: Blog section definition and index
- `content/blog/[post].md`: Individual blog posts
- `content/about.md`: About page content

**Build Output:**
- `public/`: Generated static site (excluded from git)
- `resources/_gen/`: Hugo generated resources (excluded from git)

**Assets:**
- `assets/css/main.css`: Tailwind CSS configuration and imports

## Naming Conventions

**Files:**
- Content files: `[title].md` or `_index.md` for section indexes
- Templates: `list.html`, `single.html`, `baseof.html` for default types
- Partials: `header.html`, `footer.html` - lowercase, descriptive names

**Directories:**
- Content directories: lowercase, hyphenated or single words (blog, games, music)
- Section index: `_index.md` (indicates section listing page)

## Where to Add New Code

**New Feature:**
- Primary code: Add Markdown file to `content/[section]/[title].md`
- Add frontmatter with `title`, `date`, `draft` fields
- Content is rendered by `single.html` template by default

**New Page Type:**
- Create template in `layouts/[layout-type]/[template-name].html`
- Hugo auto-matches content files by section and type

**New Component:**
- Implementation: `layouts/partials/[name].html`
- Include with `{{ partial "[name].html" . }}`

**Styles:**
- Add Tailwind utility classes directly in templates
- Custom CSS: Add to `assets/css/main.css` with `@import "tailwindcss"` and `@plugin`

**Testing:**
- No automated test suite - manual verification via `hugo server`
- Build output verified by inspecting `public/` directory

## Special Directories

**content/**
- Purpose: Stores all Markdown content for the site
- Generated: No - manually maintained
- Committed: Yes

**layouts/**
- Purpose: HTML templates for rendering
- Generated: No - manually maintained
- Committed: Yes

**public/**
- Purpose: Generated static site files
- Generated: Yes - by `hugo` command
- Committed: No (in `.gitignore`)

**resources/**
- Purpose: Generated resources (images, processed assets)
- Generated: Yes - by Hugo
- Committed: No (in `.gitignore`)

**node_modules/**
- Purpose: NPM package dependencies
- Generated: Yes - by `npm install`
- Committed: No (in `.gitignore`)

---

*Structure analysis: 2026-03-10*