# Validation Strategy: Navigation + Structure (Phase 1)

**Phase:** 01-navigation--structure  
**Date:** 2026-03-10  
**Status:** Pre-validation strategy

---

## Validation Architecture Overview

This phase has **6 success criteria** that must be validated:

| # | Criterion | Validation Type | Coverage |
|---|-----------|-----------------|----------|
| 1 | Navigation menu visible on desktop | Functional | NAV-01 |
| 2 | Navigation works on mobile with touch | Functional | NAV-02 |
| 3 | Logo/link returns to homepage | Functional | NAV-03 |
| 4 | Skills/companies section visible | Visual | LAYOUT-01 |
| 5 | Games section shows content + list | Visual | LAYOUT-02 |
| 6 | Games list links to individual pages | Functional | LAYOUT-03 |

---

## Validation Approach

### Dimension 1: Code Completeness (Automated)

**Goal:** Verify all required files were created/modified.

**Checks:**
- [ ] Navigation partial exists and is properly structured
- [ ] Menu configuration in Hugo config
- [ ] Mobile responsive CSS is defined
- [ ] Homepage template includes skills section
- [ ] Games section template exists
- [ ] All links point to valid routes

**Tools:** `find` commands, file existence checks, Hugo build verification.

---

### Dimension 2: Functional Verification (Automated + Manual)

**Goal:** Verify navigation and layout work as expected.

**Tests:**
- [ ] Desktop navigation renders with all sections
- [ ] Touch interactions work on mobile (simulated)
- [ ] Logo/link navigation to homepage works
- [ ] Skills section displays (or shows placeholder)
- [ ] Games section shows main content + list
- [ ] Game links navigate correctly

**Tools:** Playwright/Cypress for browser tests, Hugo `hugo server` for local testing.

---

### Dimension 3: Visual Verification (Manual Checkpoint)

**Goal:** Verify layout meets visual requirements.

**Checkpoints:**
- [ ] Skills/companies box displays properly (even if empty)
- [ ] Games section has proper content hierarchy
- [ ] Visual appeal meets aesthetic standards

**Method:** Human review of deployed site or screenshot.

---

### Dimension 4: Mobile Responsiveness (Browser Simulation)

**Goal:** Verify layout adapts to mobile screens.

**Tests:**
- [ ] Navigation collapses to mobile menu at ~768px
- [ ] Menu icon/tap works correctly
- [ ] Text is readable at mobile widths
- [ ] Touch targets are adequately sized (≥44px)

**Tools:** Browser DevTools device emulation, Playwright mobile context.

---

### Dimension 5: Cross-Page Consistency (Automated)

**Goal:** Verify navigation works across all pages.

**Checks:**
- [ ] Navigation present on all pages
- [ ] Logo works on all pages
- [ ] Current page is highlighted in menu
- [ ] No broken links across pages

**Tools:** Hugo build verification, link checking.

---

### Dimension 6: Requirements Coverage (Traceability)

**Goal:** Verify all 6 requirements are addressed.

| Requirement | Plan | Task | Verification |
|-------------|------|------|--------------|
| NAV-01 | [Plan X] | [Task] | [test command] |
| NAV-02 | [Plan X] | [Task] | [test command] |
| NAV-03 | [Plan X] | [Task] | [test command] |
| LAYOUT-01 | [Plan X] | [Task] | [test command] |
| LAYOUT-02 | [Plan X] | [Task] | [test command] |
| LAYOUT-03 | [Plan X] | [Task] | [test command] |

**Method:** Cross-reference PLAN.md with success criteria.

---

## Validation Workflow

### Step 1: Automated Code Checks
```bash
# Check file existence
test -f layouts/partials/menu.html && echo "PASS: menu.html exists"

# Check Hugo build
hugo build && echo "PASS: Build successful"

# Link checking (if available)
hugo server --build-links && echo "PASS: All links resolved"
```

### Step 2: Functional Tests
```bash
# Playwright/Cypress tests
npx playwright test --grep "navigation"
npx playwright test --grep "mobile"
```

### Step 3: Visual Checkpoint
- Deploy to preview URL
- Human review of screenshots
- Report issues before proceeding

### Step 4: Mobile Responsiveness Test
- Test at 320px, 375px, 414px widths
- Verify touch interactions
- Check text sizing and spacing

### Step 5: Requirements Traceability Review
- Cross-reference PLAN.md with success criteria
- Verify every criterion has corresponding test

---

## Pass/Fail Criteria

**PASS:** All automated checks + 4/6 manual checkpoints complete without critical issues.

**FAIL:** Any of:
- Build fails
- Navigation doesn't work on mobile
- Logo navigation broken
- Sections missing from homepage
- Critical visual issues

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| Mobile menu not touch-friendly | Test with Playwright mobile emulation |
| Sections not visible | Visual checkpoint with screenshots |
| Broken links | Hugo build with link verification |
| Inconsistent navigation | Test on multiple page templates |

---

## Approval Gate

| Checkpoint | Owner | Decision |
|------------|-------|----------|
| Automated code checks | Claude | Pass/Fail |
| Functional tests | Claude | Pass/Fail |
| Visual review | Human | Approve/Revise |
| Mobile testing | Claude | Pass/Fail |
| Requirements coverage | Claude | Pass/Fail |

---

*Strategy created: 2026-03-10*
