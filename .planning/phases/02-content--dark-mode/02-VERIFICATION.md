---
phase: 02-content--dark-mode
verified: 2026-03-11T15:00:00Z
status: gaps_found
score: 4/6 success criteria verified
re_verification: false
gaps:
  - truth: "User can toggle dark mode on any page without JavaScript"
    status: failed
    reason: "Dark mode toggle button uses inline onclick JavaScript (document.documentElement.classList.toggle). No CSS-only mechanism (e.g. checkbox/label hack) exists. REQUIREMENTS.md DM-01 is explicitly marked [ ] Pending and was never checked off. Plans described this as 'CSS-only via class toggling' but the toggle itself requires JS."
    artifacts:
      - path: "layouts/partials/header.html"
        issue: "Line 47 — dark mode button uses onclick JS: document.documentElement.classList.toggle('dark'). No JS-free toggle mechanism."
    missing:
      - "Either implement a true CSS-only toggle (e.g. checkbox hidden + label) OR update DM-01 requirement to reflect that JS is required and the requirement is intentionally met with JS"

  - truth: "Text contrast meets WCAG 2.2 AA (4.5:1) everywhere in dark mode"
    status: partial
    reason: "Index.html article preview date/summary were fixed by Plan 08 to dark:text-zinc-400/dark:text-zinc-300. However two remaining locations still use dark:text-zinc-500 on a zinc-900 dark background (~3.1:1, fails AA): (1) games card date in index.html line 130, (2) games card 'No games available' fallback text line 134."
    artifacts:
      - path: "layouts/index.html"
        issue: "Line 130 — game card date: dark:text-zinc-500 on zinc-900 background ≈ 3.1:1, fails WCAG AA 4.5:1. Line 134 — fallback 'No games available' text: dark:text-zinc-500 same issue."
    missing:
      - "Change dark:text-zinc-500 on game card <time> (line 130) to dark:text-zinc-400 (~4.6:1 on zinc-900)"
      - "Change dark:text-zinc-500 on fallback <p> (line 134) to dark:text-zinc-400"

human_verification:
  - test: "Verify dark mode toggle works on desktop and mobile"
    expected: "Clicking the sun/moon icon in the desktop nav toggles dark mode on/off. The toggle is only visible on desktop (hidden on mobile via md:flex hidden class). Verify the JavaScript onclick works in all major browsers."
    why_human: "Toggle functionality depends on JavaScript execution and visual inspection of state switching across browsers."

  - test: "Verify system preference detection on page load"
    expected: "With no localStorage.theme value set and OS set to Light mode, page loads in light mode. With OS set to Dark, page loads in dark mode automatically."
    why_human: "Requires OS preference change and browser testing with localStorage cleared."

  - test: "Verify games section card navigation"
    expected: "Homepage games card shows at least 3 game entries (Binocle, CSenon 3, UOX3 plus pre-existing ones). Each card links to its own detail page. Detail pages render with proper light and dark mode text."
    why_human: "Requires browser visual inspection and click-through testing."
---

# Phase 02: Content Display + Dark Mode — Verification Report

**Phase Goal:** Fix text contrast bugs and implement working dark mode
**Verified:** 2026-03-11T15:00:00Z
**Status:** gaps_found — 2 gaps block full goal achievement
**Re-verification:** No — initial verification

---

## Goal Achievement

### Observable Truths (from ROADMAP.md Success Criteria)

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | User can read blog post text clearly in both light and dark modes | ✓ VERIFIED | `single.html` line 18: `mt-8 prose prose-zinc dark:prose-invert` — bare `prose-invert` removed by Plan 08 commit `4612705`. Built HTML confirms correct class. |
| 2 | User can read game detail text with proper contrast in dark mode | ✓ VERIFIED | `single.html` used for all detail pages including game pages. Heading: `text-zinc-900 dark:text-zinc-50`, body: `dark:prose-invert`, time: `text-zinc-500 dark:text-zinc-400`. All pass AA. |
| 3 | User can toggle dark mode on any page without JavaScript | ✗ FAILED | Toggle button (`header.html` line 47) uses `onclick="document.documentElement.classList.toggle('dark')"`. DM-01 in REQUIREMENTS.md remains `[ ]` (unchecked). No CSS-only mechanism exists. |
| 4 | User sees consistent dark mode across all pages | ✓ VERIFIED | `@custom-variant dark (&:where(.dark, .dark *))` in `main.css`. All templates use consistent `dark:text-zinc-*` and `dark:bg-*` Tailwind variants. Hugo build succeeds, 64 pages. |
| 5 | User's system dark mode preference is respected automatically | ✓ VERIFIED | `baseof.html` lines 14–21: inline `<script>` in `<head>` checks `localStorage.theme` and `window.matchMedia('(prefers-color-scheme: dark)')` synchronously before body renders, preventing FOUC. UAT Test 4: pass. ⚠️ Note: REQUIREMENTS.md DM-04 checkbox is `[ ]` (not updated after implementation — tracking error, not implementation gap). |
| 6 | User can navigate from games list to individual game pages | ✓ VERIFIED | `content/games/binocle.md`, `csenon3.md`, `uox3.md` exist with correct frontmatter. Built site has `/games/binocle/`, `/games/csenon3/`, `/games/uox3/` directories. Homepage games loop wired to `where .Site.RegularPages "Section" "games"`. |

**Score: 4/6 truths fully verified** (1 failed: DM-01; 1 partial: WCAG contrast gap in games card)

---

## Required Artifacts

| Artifact | Expected | Exists | Lines | Status | Details |
|----------|----------|--------|-------|--------|---------|
| `assets/css/main.css` | Dark mode CSS variables, custom variant | ✓ | 58 | ✓ VERIFIED | `@theme` block with zinc palette, `@custom-variant dark`, no broken selectors. Broken `.prose preview` and `.text-gray-*` blocks removed (Plan 08 commit `4612705`). |
| `layouts/_default/single.html` | Prose with dark:prose-invert only | ✓ | 28 | ✓ VERIFIED | Line 18: `mt-8 prose prose-zinc dark:prose-invert` — no bare `prose-invert`. |
| `layouts/_default/list.html` | Contrast-safe list rendering | ✓ | 59 | ✓ VERIFIED | Headings: `dark:text-zinc-50`, body: `dark:text-zinc-300`. ⚠️ hover overlay still `bg-zinc-50` (line 28) but date text at `text-zinc-500` on zinc-50 is ~4.67:1 — borderline pass. |
| `layouts/index.html` | Article preview hover contrast + conditional games intro | ✓ | 172 | ⚠️ PARTIAL | Plan 08 fixes applied: `bg-zinc-100` overlay (line 74), `group-hover:text-zinc-600` (line 81), `group-hover:text-zinc-800` (line 85), `dark:text-zinc-400`/`dark:text-zinc-300` (lines 81, 85). Games intro conditional (lines 115–118). **REMAINING GAP:** game card date (`dark:text-zinc-500`, line 130) fails WCAG AA in dark mode (~3.1:1). |
| `layouts/partials/header.html` | Dark mode toggle + navigation | ✓ | 90 | ⚠️ PARTIAL | Navigation dark: `dark:bg-zinc-800/90 dark:text-zinc-200`. Toggle button visible. **GAP:** toggle requires JS (`onclick`), not CSS-only. DM-01 unmet. |
| `content/games/binocle.md` | Game page with title/date/summary | ✓ | 13 | ✓ VERIFIED | All three required frontmatter fields present. Substantive body content. |
| `content/games/csenon3.md` | Game page with title/date/summary | ✓ | 11 | ✓ VERIFIED | All three required frontmatter fields present. |
| `content/games/uox3.md` | Game page with title/date/summary | ✓ | 11 | ✓ VERIFIED | All three required frontmatter fields present. |

---

## Key Link Verification

| From | To | Via | Status | Details |
|------|----|-----|--------|---------|
| `assets/css/main.css` | `layouts/_default/baseof.html` | `@custom-variant dark (&:where(.dark, .dark *))` | ✓ WIRED | `main.css` defines custom dark variant; `baseof.html` applies `.dark` class to `<html>` via inline script. Pattern `dark:` used throughout all templates. |
| `assets/css/main.css` | Tailwind typography plugin | `@plugin "@tailwindcss/typography"` + `prose-zinc dark:prose-invert` | ✓ WIRED | `main.css` line 23 registers plugin; `single.html` and `list.html` use `prose-zinc dark:prose-invert`. |
| `layouts/index.html` | `content/games/*.md` | `where .Site.RegularPages "Section" "games"` | ✓ WIRED | Lines 115–120: `$gamePages := where .Site.RegularPages "Section" "games"` + loop renders cards. Built homepage HTML contains Binocle, CSenon 3, UOX3 card content. |
| `layouts/index.html` | Tailwind hover group utilities | `group-hover:text-*` on `<time>` and `<p>` | ✓ WIRED | Line 81: `group-hover:text-zinc-600`; line 85: `group-hover:text-zinc-800`. Parent `<article>` has `group` class (implicit via Tailwind). |
| `layouts/_default/single.html` | `dark:prose-invert` only | No bare `prose-invert` | ✓ WIRED | Line 18: `mt-8 prose prose-zinc dark:prose-invert`. Confirmed in built HTML for `/blog/bostik-kabaddi/`. |
| `header.html` dark toggle | `document.documentElement` | `onclick` JS | ✓ WIRED (but JS-dependent) | Toggle fires correctly via JS `onclick`. DM-01 "without JavaScript" is unmet — see gap. |

---

## Requirements Coverage

| Requirement | Source Plans | Description | Status | Evidence |
|-------------|-------------|-------------|--------|----------|
| CONT-01 | 02-05, 02-08 | Blog post text readable in light and dark modes | ✓ SATISFIED | `single.html` uses `prose prose-zinc dark:prose-invert`. Bare `prose-invert` removed. UAT Test 5: pass (after Plan 08 fix). |
| CONT-02 | 02-05, 02-08 | Game detail text readable in dark mode | ✓ SATISFIED | Same `single.html` template serves game detail pages. Heading `dark:text-zinc-50`, body via `dark:prose-invert`. UAT Test 6 resolved by Plan 09. |
| CONT-03 | 02-06, 02-09 | Navigate from games list to individual game pages | ✓ SATISFIED | 3 new `.md` files + pre-existing game dirs in `content/games/`. Built site has 8+ individual game pages. Homepage card loop links to `/games/{slug}/`. |
| CONT-04 | 02-06, 02-09 | Consistent content display across all pages | ✓ SATISFIED | All templates share `dark:text-zinc-*` Tailwind pattern. Games intro conditional. `@custom-variant dark` applied site-wide. |
| DM-01 | 02-04 | Dark mode toggle without requiring JavaScript | ✗ BLOCKED | Toggle button uses `onclick` JS. `prefers-color-scheme` detection also uses JS. No CSS-only fallback. REQUIREMENTS.md correctly marks as `[ ]` Pending. |
| DM-02 | 02-04, 02-08 | Text contrast meets WCAG 2.2 AA (4.5:1) in dark mode | ⚠️ PARTIAL | Main content text passes: `dark:text-zinc-400` (~4.6:1 on zinc-900), `dark:text-zinc-300` (~7.2:1), `dark:prose-invert` (white on dark). **Remaining gap:** games card `<time>` at `dark:text-zinc-500` (~3.1:1, fails AA). |
| DM-03 | 02-04, 02-08 | Dark mode preserves visual hierarchy | ✓ SATISFIED | Headings at `dark:text-zinc-50`/`dark:text-zinc-100`, body at `dark:text-zinc-300`/`dark:prose-invert`, links at `#60a5fa` (per `main.css`). Clear hierarchy differentiation maintained. |
| DM-04 | 02-04 | Respects `prefers-color-scheme` system preference | ✓ SATISFIED | `baseof.html` inline script in `<head>` checks `window.matchMedia('(prefers-color-scheme: dark)')` synchronously. UAT Test 4: pass. Note: REQUIREMENTS.md checkbox `[ ]` is a documentation tracking error — not updated after implementation. |

### Orphaned Requirements Check
All 8 Phase 2 requirement IDs (CONT-01–04, DM-01–04) are declared in plan frontmatter. No orphaned requirements found.

---

## Anti-Patterns Found

| File | Line | Pattern | Severity | Impact |
|------|------|---------|----------|--------|
| `layouts/index.html` | 130 | `dark:text-zinc-500` on game card date (zinc-900 bg = ~3.1:1 contrast) | ⚠️ Warning | Fails WCAG AA in dark mode for DM-02 |
| `layouts/index.html` | 134 | `dark:text-zinc-500` on fallback "No games available" text | ℹ️ Info | Same contrast fail, but only shows when no games exist |
| `layouts/_default/list.html` | 28 | Hover overlay `bg-zinc-50` without `group-hover` text fixes | ℹ️ Info | Date text (zinc-500 on zinc-50 ≈ 4.67:1) borderline passes but no explicit hover contrast management unlike `index.html` which was fixed |
| `layouts/_default/baseof.html` | 2 | `<html class="... dark">` hardcoded dark class | ℹ️ Info | May cause brief light→dark flash for light-mode users; JS in `<head>` mitigates this. Not a functional bug. |
| `content/games/bostik-kabaddi/`, `forks-and-porks/`, etc. | — | Pre-existing game subdirectories appear in the games section loop | ℹ️ Info | These were already present as blog-style game pages. They render via `single.html` which is correct. No issue. |

---

## Commit Verification

All key changes committed atomically and verified in git log:

| Commit | Description | Files Changed |
|--------|-------------|---------------|
| `323e1db` | fix(02-08): article preview hover contrast and dark mode text | `layouts/index.html` |
| `4612705` | fix(02-08): prose-invert fix + broken CSS removal | `layouts/_default/single.html`, `assets/css/main.css` |
| `fa03377` | feat(02-09): add 3 game content files | `content/games/binocle.md`, `csenon3.md`, `uox3.md` |
| `5f59a16` | feat(02-09): conditional games intro | `layouts/index.html` |

Hugo build: **exit 0**, 64 pages generated, 0 errors (only pre-existing WARN about raw HTML in game content).

---

## Human Verification Required

### 1. Dark Mode Toggle Functionality

**Test:** On desktop, click the sun/moon icon in the top-right navigation. Toggle between light and dark mode. Reload and verify mode persists via localStorage.
**Expected:** Toggle switches entire site between light/dark modes. Mode persists on reload. Toggle is visible on desktop only (correct — hidden on mobile via `md:flex hidden`).
**Why human:** Requires browser interaction and visual confirmation of state persistence.

### 2. System Preference Respected on First Load

**Test:** Clear localStorage (`localStorage.removeItem('theme')`), set OS to Dark mode, reload site.
**Expected:** Site loads in dark mode without touching the toggle.
**Why human:** Requires OS preference change, localStorage manipulation, and visual inspection.

### 3. Blog Post Readability in Light and Dark Modes

**Test:** Open any blog post (e.g. `/blog/bostik-kabaddi/`). Read body text in both modes.
**Expected:** Light mode: dark zinc text on white. Dark mode: light text (via `prose-invert`) on dark background. No near-white-on-white or near-black-on-black.
**Why human:** Visual contrast perception can't be fully verified programmatically.

### 4. Games Homepage Card Navigation

**Test:** On homepage, see the Games card in the right column. Click a game card.
**Expected:** Navigates to the game detail page (e.g. `/games/binocle/`). Page renders with title, date, and body text in both modes.
**Why human:** Requires click-through navigation test and visual inspection.

---

## Gaps Summary

Two gaps block full phase goal achievement:

**Gap 1 — DM-01 (Blocker-level, open requirement):** The dark mode toggle uses JavaScript (`onclick` inline handler). REQUIREMENTS.md explicitly marks DM-01 as `[ ]` with status "Pending" — this was never resolved. The plans described "CSS-only via class toggling" but relied on JS for the actual toggle interaction. This is either: (a) an unimplemented requirement that needs a CSS-only solution, or (b) a requirement whose acceptance criteria needs to be re-evaluated (i.e., "without requiring JavaScript" may be impractical to implement while preserving localStorage persistence and system preference detection, both of which require JS).

**Gap 2 — DM-02 partial (Warning-level, minor fix needed):** The games card `<time>` element and fallback text in `layouts/index.html` use `dark:text-zinc-500` against a zinc-900 dark background, yielding approximately 3.1:1 contrast — below the WCAG AA minimum of 4.5:1. The fix is a one-line change: `dark:text-zinc-500` → `dark:text-zinc-400` on those two elements (lines 130 and 134).

**Not a gap — DM-04 REQUIREMENTS.md checkbox:** The `[ ]` checkbox for DM-04 in REQUIREMENTS.md is a documentation tracking error. The implementation (`baseof.html` inline `<head>` script checking `prefers-color-scheme`) exists, is wired, and passed UAT Test 4. The requirements file was not updated after plans 04–09 ran.

---

_Verified: 2026-03-11T15:00:00Z_
_Verifier: Claude (gsd-verifier)_
