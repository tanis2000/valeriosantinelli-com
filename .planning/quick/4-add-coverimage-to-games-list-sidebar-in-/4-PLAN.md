---
phase: quick-04
plan: 04
type: execute
wave: 1
depends_on: []
files_modified:
  - layouts/games/list.html
autonomous: true
requirements:
  - QUICK-04
must_haves:
  truths:
    - "Each game in the sidebar shows a cover image above the title"
    - "Games without a coverImage still render correctly (no broken image, no layout break)"
    - "Cover images are sized appropriately for the narrow sidebar column"
  artifacts:
    - path: "layouts/games/list.html"
      provides: "Updated sidebar with cover image rendering"
      contains: ".Params.coverImage"
  key_links:
    - from: "layouts/games/list.html"
      to: "content/games/*/images/*.{png,gif,jpg}"
      via: "Hugo page resource lookup (.Resources.Get)"
      pattern: '\\.Resources\\.Get'
---

<objective>
Add cover images to the games sidebar in the games list page.

Purpose: Visually enrich the compact sidebar by showing each game's cover image, making the list more recognisable at a glance.
Output: Updated `layouts/games/list.html` where every sidebar game entry renders its cover image (if available) above the title, sized to fit the narrow sidebar column (~256–320px wide on desktop).
</objective>

<execution_context>
@./.Claude/get-shit-done/workflows/execute-plan.md
@./.Claude/get-shit-done/templates/summary.md
</execution_context>

<context>
@.planning/STATE.md

<!-- Current sidebar template (created in quick task 3): -->
<!-- layouts/games/list.html -->

<!--
Cover image front matter location:
  params:
    coverImage: "ld34-02.gif"   ← filename relative to the game's images/ directory

Each game is a Hugo Page Bundle:
  content/games/forks-and-porks/
    index.md          ← declares params.coverImage: "ld34-02.gif"
    images/
      ld34-02.gif     ← the actual image file

Access pattern in Hugo:
  {{ $img := .Resources.Get (printf "images/%s" .Params.coverImage) }}
  {{ if $img }}
    <img src="{{ $img.RelPermalink }}" ... />
  {{ end }}
-->
</context>

<tasks>

<task type="auto">
  <name>Task 1: Add cover image to each game entry in the sidebar</name>
  <files>layouts/games/list.html</files>
  <action>
In the `{{ range .Pages }}` loop inside the sidebar `<ul>`, update each `<li>` to display the game's cover image before the title.

Steps:
1. Inside `{{ range .Pages }}`, before the `<a>` content, attempt to get the cover image via Hugo's page resources:
   ```
   {{ $cover := "" }}
   {{ if .Params.coverImage }}
     {{ $cover = .Resources.Get (printf "images/%s" .Params.coverImage) }}
   {{ end }}
   ```
2. If `$cover` is non-nil, render an `<img>` tag inside the `<a>`:
   - Full width of the link container: `class="w-full rounded-lg object-cover mb-2"`
   - Fixed height to keep cards uniform: `h-32` (128px) — appropriate for the ~1/3-width sidebar column
   - Use `$cover.RelPermalink` for `src`
   - Use `.Title` for `alt`
3. Keep the existing title `<span>` and optional summary `<span>` unchanged below the image.
4. The `<a>` element already uses `flex flex-col`; adding the image as the first child stacks naturally.
5. Games without a coverImage (or where `.Resources.Get` returns nil) must render exactly as before — no image element emitted.

Final structure inside the `<li>`:
```html
<a href="{{ .RelPermalink }}" class="group flex flex-col rounded-xl p-3 -mx-3 transition hover:bg-zinc-50 dark:hover:bg-zinc-800/50">
  {{ if $cover }}
  <img src="{{ $cover.RelPermalink }}" alt="{{ .Title }}" class="w-full h-32 rounded-lg object-cover mb-2">
  {{ end }}
  <span class="text-sm font-medium text-zinc-900 dark:text-zinc-50 group-hover:text-teal-500">
    {{ .Title }}
  </span>
  {{ if .Summary }}
  <span class="mt-1 text-xs text-zinc-500 dark:text-zinc-400 line-clamp-2">
    {{ .Summary | plainify | htmlUnescape }}
  </span>
  {{ end }}
</a>
```
  </action>
  <verify>
    <automated>hugo --gc --minify 2>&1 | grep -E "ERROR|WARN" | grep -v "WARN.*pagination" || echo "Build clean"</automated>
  </verify>
  <done>
    - Hugo builds without errors
    - Games with a coverImage show a 128px-tall image thumbnail in the sidebar entry
    - Games without a coverImage still render title and summary only, no broken image or layout shift
  </done>
</task>

</tasks>

<verification>
After the build passes:
1. `hugo server` and visit `/games/` in a browser
2. Confirm cover images appear in the right-column sidebar for games that have `params.coverImage` set
3. Confirm games without a coverImage render cleanly (title + summary only)
4. Resize browser to mobile — sidebar appears below the intro text, images should still be well-proportioned
</verification>

<success_criteria>
- `hugo --gc --minify` exits 0 with no template errors
- Each sidebar game entry with a coverImage displays a rounded thumbnail image above the game title
- No broken `<img>` elements for games missing a coverImage
- Images use `object-cover` to avoid distortion regardless of source aspect ratio
</success_criteria>

<output>
After completion, create `.planning/quick/4-add-coverimage-to-games-list-sidebar-in-/4-SUMMARY.md`
</output>
