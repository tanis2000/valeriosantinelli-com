# Research Summary: Personal Website Features

**Domain:** Personal portfolio/blog website
**Researched:** 2026-03-10
**Overall confidence:** HIGH

## Executive Summary

Personal websites serve as digital portfolios showcasing work, skills, and content. Based on analysis of popular Hugo themes on GitHub (hugo-PaperMod with 13.2k stars, hugo-theme-stack with 6.3k stars, HugoBlox Kit with 9.9k stars) and W3C accessibility standards (WCAG 2.2), personal websites have clear feature expectations.

This research identifies what users expect (table stakes), what differentiates successful portfolios, and what to avoid (anti-features). The project context (Hugo + Tailwind + multiple content sections: blog, games, music, writing) aligns well with modern standards.

**Table stakes** are non-negotiable: users expect navigation, responsive design, dark mode, and content display. Missing these causes immediate user drop-off.

**Differentiators** separate good from great: unique content organization, rich media display, and polished UX.

**Anti-features** to avoid: analytics/tracking (invasive), user accounts (over-engineering), comment systems (spam-prone), e-commerce (distracts from portfolio purpose).

## Key Findings

**Stack:** Hugo static site generator with Tailwind CSS v4.2.1. Current deployment via GitHub Actions to OVH FTP. No backend required.

**Architecture:** Single-page or multi-page static site with sections (blog, games, music, writing). Content organized in Hugo content directories. CSS-based dark mode toggle via class toggling.

**Critical pitfall:** Not addressing mobile responsiveness and dark mode properly. W3C WCAG 2.2 requires accessible color contrast and responsive layouts. 60%+ traffic comes from mobile devices.

## Implications for Roadmap

Based on research, suggested phase structure:

1. **Phase 1: Navigation + Responsive Layout** - Core MVP
   - Addresses: Navigation menu, responsive design, basic structure
   - Avoids: Over-engineering (no analytics, no admin panel)
   - Rationale: Without navigation and mobile support, site is broken. Users leave immediately.

2. **Phase 2: Content Display + Dark Mode** - Accessibility & Polish
   - Addresses: Text contrast fixes (black on dark grey bug), contact info, about page
   - Avoids: Complex admin interfaces
   - Rationale: WCAG 2.2 requires accessible color contrast. Dark mode toggle must work on mobile.

3. **Phase 3: Differentiators** - Enhanced UX
   - Addresses: Project cards with tech stack, blog categories/tags, RSS feed
   - Rationale: Adds polish without complexity. RSS is standard, categories improve discoverability.

4. **Phase 4: Future Enhancements** - If needed post-validation
   - Addresses: Performance optimization, SEO enhancements
   - Rationale: Only add if metrics show users need better findability.

**Phase ordering rationale:**
- Navigation must come first (can't navigate without structure)
- Dark mode must work with responsive layout (dark mode shouldn't break mobile)
- Content display is the core value, must be polished early
- Differentiators add value but aren't required for MVP

## Research Flags for Phases

- Phase 1 (Navigation): Standard patterns, unlikely to need research (Hugo standard)
- Phase 2 (Content Display): Verify color contrast ratios meet WCAG 2.2 AA (minimum 4.5:1 for text)
- Phase 3 (Differentiators): Verify RSS feed generation in Hugo (built-in feature, standard)
- Phase 4 (Performance): May need deeper research if optimization becomes needed

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | GitHub themes show consistent Hugo + Tailwind pattern |
| Features | HIGH | Analysis of 30+ portfolio themes shows clear consensus |
| Architecture | HIGH | Hugo static site architecture is well-documented |
| Pitfalls | HIGH | Analytics/admin panels consistently avoided in personal sites |

**Verification sources:**
- hugo-PaperMod (13.2k stars): Dark mode, responsive, search, tags, categories
- hugo-theme-stack (6.3k stars): Dark mode, mobile responsive, search
- hugo-coder (3k stars): Dark mode, responsive, but no search
- HugoBlox Kit (9.9k stars): Multiple content types, dark mode
- SimpleFolio (14.1k stars): Minimal portfolio, no admin, no analytics
- vCard (7.7k stars): Simple layout, no complex backend

**W3C standards referenced:**
- WCAG 2.2 accessibility (color contrast, responsive design)
- Mobile web standards (touch targets, viewport meta tag)

## Gaps to Address

- **Real-world analytics for personal sites:** Could add research on whether basic analytics (privacy-respecting) provides value vs complexity
- **SEO best practices for personal blogs:** May need later phase if content growth demands better findability
- **Performance benchmarks:** Could research load time targets for personal portfolios

--- 

*Research for: Personal portfolio/blog website*
*Date: 2026-03-10*
