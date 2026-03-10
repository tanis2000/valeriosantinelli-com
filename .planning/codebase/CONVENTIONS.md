# Coding Conventions

**Analysis Date:** 2026-03-10

## Naming Patterns

**Files:**
- HTML templates use kebab-case: `list.html`, `single.html`, `baseof.html`, `header.html`, `footer.html`
- CSS files use lowercase with underscore separator: `main.css`
- Configuration files use camelCase: `postcss.config.js`
- GSD hook scripts use camelCase: `gsd-context-monitor.js`, `gsd-statusline.js`, `gsd-check-update.js`

**Functions:**
- No standalone functions in the project (Hugo templates use built-in functions)
- Template functions follow Hugo convention: `{{ .Title }}`, `{{ .Date.Format }}`

**Variables:**
- Not applicable - this is a static site using Hugo templating
- Template variables use dot notation: `.Site.Title`, `.RelPermalink`

**Types:**
- Not applicable - this is a static site using HTML/CSS/Templating

## Code Style

**Formatting:**
- No linting or formatting tools configured
- HTML templates use 4-space indentation
- CSS uses standard syntax with Tailwind directives

**Linting:**
- No linter configured

## Import Organization

**Order:**
- Tailwind CSS imports: `@import "tailwindcss"`
- Tailwind plugins: `@plugin "@tailwindcss/typography"`
- Source declarations: `@source "../../content"` and `@source "../../layouts"`
- Custom variants: `@custom-variant dark (&:where(.dark, .dark *))`

**Path Aliases:**
- None configured

## Error Handling

**Patterns:**
- Template errors in Hugo typically fail silently or show in build output
- No explicit error handling in templates
- Missing partials or variables may cause page render failures

## Logging

**Framework:** None

**Patterns:**
- No logging mechanism
- Errors are visible in `hugo` build output

## Comments

**When to Comment:**
- Minimal comments in templates
- GSD hook scripts include documentation headers explaining purpose

**JSDoc/TSDoc:**
- Not used (no TypeScript/JavaScript source code in project)

## Function Design

**Size:**
- Template partials are small and focused
- Main templates range from 28-126 lines

**Parameters:**
- Template parameters passed via context (dot notation)
- Partial calls: `{{ partial "header.html" . }}`

**Return Values:**
- Templates return HTML content via `{{ define "main" }}` blocks
- No explicit return statements

## Module Design

**Exports:**
- Templates use Hugo's partial system: `{{ partial "header.html" . }}`
- No explicit module exports

**Barrel Files:**
- Not used - templates include partials directly by name

---

*Convention analysis: 2026-03-10*