---
status: diagnosed
phase: 02-content--dark-mode
source: "02-04-SUMMARY.md, 02-05-SUMMARY.md, 02-06-SUMMARY.md, 02-07-SUMMARY.md"
started: "2026-03-11T14:00:00Z"
updated: "2026-03-11T14:30:00Z"
---

## Current Test
<!-- OVERWRITE each test - shows where we are -->

[testing complete]

## Tests

### 1. Dark Mode Toggle
expected: A dark mode toggle button is visible in the header. Clicking it switches the entire site to dark mode (background darkens, text lightens). Clicking again returns to light mode. No JavaScript is required for the mode to persist — it should work via CSS only.
result: pass

### 2. Text Contrast in Light Mode
expected: All text — headings, body copy, dates, links — is clearly readable against the light background. Nothing appears washed out or hard to read.
result: issue
reported: "hovering on the preview of the articles on the homepage makes the text change its color to a color too close to the background and it becomes unreadable"
severity: major

### 3. Text Contrast in Dark Mode
expected: All text — headings, body copy, dates, links — is clearly readable against the dark background. Nothing blends into the background or disappears.
result: issue
reported: "the text of the preview of the articles on the homepage is black on dark gray and unreadable"
severity: major

### 4. System Preference Detection
expected: With the manual toggle in its default position, set your OS to dark mode (System Settings → Appearance → Dark). Reload the site. It should automatically display in dark mode without you touching the toggle.
result: pass

### 5. Blog Post Readability
expected: Open a blog post. In both light and dark mode: the title, date, and body text are all easy to read. Links within the post are visibly distinguishable from regular text.
result: issue
reported: "all is good in dark mode. in light mode the main text is almost unreadable because it's too light and too close to the background color"
severity: major

### 6. Game Detail Page Readability
expected: Open a game detail page. In both light and dark mode: the title, date, and content are readable. The page looks consistent with the blog post style.
result: issue
reported: "I cannot open a game detail page because the games section only shows the main content and there are no previews of all the games that should be contained in that section"
severity: blocker

### 7. Navigation Menu Dark Mode
expected: In dark mode, the desktop nav menu and (if tested on mobile) the mobile nav menu both display correctly — links are legible, backgrounds are dark, nothing looks broken.
result: pass

### 8. Cross-Page Consistency
expected: Switch to dark mode, then visit: homepage, blog list, a blog post, games list, a game detail page, and the music section. Dark mode styling looks consistent across all of them — same background tone, same text colors, no jarring differences.
result: pass

## Summary

total: 8
passed: 4
issues: 4
pending: 0
skipped: 0

## Gaps

- truth: "All text is clearly readable against the light background with no contrast issues on hover"
  status: failed
  reason: "User reported: hovering on the preview of the articles on the homepage makes the text change its color to a color too close to the background and it becomes unreadable"
  severity: major
  test: 2
  root_cause: "Hover overlay uses bg-zinc-50 (near-white) — date text (text-zinc-400, ~2.6:1 contrast) and summary text (text-zinc-600) lose contrast anchor against that background. No explicit group-hover text colour fix exists."
  artifacts:
    - path: "layouts/index.html"
      issue: "Lines 74 & 81-85 — hover overlay bg-zinc-50; date uses text-zinc-400 (insufficient contrast on zinc-50 background)"
  missing:
    - "Darken hover overlay to bg-zinc-100, OR add group-hover:text-zinc-800 on summary <p> and group-hover:text-zinc-600 on <time> elements"

- truth: "All text is clearly readable against the dark background — nothing blends in or disappears"
  status: failed
  reason: "User reported: the text of the preview of the articles on the homepage is black on dark gray and unreadable"
  severity: major
  test: 3
  root_cause: "dark:text-zinc-500 on <time> elements gives only ~3.1:1 contrast on zinc-900 background. CSS overrides in main.css target .text-gray-* classes but templates use .text-zinc-* so they never fire. Broken selector '.dark .prose preview' (space before preview) targets nothing."
  artifacts:
    - path: "layouts/index.html"
      issue: "Line 81 — dark:text-zinc-500 on <time> (~3.1:1 contrast, fails AA); line 85 — dark:text-zinc-400 on summary borderline"
    - path: "assets/css/main.css"
      issue: "Lines 47-57 override .text-gray-* but templates use .text-zinc-*; line 41 has broken selector '.dark .prose preview' (invalid)"
  missing:
    - "Change dark:text-zinc-500 on <time> to dark:text-zinc-400; change dark:text-zinc-400 on summary <p> to dark:text-zinc-200 or dark:text-zinc-300"
    - "Remove broken '.dark .prose preview' selector from main.css"

- truth: "Blog post body text is clearly readable in light mode"
  status: failed
  reason: "User reported: all is good in dark mode. in light mode the main text is almost unreadable because it's too light and too close to the background color"
  severity: major
  test: 5
  root_cause: "layouts/_default/single.html line 18 includes bare 'prose-invert' class (without dark: prefix), which applies Tailwind Typography's inverted (light-on-dark) colour scheme in ALL modes including light mode, making body text near-white against white background."
  artifacts:
    - path: "layouts/_default/single.html"
      issue: "Line 18 — class includes bare 'prose-invert' (no dark: prefix) and duplicate 'dark:prose-invert dark:prose-invert'"
  missing:
    - "Change class to 'mt-8 prose prose-zinc dark:prose-invert' — remove bare prose-invert and deduplicate dark: prefix"

- truth: "Games section lists all games as navigable previews leading to individual game detail pages"
  status: failed
  reason: "User reported: I cannot open a game detail page because the games section only shows the main content and there are no previews of all the games that should be contained in that section"
  severity: blocker
  test: 6
  root_cause: "content/games/ contains only _index.md (section intro). No individual game .md files exist, so .Site.RegularPages filtered by section 'games' returns zero results. layouts/index.html line 116 renders $gamesPage.Content (the _index.md text) making only the intro appear."
  artifacts:
    - path: "content/games/"
      issue: "Contains only _index.md — no individual game pages exist as regular pages"
    - path: "layouts/index.html"
      issue: "Line 116 renders $gamesPage.Content unconditionally, showing section intro even when no game entries exist"
  missing:
    - "Create individual game content files under content/games/ (e.g. content/games/game-name.md) with title, date, summary frontmatter"
    - "Consider making $gamesPage.Content rendering on index.html line 116 conditional on no game entries existing"
