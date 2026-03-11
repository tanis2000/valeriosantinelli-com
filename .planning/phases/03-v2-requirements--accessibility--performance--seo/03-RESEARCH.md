# Phase 3 Research - v2 Requirements Implementation

**Date:** 2026-03-11  
**Phase:** 03-v2-requirements--accessibility--performance--seo  
**Researcher:** Claude  
**Status:** Pre-research planning

---

## Executive Summary

This phase will implement v2 requirements for accessibility (ACC), performance (PERF), and SEO. The research covers Hugo-specific implementations for these features without introducing new build tools or changing the deployment pipeline.

---

## Research Areas

### 1. Accessibility Requirements (ACC-01, ACC-02, ACC-03)

#### Requirements
- **ACC-01**: Screen reader navigation works for all interactive elements
- **ACC-02**: Keyboard navigation works for all links and controls
- **ACC-03**: Focus indicators visible on interactive elements

#### Implementation Approach

##### ARIA Labels
- Hugo templates need explicit `aria-label` attributes on icons and interactive elements
- Navigation menu items need proper `role="navigation"` and `aria-expanded` states
- Game/article cards need proper semantic structure

##### Keyboard Navigation
- Ensure all links are focusable via Tab key
- Add `tabindex="0"` where needed
- Implement proper focus trap in modals (if any)
- Add `:focus-visible` CSS for keyboard users

##### Focus Indicators
- Custom focus styles using `:focus-visible` pseudo-class
- High-contrast focus rings that work in both light and dark modes
- Minimum size: 2px width with sufficient contrast (4.5:1 ratio)

##### Hugo Implementation
```go
// Example: Add ARIA labels to social icons
<a href="https://x.com/santinellival" aria-label="Follow on Twitter">
  <i class="fi fi-brands-twitter"></i>
</a>
```

#### Key Files to Modify
- `layouts/index.html` - Homepage interactive elements
- `layouts/_default/list.html` - List page navigation
- `layouts/_default/single.html` - Single page navigation
- `assets/css/main.css` - Focus indicator styles

---

### 2. Performance Requirements (PERF-01, PERF-02)

#### Requirements
- **PERF-01**: Homepage loads in under 2 seconds on 3G connection
- **PERF-02**: All images have proper width/height attributes to prevent layout shift

#### Implementation Approach

##### Image Optimization
- Use Hugo Pipes for image processing
- Generate responsive image sets with `srcset`
- Add `loading="lazy"` for below-the-fold images
- Specify explicit `width` and `height` attributes

##### Critical CSS
- Extract and inline critical CSS for above-the-fold content
- Defer non-critical CSS with `media="print"` and `onload`
- Minimize Render-Blocking Resources (RBR)

##### Content Delivery
- Minify HTML output
- Use Hugo's built-in minification
- Consider resource hints (`preload`, `prefetch`)

##### Hugo Implementation
```go
{{ $img := resources.Get "image.jpg" | images.Resize "800x" }}
<img src="{{ $img.RelPermalink }}" 
     width="{{ $img.Width }}" 
     height="{{ $img.Height }}" 
     loading="lazy"
     alt="Description">
```

#### Key Files to Modify
- `layouts/index.html` - Image attributes and lazy loading
- `config.yaml` (or `config.toml`) - Hugo minification settings
- `assets/css/main.css` - Critical CSS extraction
- `layouts/partials/head.html` - Resource hints

---

### 3. SEO Requirements (SEO-01, SEO-02, SEO-03)

#### Requirements
- **SEO-01**: Each page has appropriate title and meta description
- **SEO-02**: Site generates XML sitemap automatically
- **SEO-03**: Blog posts have canonical URLs

#### Implementation Approach

##### Page Metadata
- Set page-level `title` and `description` in frontmatter
- Generate `og:title`, `og:description`, `og:image` for social sharing
- Add `article:published_time` for blog posts

##### Sitemap Generation
- Use Hugo's built-in sitemap template
- Configure sitemap frequency and priority
- Exclude non-content pages (if needed)

##### Canonical URLs
- Add `<link rel="canonical">` header
- Use `.Permalink` for self-referencing canonical
- Handle section pages and individual pages

##### Hugo Implementation
```yaml
# Frontmatter example
---
title: "My Blog Post"
description: "A brief summary of the post content"
---

# Template example
<link rel="canonical" href="{{ .Permalink }}">
```

#### Key Files to Modify
- `layouts/_default/list.html` - Section page metadata
- `layouts/_default/single.html` - Article metadata
- `layouts/partials/head.html` - Meta tags and canonical
- `config.yaml` - Sitemap configuration

---

## Recommended Tech Stack (No Changes Required)

| Feature | Current | Required | Notes |
|---------|---------|----------|-------|
| Image Processing | Manual | Hugo Pipes | Built-in, no npm install |
| Minification | Manual | Hugo Minify | Built-in `.Minify` function |
| Sitemap | Manual | Hugo Sitemap | Built-in template |
| Lazy Loading | Manual | Native | HTML5 `loading="lazy"` |

**Conclusion:** All required features are available in Hugo Extended without additional dependencies.

---

## Common Pitfalls to Avoid

1. **Image Resize Overuse** - Only resize images when actually needed
2. **Over-Minification** - Don't minify CSS/JS if not using CDNs
3. **Duplicate Meta Tags** - Avoid multiple title/description tags
4. **Inconsistent Canonicals** - Use consistent URL patterns

---

## Research Deliverables

1. **Accessibility Patterns** (`research/03-accessibility.md`)
   - ARIA labeling patterns for Hugo
   - Keyboard navigation patterns
   - Focus indicator CSS

2. **Performance Patterns** (`research/03-performance.md`)
   - Image optimization with Hugo Pipes
   - Lazy loading implementation
   - Critical CSS extraction

3. **SEO Patterns** (`research/03-seo.md`)
   - Meta tag patterns
   - Sitemap configuration
   - Canonical URL setup

---

## Next Steps

1. Complete research for each area
2. Create implementation plans
3. Estimate effort for each feature
4. Prioritize features within budget

---

## References

- [Hugo Documentation](https://gohugo.io/)
- [Hugo Pipes](https://gohugo.io/hugo-pipes/)
- [Hugo Sitemap](https://gohugo.io/templates/xml/#sitemap-xml)
- [Hugo Minification](https://gohugo.io/modules/configuration/#minify)
