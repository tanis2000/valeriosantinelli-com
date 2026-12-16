# Valerio Santinelli - Personal Website

Personal portfolio/blog migrated from WordPress to Hugo. Visual design is inspired by the TailwindUI "Spotlight" template (custom-built, not the paid template).

## Tech Stack
* **Static site generator**: [Hugo](https://gohugo.io/) Extended, pinned to v0.172.3 in the CI workflow (update `hugo-version` in `deploy.yml` when upgrading locally)
* **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) + `@tailwindcss/typography`, processed by PostCSS (`@tailwindcss/postcss`)
* **Package manager**: pnpm (`pnpm-lock.yaml`).  CI uses pnpm too (`pnpm install --frozen-lockfile`).

## Commands
* `pnpm install`: install dependencies (required before Hugo can build the CSS).
* `hugo server`: local dev server with live reload.
* `hugo --minify`: production build into `public/` (what CI runs).
* There are no tests or linters. Verify changes by building and checking pages in the browser, in both light and dark mode.

## Project Structure
* `hugo.toml`: site config, main menu and homepage data (`params.companies`, `params.skills.*`). Also whitelists node permissions for tailwindcss/postcss under `[security.node]`; keep those when changing the CSS pipeline.
* `assets/css/main.css`: Tailwind v4 entry (`@import "tailwindcss"`, typography plugin, `@source` for `content/` and `layouts/`, custom `dark` variant).
* `content/`: Markdown content by section: `blog/`, `games/`, `music/`, `writing/`, plus `about.md`. Each game is a page bundle (`content/games/<slug>/`) with cover images in an `images/` subfolder, referenced by the `coverImage` frontmatter param.
* `layouts/`:
  * `_default/baseof.html`: base shell, dark-mode init script and the shared page container (width, padding and top spacing) around every page's `main` block. Templates must not add their own container wrappers.
  * `_default/list.html`, `_default/single.html`: generic section list and article templates.
  * `games/list.html`: games-specific two-column layout (content + sticky game list with covers).
  * `index.html`: homepage with bio, recent articles, skills, companies and latest games. Brand icons are inline SVGs in `partials/icons/` (no icon font or CDN).
  * `partials/header.html`, `footer.html`, `nav-items.html`: navigation. Links come from `[[menus.main]]` in `hugo.toml` (add a section there to show it in the header and footer); `nav-items.html` renders the header `<li>` items with the active state.
* `docs/`: original migration plan, walkthrough and `project-history.md` (decisions, backlog, known tech debt).
* `.github/workflows/deploy.yml`: build and FTP deploy to OVH on push to `main`.

## Conventions
* **Dark mode**: class-based. A script in `baseof.html` toggles the `dark` class on `<html>` from `localStorage.theme`, falling back to `prefers-color-scheme`. Use `dark:` variants, and keep text contrast at WCAG AA (4.5:1). `main.css` forces link colors in dark mode with `!important`.
* **Optional frontmatter** (`date`, `coverImage`, etc.) must be wrapped in `{{ if }}` so missing values leave no empty elements.
* **Markdown** allows raw HTML (`markup.goldmark.renderer.unsafe = true`). Long-form text uses the `prose` / `dark:prose-invert` classes.
* Templates use 4-space indentation. New content comes from `archetypes/default.md` (TOML frontmatter, `draft = true`).
* Files in `docs/` use kebab-case names (`my-document.md`).

## Git Workflow
* **Always commit each new complete unit of work** as soon as it is done and verified (e.g. one fix, one feature, one refactor, one docs update). Do not leave finished work uncommitted, and do not batch unrelated changes into one commit.
* Pushing is separate: only push when asked. Pushing to `main` triggers a production deploy.

## Deployment
Pushing to `main` triggers the GitHub Action, which builds with `hugo --minify` and uploads `public/` to the `/valeriosantinelli/` folder on OVH over FTP (`server-dir`). The sync only deletes files it previously uploaded, so other server folders such as `misc/` are preserved; never enable `dangerous-clean-slate`. Required repository secrets: `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`. Keep this pipeline unchanged unless asked.

## Git-ignored / leftover files
`public/`, `resources/_gen/`, `.hugo_build.lock`, and the WordPress migration leftovers (`wp_export.xml`, `wp-md-export/`, `download_wp.py`) are ignored. Do not read or edit the migration files unless asked. If a build fails after an interruption, delete `.hugo_build.lock`.
