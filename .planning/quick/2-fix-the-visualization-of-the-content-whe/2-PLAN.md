---
phase: quick
plan: 02
type: execute
wave: 1
depends_on: []
files_modified:
  - layouts/_default/single.html
  - layouts/_default/list.html
autonomous: false
requirements: []
must_haves:
  truths:
    - "User sees no date line when content has no date field"
    - "User sees date when content has date field"
    - "Layout remains consistent regardless of date presence"
  artifacts:
    - path: "layouts/_default/single.html"
      provides: "Conditional date rendering for single pages"
      contains: "if .Date"
    - path: "layouts/_default/list.html"
      provides: "Conditional date rendering for list pages"
      contains: "if .Date"
  key_links:
    - from: "layouts/_default/single.html"
      to: "content/**/*.md"
      via: "conditional date check"
      pattern: "{{ if \\.Date }}"
    - from: "layouts/_default/list.html"
      to: "content/**/*.md"
      via: "conditional date check"
      pattern: "{{ if \\.Date }}"
---

# Fix Date Visualization When No Date Is Present

**Objective:** Prevent empty date lines from appearing when content pages don't have a date field in their frontmatter.

**Purpose:** When a content file lacks a `date` field, Hugo's `.Date.Format` renders an empty or broken date line, creating visual gaps in the layout. This fix ensures dates only appear when explicitly provided.

**Output:** Modified templates that conditionally render dates only when available.

## Execution Context

@./.codex/get-shit-done/workflows/execute-plan.md
@./.codex/get-shit-done/templates/summary.md

## Context

@.planning/STATE.md
@.planning/ROADMAP.md
@.planning/quick/2-fix-the-visualization-of-the-content-whe/2-CONTEXT.md

## Tasks

<task type="auto">
  <name>Fix single.html date rendering</name>
  <files>layouts/_default/single.html</files>
  <action>
    Wrap the date line (lines 13-16) in a conditional that checks if .Date exists before rendering. Use Hugo's `if .Date` to guard the date display block. The date should only appear when a date field is present in the frontmatter.
  </action>
  <verify>
    Check that single.html uses conditional date rendering:
    - Line 13 should start with `{{ if .Date }}`
    - Line 16 should end with `{{ end }}`
  </done>
  <done>Date line wrapped in conditional, no date shown when .Date is missing</done>
</task>

<task type="auto">
  <name>Fix list.html date rendering</name>
  <files>layouts/_default/list.html</files>
  <action>
    Wrap both date lines in list.html with conditionals:
    - Lines 34-37 (mobile date): Wrap with `{{ if .Date }}...{{ end }}`
    - Lines 52-53 (desktop date): Wrap with `{{ if .Date }}...{{ end }}`
    
    This ensures dates only appear when the content file has a date field.
  </action>
  <verify>
    Check that list.html uses conditional date rendering:
    - Mobile date (around line 34) wrapped in `{{ if .Date }}`
    - Desktop date (around line 52) wrapped in `{{ if .Date }}`
  </done>
  <done>Both mobile and desktop dates wrapped in conditionals</done>
</task>

<task type="checkpoint:human-verify">
  <name>Verify date conditional rendering</name>
  <files></files>
  <action></action>
  <what-built>Date conditional rendering in single.html and list.html</what-built>
  <verify>
    1. Visit a page with a date (e.g., /blog/rust-game-prototype/) - date should appear
    2. Create a test page without a date field and verify no date line appears
    3. Check both light and dark modes - no visual gaps where date would be
  </verify>
  <done>Date lines wrapped in conditionals, no empty dates</done>
  <resume-signal>Type "approved" or describe issues</resume-signal>
</task>

## Verification

- [ ] Date lines wrapped in `{{ if .Date }}` conditionals
- [ ] Pages with dates still show dates correctly
- [ ] Pages without dates show no date line (no visual gap)
- [ ] Dark mode and light mode both work correctly

## Success Criteria

- [ ] No empty date lines appear on pages without a date field
- [ ] Pages with dates continue to display dates correctly
- [ ] Layout remains consistent regardless of date presence