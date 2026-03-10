# Personal Website Fixes

## What This Is

A personal portfolio/blog website built with Hugo static site generator. The site serves content across multiple sections including blog, games, music, writing, and a personal "about" page. Currently deployed to OVH via FTP from GitHub Actions CI.

## Core Value

A clean, maintainable personal website that showcases music, writing, games, and articles with excellent dark mode support and proper content organization.

## Requirements

### Validated

<!-- Shipped and confirmed valuable. -->

(None yet — ship to validate)

### Active

<!-- Current scope. Building toward these. -->

- [ ] **FIX-01**: Fix dark mode article preview text color (black on dark grey)
- [ ] **FIX-02**: Fix skills/companies box display on homepage
- [ ] **ORG-01**: Restructure games section to use dedicated content folder instead of blog subfolder

### Out of Scope

<!-- Explicit boundaries. Includes reasoning to prevent re-adding. -->

- New features or functionality — this scope is strictly bug fixes
- Redesign of visual styling beyond what's needed to fix bugs
- New content creation (new games, articles, music)
- Analytics or tracking integration

## Context

**Current State:**
- Hugo Extended with Tailwind CSS v4.2.1
- Content organized in sections: blog, games, music, writing
- Dark mode via CSS classes
- GitHub Actions CI/CD deploying to OVH via FTP
- WordPress migration artifacts present (wp_export.xml, wp-md-export/, download_wp.py)

**Known Issues:**
- Missing security headers
- No test coverage
- Outdated npm dependencies
- Scattered hardcoded configuration

**User Constraints:**
- Must preserve existing deployment process (OVH FTP)
- Must preserve current content structure
- Must support dark mode UI
- Workflow preference: Fix only (no new features)

## Constraints

- **Tech Stack**: Hugo + Tailwind CSS + FTP deployment — must maintain existing stack
- **Timeline**: Bug fixes only — no new feature development
- **Content**: Preserve existing articles, games, music, writing content
- **Deployment**: Keep GitHub Actions → OVH FTP pipeline unchanged

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Dark mode text fix | Article preview text unreadable in dark mode | Improve accessibility |
| Skills box fix | Currently empty/missing functionality | Restore visual completeness |
| Games section restructure | Games currently in blog folder, should be separate | Better content organization |

---

*Last updated: 2026-03-10 after initialization*
