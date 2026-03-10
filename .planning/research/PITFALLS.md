# Domain Pitfalls

**Domain:** Personal portfolio/blog website with Hugo
**Researched:** 2026-03-10
**Project:** Hugo AI personal website (current state: Hugo + Tailwind CSS + FTP deployment)

## Critical Pitfalls

Mistakes that cause rewrites or major issues.

### Pitfall 1: Over-Engineering the Tech Stack

**What goes wrong:** Adding complexity before validating value - new frameworks, custom deployment pipelines, complex CMS integrations when simpler solutions exist.

**Why it happens:** Developers want to use "cool" new tools rather than focusing on content delivery. Personal websites should be about content, not infrastructure.

**Consequences:** 
- Development time diverted from content creation
- Increased maintenance burden
- Fragile deployments that break when dependencies update
- Unnecessary learning curve

**Prevention:**
- Start with the simplest possible stack (Hugo + static hosting)
- Only add complexity when there's clear user-facing value
- Ask: "Does this help me publish content faster or improve reader experience?"
- If you're spending more time configuring tools than writing content, you've over-engineered

**Warning signs (Early detection):**
- Custom build scripts longer than 50 lines
- CI/CD pipeline with more than 3 stages
- Multiple abstraction layers between content and HTML
- "I need to learn [new framework] first"

**Phase to address:** Phase 1 (Initial setup) - establish tech stack constraints early

---

### Pitfall 2: Content Organization by Template Instead of Purpose

**What goes wrong:** Organizing content folders by how they're rendered (e.g., `blog/`, `posts/`) rather than by purpose (e.g., `articles/`, `games/`, `music/`). This leads to arbitrary file placement that becomes confusing.

**Why it happens:** Template structure drives content structure rather than content purpose driving both. Hardcoded paths in templates create hidden dependencies.

**Consequences:**
- Unclear where new content should go
- Breaking changes when layout is refactored
- Inconsistent content relationships
- Difficulty scaling to new content types

**Prevention:**
- Define content purposes first: "I want to showcase games, write articles, share music"
- Create sections that match these purposes: `games/`, `articles/`, `music/`
- Configure layouts per section, not per file path
- Use `.Page.Kind` checks rather than hardcoding paths

**Warning signs (Early detection):**
- Content files in directories that don't match their purpose
- Sections created only to support specific template files
- "I put it in `blog/games/` because I had to put it somewhere"
- Hardcoded paths like `where $path == "blog"` throughout templates

**Phase to address:** Phase 1 (Initial setup) - establish content architecture before migration

---

### Pitfall 3: Ignoring Hugo's Page Tree Behavior

**What goes wrong:** Not understanding Hugo's page tree, how `_index.md` files work, and what gets rendered vs. what doesn't.

**Why it happens:** Hugo's implicit file-to-page mapping seems magical until something breaks. Common misunderstandings:
- Pages without `_index.md` don't get list pages
- Files without front matter aren't treated as pages
- Draft pages only render with `--buildDrafts`
- Pages with `draft: true` in front matter skip normal rendering

**Consequences:**
- Pages not appearing where expected
- 404 errors on pages that should exist
- "Pages work locally but not in production" due to different build flags
- Lost content that was accidentally marked as draft

**Prevention:**
- Understand `hugo list all` and `hugo server --buildDrafts` commands
- Always include front matter (even if empty `---`) in Markdown files intended as pages
- Use `kind: "home"`, `kind: "section"`, `kind: "page"` in templates to check page type
- Test with `hugo --buildDrafts --buildExpired --buildFuture` to match production flags

**Warning signs (Early detection):**
- Pages working in `hugo server` but returning 404 after `hugo` build
- Using `--buildDrafts` locally but production doesn't include them
- Files in `content/` that aren't being rendered
- "Why isn't this showing up?" with no clear pattern

**Phase to address:** Phase 1 (Initial setup) - before content migration begins

---

### Pitfall 4: Hardcoded Absolute URLs Instead of Relative URLs

**What goes wrong:** Using `https://example.com/` instead of Hugo's URL helpers like `{{ relref . "/about" }}` or `{{ relURL "/css/style.css" }}`.

**Why it happens:** Easier to type absolute URLs during development. Not thinking about localhost vs. production vs. different domains.

**Consequences:**
- Broken links when moving from localhost to production
- Missing `baseURL` configuration causing all URLs to be malformed
- Difficulty supporting multiple environments (dev/staging/prod)
- Broken redirects when domain changes

**Prevention:**
- Use Hugo's URL helpers consistently:
  - `{{ relref . "/about" }}` for page links
  - `{{ relURL "/css/style.css" }}` for static assets
  - `{{ $page.RelPermalink }}` for permalinks
- Configure `baseURL` in `config.toml` or via `HUGO_BASEURL` env var
- Use `relativeURLs: true` in config for relative URLs throughout

**Warning signs (Early detection):**
- Site works locally but links are broken in production
- All external links working but internal links broken
- URLs contain `localhost:1313` in deployed site
- Manual URL editing in `_output/` to fix broken links

**Phase to address:** Phase 1 (Initial setup) - configure URL helpers before template work

---

### Pitfall 5: Missing or Incomplete Front Matter

**What goes wrong:** Pages without front matter or incomplete front matter causes Hugo to skip them entirely or render them incorrectly.

**Why it happens:** Assuming all Markdown files become pages. Not understanding front matter is required for Hugo to recognize pages.

**Consequences:**
- Pages not appearing in navigation or lists
- Missing page context in templates
- Taxonomies not working
- Pagination breaking

**Prevention:**
- Always include front matter (even if empty `---`) in content files
- Define minimum required front matter per section type
- Use `hugo new` command to create properly structured files
- Add linter rules (see Pitfall 11 about linters)

**Warning signs (Early detection):**
- Some content files appear in public/ but not others
- "Page not found" errors for files that clearly exist
- Taxonomy pages showing no content
- Site maps missing entries

**Phase to address:** Phase 1 (Initial setup) - validate migrated content before use

---

### Pitfall 6: Not Understanding Hugo's Asset Pipeline (Pipes)

**What goes wrong:** Trying to use Hugo Pipes for CSS/JS when the site isn't using the asset pipeline, or misunderstanding how `hugo.Process()` works.

**Why it happens:** Seeing examples online using `resources.ToCSS()` but not understanding when it's needed vs. when plain CSS in `static/` works.

**Consequences:**
- CSS/JS not being processed when expected
- Double-processing leading to broken styles
- Unnecessary build dependencies
- Confusion about where files should live

**Prevention:**
- Understand the two approaches:
  - **Static:** Put CSS/JS in `static/` — copied as-is, no processing
  - **Pipes:** Put in `assets/`, process with `resources.ToCSS()` — requires Hugo Extended
- Choose one approach and stick with it
- Don't mix both approaches for the same file

**Warning signs (Early detection):**
- CSS changes not appearing after rebuild
- "Failed to get buffer" or "invalid char" errors during build
- Using Hugo Pipes but no `resources.ToCSS()` calls
- CSS files in `static/` being processed by Hugo

**Phase to address:** Phase 2 (Dark mode fix) - establish asset handling before CSS changes

---

### Pitfall 7: Theme Dependencies Breaking Without Warning

**What goes wrong:** Using a Hugo theme that has its own dependencies (Hugo modules, npm packages) that break when updated.

**Why it happens:** Themes often have implicit dependencies that aren't documented. When themes update, breaking changes affect your site.

**Consequences:**
- Site stops building after theme updates
- Critical bugs in production
- Time lost debugging theme internals
- Locked to outdated theme versions

**Prevention:**
- Pin theme versions (git commits, not tags which move)
- Use Hugo modules: `go mod init` and `require` specific theme commits
- Consider "fork and fix" for themes you depend on
- Test theme updates in staging before production

**Warning signs (Early detection):**
- Theme update → site broken
- Working in `hugo server` but not `hugo` (theme uses Pipes vs not)
- Theme README says "requires Hugo 0.XX" but build works on different version
- Theme files you don't recognize in your project

**Phase to address:** Phase 0 (if using theme) or Phase 1 (setup) - establish theme versioning

---

### Pitfall 8: Over-Reliance on JavaScript for Core Functionality

**What goes wrong:** Making navigation, dark mode, or content display dependent on JavaScript execution.

**Why it happens:** Copy-pasting JavaScript from CodePen/StackOverflow without understanding the implications.

**Consequences:**
- Content not accessible without JS (SEO, slow connections, accessibility)
- Flash of unstyled content (FOUC)
- Broken when JS fails (ads, trackers, slow networks)
- SEO problems (content not indexed)

**Prevention:**
- Core content must be HTML-first
- JavaScript adds enhancement, not functionality
- Dark mode: use CSS classes with `prefers-color-scheme` instead of JS toggles
- Lazy loading: use native `loading="lazy"` attribute

**Warning signs (Early detection):**
- Navigation menu doesn't open without JS
- Content hidden until JS loads
- Dark mode implemented with `document.body.classList.toggle()` in JS
- Site works on localhost but broken in production due to CSP

**Phase to address:** Phase 2 (Dark mode fix) - avoid JS-based dark mode solutions

---

### Pitfall 9: Not Testing the Full Build Pipeline

**What goes wrong:** Only testing with `hugo server` (which has different defaults) and never running the actual production build command (`hugo`).

**Why it happens:** `hugo server` is faster for development. Assuming they produce identical output.

**Consequences:**
- Production site missing content or broken
- Draft pages showing in production
- Expired content appearing
- Missing minification or processing steps

**Prevention:**
- Always test with `hugo --buildDrafts --buildExpired --buildFuture` to match production
- Automate testing of full build in CI
- Deploy to staging environment that mirrors production exactly

**Warning signs (Early detection):**
- "Works on my machine" but broken after deploy
- Draft pages appearing in production
- Different content in `public/` vs local preview
- Build warnings in server that don't appear in production build

**Phase to address:** Phase 3 (Content migration) - validate migration before deploy

---

### Pitfall 10: Misunderstanding Hugo's Template Lookup Order

**What goes wrong:** Templates not rendering because Hugo can't find the right template file due to lookup order confusion.

**Why it happens:** Hugo has a complex template lookup algorithm that isn't intuitive. Common mistakes:
- Template file not named correctly for section
- Template in wrong location (project `layouts/` vs theme `layouts/`)
- Section templates not matching content structure

**Consequences:**
- Templates silently ignored
- Default templates used instead of custom ones
- "My template isn't being used" without error messages

**Prevention:**
- Understand Hugo's template lookup:
  - `layouts/<section>/single.html` → single pages in section
  - `layouts/<section>/list.html` → list pages for section
  - `layouts/_default/` → fallback for above
  - `layouts/partials/` → included templates
- Use `hugo template <file>` to see which template would render
- Check ` hugo gen print <file>` for exact template resolution

**Warning signs (Early detection):**
- Custom template not being used
- Section using `_default/` templates instead of section-specific ones
- "Template not found" errors in build output
- Templates in wrong location (theme vs project)

**Phase to address:** Phase 2 (Layout fixes) - before custom template work

---

### Pitfall 11: Not Using Linters and Validation Tools

**What goes wrong:** No validation of Hugo configuration, front matter, or template syntax.

**Why it happens:** Assuming Hugo will catch errors or not knowing validation tools exist.

**Consequences:**
- Silent failures where pages don't render
- Configuration changes without feedback
- Front matter typos that break functionality

**Prevention:**
- Use `hugo mod init` and `hugo mod verify` for module dependencies
- Lint YAML/JSON front matter with `yamllint` or `jsonlint`
- Use `hugo build` instead of `hugo server` in CI
- Enable `--debug` flag during development for verbose output

**Warning signs (Early detection):**
- No automated build validation
- Manual testing required after every change
- Changes deployed without pre-flight checks
- "Why did this break?" with no error messages

**Phase to address:** Phase 1 (Initial setup) - establish validation before content work

---

## Moderate Pitfalls

### Pitfall 1: CSS Framework Conflicts

**What goes wrong:** Mixing CSS frameworks or version mismatches (e.g., Tailwind CSS v4 vs v3 with legacy classes).

**Prevention:** Pin CSS framework versions in `package.json`, document version in project README, test style changes in isolated environments.

**Warning signs:** Styles appearing inconsistently, CSS classes not matching expected output.

**Phase to address:** Phase 2 (Layout fixes) - validate CSS changes before deployment.

---

### Pitfall 2: Missing Security Headers

**What goes wrong:** No `Cache-Control`, `X-Content-Type-Options`, or other security headers on deployed site.

**Prevention:** Configure headers in deployment (Netlify, Vercel, nginx) or generate `headers` file in `static/`.

**Warning signs:** No security headers in HTTP response, Lighthouse security score below 90.

**Phase to address:** Phase 3 (Deployment) - add after basic functionality works.

---

### Pitfall 3: Large Unoptimized Images

**What goes wrong:** Original high-resolution images served without compression or responsive sizing.

**Prevention:** Use Hugo's image processing (`resources.Resize`, `resources.Filter`) or pre-process images during CI.

**Warning signs:** Page load times above 3 seconds, Lighthouse performance below 80.

**Phase to address:** Phase 3 (Deployment) - optimize after content migration.

---

## Minor Pitfalls

### Pitfall 1: Not version-controlling `hugo_modules/`

**What goes wrong:** Using Hugo Modules but not committing module cache to git.

**Prevention:** Add `hugo_modules/` to `.gitignore` with `hugo mod mod -t` in CI.

**Phase to address:** Phase 1 (Initial setup) - establish versioning strategy.

---

### Pitfall 2: Overly Complex Taxonomy Hierarchies

**What goes wrong:** Nested taxonomies that work locally but fail in production due to template complexity.

**Prevention:** Start simple (single-level taxonomies), add complexity only when needed.

**Phase to address:** Phase 2 (Content structure) - add taxonomies after content organization is stable.

---

## Phase-Specific Warnings

| Phase Topic | Likely Pitfall | Mitigation |
|-------------|---------------|------------|
| Initial setup | Over-engineering stack | Start with minimal config, add complexity only when validated |
| Content migration | Missing front matter | Validate migrated content, use `hugo new` templates |
| Dark mode | JS-based dark mode | Use CSS `prefers-color-scheme` with class overrides |
| Deployment | Different build flags | Test with `hugo --buildDrafts --buildExpired --buildFuture` |
| Custom templates | Template lookup confusion | Use `hugo gen print` to verify template resolution |
| Theme usage | Theme dependency breakage | Pin theme to specific commit, test updates in staging |
| SEO | Missing canonical URLs | Add `rel="canonical"` via partial, test with `hugo gen` |
| Performance | Unoptimized images | Use Hugo's `resources.Resize`, pre-process in CI |
| Accessibility | Missing alt text | Add linting rule for `img` elements, run `pa11y` in CI |
| Localization | Missing language configuration | Define `languages` in config, test `hugo --buildLanguages` |

## Sources

- Hugo documentation: https://gohugo.io/documentation/
- Hugo forums troubleshooting: https://discourse.gohugo.io/t/requesting-help/9132
- Common Hugo pitfalls (community wisdom from multiple forum discussions)
- Personal experience with Hugo migrations from WordPress

**Confidence levels:**
- Pitfall 1-3 (Hugo core): HIGH — documented in official docs and forum
- Pitfall 4-6 (URLs, assets, front matter): HIGH — common sources of 404 errors
- Pitfall 7-9 (deployment, templates, JS): MEDIUM — based on forum patterns
- Pitfall 10-11 (validation): MEDIUM — best practices from community
- Moderate/minor: LOW — based on observed patterns in Hugo projects

**Last updated:** 2026-03-10
