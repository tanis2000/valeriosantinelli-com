---
phase: quick-04
plan: 04
subsystem: layouts/games
tags: [hugo, templates, images, tailwind, games]
dependency_graph:
  requires: [quick-03]
  provides: [games-sidebar-cover-images]
  affects: [layouts/games/list.html]
tech_stack:
  added: []
  patterns: [hugo-page-resources, conditional-image-rendering]
key_files:
  modified:
    - layouts/games/list.html
decisions:
  - Used .Resources.Get with printf "images/%s" pattern for Hugo page bundle resource lookup
  - Used h-32 (128px) fixed height with object-cover to ensure uniform card sizing
  - Guarded image rendering with nil check — games missing coverImage param render unchanged
metrics:
  duration: "~5 minutes"
  completed: "2026-03-12"
  tasks_completed: 1
  files_modified: 1
---

# Quick Task 04: Add Cover Image to Games List Sidebar — Summary

**One-liner:** Hugo page resource cover image thumbnails (128px, object-cover) added to each games sidebar entry via `.Params.coverImage` + `.Resources.Get`.

---

## What Was Done

Added cover image rendering to each game entry in the sidebar of `layouts/games/list.html`. Before the game title, the template now looks up the page's `params.coverImage` front matter value and attempts to resolve it via Hugo's page resource API. If found, a 128px-tall, full-width, rounded thumbnail image is rendered above the title. Games without a `coverImage` param or with a missing image file render exactly as before.

---

## Tasks Completed

| # | Task | Commit | Files Modified |
|---|------|--------|----------------|
| 1 | Add cover image to each game entry in the sidebar | bb353de | layouts/games/list.html |

---

## Changes Made

### `layouts/games/list.html`

Added the following Hugo template logic inside the `{{ range .Pages }}` loop, before the existing `<a>` content:

```html
{{ $cover := "" }}
{{ if .Params.coverImage }}
  {{ $cover = .Resources.Get (printf "images/%s" .Params.coverImage) }}
{{ end }}
```

And inside the `<a>` element, as the first child:

```html
{{ if $cover }}
<img src="{{ $cover.RelPermalink }}" alt="{{ .Title }}" class="w-full h-32 rounded-lg object-cover mb-2">
{{ end }}
```

---

## Verification

- `hugo --gc --minify` exits 0 with no template errors — **PASSED**
- Build output clean (no ERROR or WARN lines outside expected pagination notices)

---

## Deviations from Plan

None — plan executed exactly as written.

---

## Self-Check: PASSED

- `layouts/games/list.html` exists and contains `.Params.coverImage` and `.Resources.Get` — confirmed
- Commit `bb353de` exists — confirmed
- Hugo build passes without errors — confirmed
