# Project History & Decisions

Distilled from the former `.planning/` folder (March 2026) before it was removed.

## Original Scope

A bug-fix-only pass over the Hugo site. No new features, no visual redesign, no new content.
Constraints that still apply:

* Keep Hugo + Tailwind CSS v4 and the GitHub Actions -> OVH FTP deployment unchanged.
* Preserve existing content structure (blog, games, music, writing).
* Dark mode must keep working everywhere.

## What Was Done

| Area | Outcome |
|------|---------|
| Navigation | Desktop and mobile menu to all sections; logo links home; recursive menu partial with active highlighting for games -> game pages. |
| Homepage | Skills/companies box fixed, with a fallback when data is missing. |
| Games | Moved out of `blog/` into a dedicated `content/games/` section. `layouts/games/list.html` is a two-column layout (2/3 content, 1/3 sticky game list, `lg:` breakpoint), with `coverImage` shown in the sidebar. |
| Dark mode | Class-based (`@custom-variant dark (&:where(.dark, .dark *))`), toggled via `localStorage`. Article previews and game detail text fixed for contrast (WCAG AA); `prose-invert` used for typography in dark mode. |
| Dates | `single.html` and `list.html` wrap dates in `{{ if .Date }}` so undated pages leave no empty line. |

## Decisions Worth Remembering

* Games get their own content section rather than living under `blog/`.
* Dark mode uses a `dark` class on `<html>`, not `prefers-color-scheme` alone.
* Conditional rendering for optional frontmatter (dates, cover images) is the pattern to follow in templates.

## Open / Never Started (former "v2" backlog)

* **Accessibility:** keyboard navigation, screen-reader navigation, visible focus indicators.
* **Performance:** page load on slow connections, image dimensions to prevent layout shift, Hugo image processing (WebP, lazy loading).
* **SEO:** title/meta description per page, `/sitemap.xml`, canonical URLs.

## Known Technical Debt

* No automated tests or build verification step in CI (the deploy workflow only builds and uploads).
* No security headers configured (CSP, X-Frame-Options, etc.); depends on what OVH allows.
* Hugo is pinned to v0.172.3 in `deploy.yml`; keep it in step with the local version when upgrading.
* Dependencies should be audited and updated periodically.
* WordPress migration leftovers (`wp_export.xml`, `wp-md-export/`, `download_wp.py`) are git-ignored but still on disk; `download_wp.py` has had no security review. Delete them once the migration is confirmed complete.
* `.hugo_build.lock` is git-ignored; delete it manually if a build hangs after being interrupted.
* `i18n/` exists but its scope is unclear; verify fallbacks before adding languages.
