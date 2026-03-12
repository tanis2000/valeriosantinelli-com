---
phase: quick-003
plan: 3
type: execute
wave: 1
depends_on: []
files_modified:
  - layouts/games/list.html
autonomous: true
requirements: []

must_haves:
  truths:
    - "On desktop (lg+), the game list appears in a right-side column alongside the main content"
    - "On mobile, the game list appears below the main content (stacked layout)"
    - "The layout matches the site's existing visual style (zinc palette, dark mode)"
  artifacts:
    - path: "layouts/games/list.html"
      provides: "Games section list template with two-column desktop layout"
  key_links:
    - from: "layouts/games/list.html"
      to: "content/games/_index.md"
      via: "Hugo section list template lookup"
      pattern: "range .Pages"
---

<objective>
Create a dedicated Games section list layout that places the game list in a right-side column on desktop, while keeping the main narrative content (the long history text) in a left column. On mobile, content stacks vertically (main content above, game list below) — matching the current behavior.

Purpose: Make the Games page more useful on desktop by showing the list of individual game pages as a sidebar, so visitors can navigate to specific games without scrolling past the long intro text.
Output: `layouts/games/list.html` — a games-specific list template that overrides the default `_default/list.html` for the games section.
</objective>

<execution_context>
@./.Claude/get-shit-done/workflows/execute-plan.md
@./.Claude/get-shit-done/templates/summary.md
</execution_context>

<context>
@.planning/STATE.md
@layouts/_default/list.html
@layouts/_default/baseof.html
</context>

<tasks>

<task type="auto">
  <name>Task 1: Create games-specific list layout with two-column desktop layout</name>
  <files>layouts/games/list.html</files>
  <action>
Create `layouts/games/list.html`. Hugo's template lookup will use this file automatically for the `/games/` section list page, overriding `_default/list.html`.

The layout should:

1. **Mobile (default, stacked):** Main content (`.Content`) above, game list below — same as current default behavior.
2. **Desktop (`lg:` breakpoint):** Two-column grid side-by-side:
   - Left column: page header (title) + main content (`.Content`) — takes ~2/3 width (`lg:col-span-2`)
   - Right column: game list sidebar — takes ~1/3 width (`lg:col-span-1`)

Use `lg:grid lg:grid-cols-3 lg:gap-8` on a wrapper div to achieve this.

Structure the template as follows:

```html
{{ define "main" }}
<div class="sm:px-8 mt-16 sm:mt-32">
    <div class="mx-auto w-full max-w-7xl lg:px-8">
        <div class="relative px-4 sm:px-8 lg:px-12">
            <div class="mx-auto max-w-2xl lg:max-w-5xl">
                <div class="lg:grid lg:grid-cols-3 lg:gap-12">

                    <!-- Left column: header + main content -->
                    <div class="lg:col-span-2">
                        <header class="max-w-2xl">
                            <h1 class="text-4xl font-bold tracking-tight text-zinc-900 dark:text-zinc-50 sm:text-5xl capitalize">
                                {{ .Title }}
                            </h1>
                        </header>
                        {{ if .Content }}
                        <div class="mt-6 text-base text-zinc-800 dark:text-zinc-300 space-y-6">
                            {{ .Content }}
                        </div>
                        {{ else }}
                        <p class="mt-6 text-base text-zinc-800 dark:text-zinc-300">
                            {{ if .Description }}{{ .Description }}{{ else }}Games and interactive projects.{{ end }}
                        </p>
                        {{ end }}
                    </div>

                    <!-- Right column: game list (desktop sidebar) / below content (mobile) -->
                    <div class="mt-16 lg:mt-0 lg:col-span-1">
                        <div class="lg:sticky lg:top-8">
                            <h2 class="text-sm font-semibold text-zinc-900 dark:text-zinc-50 uppercase tracking-widest mb-6">Games</h2>
                            <ul class="space-y-4">
                                {{ range .Pages }}
                                <li>
                                    <a href="{{ .RelPermalink }}"
                                       class="group flex flex-col rounded-xl p-3 -mx-3 transition hover:bg-zinc-50 dark:hover:bg-zinc-800/50">
                                        <span class="text-sm font-medium text-zinc-900 dark:text-zinc-50 group-hover:text-teal-500">
                                            {{ .Title }}
                                        </span>
                                        {{ if .Summary }}
                                        <span class="mt-1 text-xs text-zinc-500 dark:text-zinc-400 line-clamp-2">
                                            {{ .Summary | plainify | htmlUnescape }}
                                        </span>
                                        {{ end }}
                                    </a>
                                </li>
                                {{ end }}
                            </ul>
                        </div>
                    </div>

                </div>
            </div>
        </div>
    </div>
</div>
{{ end }}
```

Key implementation notes:
- `lg:sticky lg:top-8` on the sidebar inner div keeps the game list visible while scrolling the long left-column content on desktop.
- `mt-16 lg:mt-0` on the right column gives vertical spacing on mobile (below content) but removes it on desktop (side-by-side).
- Use `line-clamp-2` for summary truncation in the sidebar. Tailwind CSS v4 supports this natively.
- Do NOT copy the full article-style card layout from `_default/list.html` into the sidebar — keep the sidebar compact with just title + short summary.
- Maintain all dark mode classes (`dark:text-zinc-50`, `dark:text-zinc-300`, etc.) consistent with the rest of the site.
  </action>
  <verify>
    <automated>cd /Users/tanis/Documents/valeriosantinelli-hugo-ai && hugo --minify 2>&1 | tail -5</automated>
  </verify>
  <done>
- `layouts/games/list.html` exists
- `hugo --minify` builds without errors
- On desktop viewport (≥1024px), the games section page shows a two-column layout with main content on the left and game list links on the right
- On mobile, the game list appears below the main content
  </done>
</task>

</tasks>

<verification>
After task completion:
1. Run `hugo server` and visit `http://localhost:1313/games/`
2. Resize browser to desktop width (≥1024px) — confirm two-column layout with game list sidebar on the right
3. Resize to mobile width — confirm game list appears below main content
4. Verify dark mode renders correctly (toggle dark mode if available)
5. Click a game link in the sidebar to confirm navigation works
</verification>

<success_criteria>
- Games section page renders without Hugo build errors
- Desktop: two-column layout (main content left, game list right)
- Mobile: stacked layout (main content above, game list below)
- All game pages linked from sidebar are navigable
- Visual style matches existing zinc/teal palette and dark mode support
</success_criteria>

<output>
After completion, create `.planning/quick/3-games-page-desktop-layout-show-game-list/3-SUMMARY.md` with what was implemented.
</output>
