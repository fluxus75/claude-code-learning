---
name: responsive-design
description: Expert guidance for building responsive web layouts that work seamlessly across mobile, tablet, and desktop devices
license: MIT
version: 1.0.0
author: Claude Code
tags: [css, responsive, mobile-first, flexbox, grid, layout]
---

# Responsive Design Skill

This skill provides comprehensive guidance for creating responsive web layouts that adapt gracefully to any screen size, following modern best practices and accessibility standards.

## When to Activate

This skill should be activated when:

- Building new page layouts or component structures
- Working with mobile, tablet, or desktop-specific designs
- Implementing navigation systems that need to adapt across devices
- Creating image galleries or media-heavy content
- Optimizing existing layouts for multiple screen sizes
- Debugging layout issues on specific devices or breakpoints
- Implementing touch-friendly interfaces
- Working with CSS Grid or Flexbox layouts
- Creating responsive typography systems
- Building progressive web applications (PWAs)

## Core Principles

### 1. Mobile-First Approach

Start with mobile designs and progressively enhance for larger screens. This ensures:
- Better performance on mobile devices (no unnecessary CSS downloads)
- Forced prioritization of essential content
- Simpler baseline styling that's enhanced, not overridden

**Pattern:**
```css
/* Base mobile styles */
.container {
  padding: 1rem;
}

/* Tablet enhancement */
@media (min-width: 768px) {
  .container {
    padding: 2rem;
  }
}

/* Desktop enhancement */
@media (min-width: 1024px) {
  .container {
    padding: 3rem;
  }
}
```

### 2. Fluid Typography

Use modern CSS functions to create typography that scales smoothly:

```css
/* Using clamp() for fluid sizing */
h1 {
  font-size: clamp(1.75rem, 4vw + 1rem, 3.5rem);
}

p {
  font-size: clamp(1rem, 0.5vw + 0.875rem, 1.125rem);
  line-height: 1.6;
}
```

### 3. Flexible Grids

Prefer CSS Grid and Flexbox over fixed-width layouts:

**CSS Grid for 2D layouts:**
```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}
```

**Flexbox for 1D layouts:**
```css
.flex-container {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.flex-item {
  flex: 1 1 300px; /* grow | shrink | basis */
}
```

### 4. Responsive Images

Serve appropriate image sizes for each device:

```html
<!-- Using srcset for resolution switching -->
<img
  src="image-800.jpg"
  srcset="image-400.jpg 400w,
          image-800.jpg 800w,
          image-1200.jpg 1200w"
  sizes="(max-width: 768px) 100vw,
         (max-width: 1024px) 50vw,
         33vw"
  alt="Descriptive text"
>

<!-- Using picture for art direction -->
<picture>
  <source media="(min-width: 1024px)" srcset="desktop.jpg">
  <source media="(min-width: 768px)" srcset="tablet.jpg">
  <img src="mobile.jpg" alt="Descriptive text">
</picture>
```

### 5. Touch-Friendly Targets

Ensure interactive elements are large enough for touch:

```css
/* Minimum 44x44px touch targets (WCAG AAA) */
button, a, input[type="checkbox"] {
  min-height: 44px;
  min-width: 44px;
  /* Or use padding to achieve size */
}

/* Add spacing between touch targets */
.touch-menu a {
  display: block;
  padding: 0.75rem 1rem;
  margin: 0.25rem 0;
}
```

### 6. Progressive Enhancement

Build core functionality first, then enhance:

1. **Baseline**: Works without JavaScript
2. **Enhanced**: Add JavaScript for improved UX
3. **Optimized**: Use modern features with fallbacks

```css
/* Fallback layout */
.cards {
  display: block;
}

.cards > * {
  margin-bottom: 1rem;
}

/* Enhanced with Grid support */
@supports (display: grid) {
  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1.5rem;
  }

  .cards > * {
    margin-bottom: 0;
  }
}
```

## Breakpoint Strategy

### Standard Breakpoints

```css
/* Mobile: 320px - 767px (base styles, no media query needed) */

/* Tablet: 768px - 1023px */
@media (min-width: 768px) {
  /* Tablet styles */
}

/* Desktop: 1024px - 1439px */
@media (min-width: 1024px) {
  /* Desktop styles */
}

/* Large Desktop: 1440px+ */
@media (min-width: 1440px) {
  /* Large screen styles */
}
```

### Content-Based Breakpoints

Don't rely solely on device-based breakpoints. Add breakpoints where your content needs them:

```css
/* Break when content feels cramped */
@media (min-width: 45em) { /* ~720px at 16px base */ }

/* Break when line length becomes uncomfortable */
@media (min-width: 60em) { /* ~960px at 16px base */ }
```

### Common Media Query Patterns

```css
/* Orientation */
@media (orientation: landscape) { }

/* Hover capability (desktop vs touch) */
@media (hover: hover) {
  a:hover { text-decoration: underline; }
}

/* Reduced motion preference */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}

/* Dark mode */
@media (prefers-color-scheme: dark) { }

/* High resolution displays */
@media (-webkit-min-device-pixel-ratio: 2),
       (min-resolution: 192dpi) { }
```

## Common Patterns

### Container Query Pattern (Modern)

```css
.card-container {
  container-type: inline-size;
  container-name: card;
}

.card-content {
  display: block;
}

/* Change layout based on container width, not viewport */
@container card (min-width: 400px) {
  .card-content {
    display: flex;
    gap: 1rem;
  }
}
```

### Responsive Spacing

```css
:root {
  --space-xs: clamp(0.5rem, 2vw, 0.75rem);
  --space-sm: clamp(0.75rem, 3vw, 1rem);
  --space-md: clamp(1rem, 4vw, 1.5rem);
  --space-lg: clamp(1.5rem, 5vw, 2.5rem);
  --space-xl: clamp(2rem, 8vw, 4rem);
}

.section {
  padding: var(--space-md);
  margin-bottom: var(--space-lg);
}
```

### Responsive Navigation

```css
/* Mobile: Stack vertically */
.nav {
  display: flex;
  flex-direction: column;
}

/* Desktop: Horizontal layout */
@media (min-width: 768px) {
  .nav {
    flex-direction: row;
    gap: 2rem;
  }
}
```

### Responsive Grid

```css
/* Auto-responsive grid without media queries */
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(250px, 100%), 1fr));
  gap: 1.5rem;
}
```

## Anti-Patterns to Avoid

### 1. Fixed Pixel Widths

```css
/* BAD: Fixed width breaks on small screens */
.container {
  width: 1200px;
}

/* GOOD: Flexible with constraints */
.container {
  width: min(1200px, 100% - 2rem);
  margin-inline: auto;
}
```

### 2. Desktop-First Approach

```css
/* BAD: Desktop-first (mobile has to override everything) */
.element {
  display: flex;
  padding: 3rem;
}

@media (max-width: 768px) {
  .element {
    display: block;
    padding: 1rem;
  }
}

/* GOOD: Mobile-first (progressive enhancement) */
.element {
  display: block;
  padding: 1rem;
}

@media (min-width: 768px) {
  .element {
    display: flex;
    padding: 3rem;
  }
}
```

### 3. Breakpoint Overload

```css
/* BAD: Too many arbitrary breakpoints */
@media (min-width: 480px) { }
@media (min-width: 600px) { }
@media (min-width: 768px) { }
@media (min-width: 900px) { }
@media (min-width: 1024px) { }
@media (min-width: 1200px) { }

/* GOOD: Fewer, meaningful breakpoints */
@media (min-width: 768px) { }  /* Tablet */
@media (min-width: 1024px) { } /* Desktop */
```

## Quality Checklist

Before considering a responsive design complete, verify:

### Visual Testing
- [ ] Layout works at 320px (small mobile)
- [ ] Layout works at 375px (iPhone)
- [ ] Layout works at 768px (tablet portrait)
- [ ] Layout works at 1024px (tablet landscape/small desktop)
- [ ] Layout works at 1440px+ (large desktop)
- [ ] No horizontal scrollbars appear unexpectedly
- [ ] Images scale appropriately without distortion
- [ ] Typography is readable at all sizes (min 16px for body)
- [ ] Touch targets are minimum 44x44px on mobile
- [ ] Sufficient spacing between interactive elements

### Functionality Testing
- [ ] Navigation is accessible on all screen sizes
- [ ] Forms are usable on mobile (proper input types, adequate spacing)
- [ ] Tables are readable (responsive table pattern or horizontal scroll)
- [ ] Modals/dialogs work well on mobile
- [ ] No content is hidden or inaccessible at any breakpoint
- [ ] Touch gestures work (swipe, pinch, tap)
- [ ] Hover states have touch equivalents where needed

### Performance
- [ ] Appropriate image sizes served to each device
- [ ] No unnecessarily large assets loaded on mobile
- [ ] Critical CSS loaded first
- [ ] Page is usable before JavaScript loads
- [ ] Smooth scrolling and animations (60fps)
- [ ] No layout shift (CLS < 0.1)

### Accessibility
- [ ] Zoom to 200% without horizontal scroll
- [ ] Focus indicators visible on all interactive elements
- [ ] Proper heading hierarchy maintained across breakpoints
- [ ] ARIA labels updated if visual layout changes semantics
- [ ] Screen reader testing at different viewport sizes
- [ ] Keyboard navigation works on all layouts
- [ ] Respects prefers-reduced-motion
- [ ] Color contrast meets WCAG AA (4.5:1 for text)

### Code Quality
- [ ] Mobile-first media queries used
- [ ] Minimal breakpoint count (3-5 max)
- [ ] No hardcoded pixel values for layout
- [ ] CSS is organized and maintainable
- [ ] No !important flags (or very minimal, justified use)
- [ ] Semantic HTML elements used
- [ ] No inline styles (except dynamically generated)

## Reference Files

For detailed guidance on specific topics, refer to:

- **breakpoints.md**: Deep dive into breakpoint strategies and when to use them
- **css-grid.md**: Comprehensive CSS Grid patterns and best practices
- **flexbox.md**: Flexbox patterns and when to use flex vs grid
- **mobile-first.md**: Mobile-first design philosophy and implementation
- **responsive-images.md**: Image optimization techniques and responsive image patterns
- **touch-interactions.md**: Touch-friendly UI patterns and gesture handling

## Examples

Practical, working examples are available in the `examples/` directory:

- **navigation/**: Responsive navigation patterns (hamburger menu, mega menu, etc.)
- **layouts/**: Common responsive layouts (holy grail, sidebar, card grid, etc.)
- **components/**: Responsive component examples (cards, forms, tables, etc.)

## Best Practices Summary

1. **Start mobile-first**: Write base styles for mobile, enhance for desktop
2. **Use relative units**: Prefer rem, em, %, vw/vh over px
3. **Flexible layouts**: CSS Grid and Flexbox over floats
4. **Responsive images**: Use srcset and picture element
5. **Touch-friendly**: 44px minimum touch targets
6. **Test early, test often**: Check responsive behavior continuously
7. **Performance matters**: Optimize for mobile networks
8. **Accessibility first**: Responsive design includes all users
9. **Progressive enhancement**: Core functionality works everywhere
10. **Keep it simple**: Fewer breakpoints, cleaner code
