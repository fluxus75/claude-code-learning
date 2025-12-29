# Build responsive web layouts

**Category:** Coding  
**Products:** Claude apps, Claude Code  
**Date:** October 10, 2025  
**Reading time:** 5 min

---

## Overview

Generate responsive designs that work across all devices, without the trial and error.

---

## The Challenge with Responsive Design

Responsive layouts often behave unpredictably across viewport sizes. A three-column card grid that displays perfectly on desktop suddenly overlaps on tablets. Navigation becomes unreadable on mobile devices. Spacing collapses in unexpected ways.

The challenge isn't just making layouts work across different screen sizes. Predicting how flexbox, CSS Grid, and media queries interact across varying viewport widths requires extensive testing and debugging.

---

## How developers typically build responsive layouts

Most responsive design workflows rely on manual media query authoring, extensive device testing, and iterative refinement.

### Write media queries manually

You typically start with base styles, then add breakpoints at common device widths: 768px for tablets, 1024px for desktops, and various mobile widths. Each breakpoint requires separate CSS rules:
```css
.container {
  width: 100%;
  padding: 1rem;
}

@media (min-width: 768px) {
  .container {
    padding: 2rem;
  }
}

@media (min-width: 1024px) {
  .container {
    max-width: 1200px;
    margin: auto;
  }
}
```

This approach gives you precise control over layout behavior at specific viewport widths. However, choosing the right breakpoints requires knowledge of common device dimensions and understanding how content reflows at different sizes.

### Test across physical devices and simulators

After implementing media queries, developers open browser dev tools and cycle through preset device profiles. The process becomes: write styles → test on mobile → test on tablet → test on desktop → discover issues → refine → repeat.

Browser simulators provide a useful approximation but don't perfectly replicate actual device behavior like scrolling performance, touch interactions, or rendering differences.

Device testing catches many real-world rendering issues, but the process is time-consuming. Testing every layout change across multiple device sizes creates friction in the development workflow.

### Use framework-specific responsive utilities

Modern CSS frameworks like Bootstrap and Tailwind provide responsive class systems that abstract away manual media query writing:
```html
<div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
  <div class="card">...</div>
  <div class="card">...</div>
  <div class="card">...</div>
</div>
```

Framework utilities speed up development by providing consistent breakpoint conventions and pre-tested responsive patterns.

Frameworks also abstract away the underlying CSS, which can make debugging layout issues more difficult when things don't behave as expected.

### Debug in browser responsive mode

When layouts break, you open browser dev tools, switch to responsive design mode, and manually drag the viewport width to find the breaking point. Then you write or adjust CSS, test again, and iterate.

Browser dev tools are essential for responsive debugging, but finding the root cause of layout issues often requires trial and error.

This debugging process is iterative and can be tedious. Each fix requires re-testing across multiple viewport widths and device types.

---

## Generate and refine responsive layouts with Claude

You can integrate AI into your responsive design workflow for immediate layout generation and systematic refinement.

Two approaches:

**Claude.ai:** Browser-based interface where you paste layout requirements and receive complete responsive HTML/CSS code. No installation required—access from any browser.

**Claude Code:** Command-line tool that analyzes existing stylesheets across your codebase, identifies viewport-specific issues, and generates fixes. Install locally to work with your existing projects.

---

## Start with Claude.ai

Before spending hours hand-coding media queries or restructuring layouts, you can validate whether a layout approach will work responsively.

### Generate responsive foundations quickly

The Claude.ai web interface lets you describe layout requirements and receive working code with proper responsive patterns.

Common layout generation requests:

- "Create a three-column card layout that becomes single-column on mobile"
- "Build a navigation that collapses to hamburger menu under 768px"
- "Generate a dashboard with responsive sidebar that hides on tablets"

These requests provide working examples that demonstrate responsive techniques you can adapt to your project.

**Example request:**

"Create a product landing page with fixed header, hero section, three feature cards, and footer. Cards should be three columns on desktop, two on tablet, one on mobile. Header should be fixed with navigation that collapses to hamburger on mobile."

Claude.ai returns semantic HTML5 with responsive CSS that handles multiple viewport sizes. The generated code includes:
```html
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    .header {
      position: fixed;
      top: 0;
      width: 100%;
      background: #fff;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
      z-index: 100;
    }
    
    .feature-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 2rem;
      padding: 2rem 1rem;
    }
    
    /* Tablet and up: 2 columns */
    @media (min-width: 768px) {
      .feature-grid {
        grid-template-columns: repeat(2, 1fr);
        padding: 3rem 2rem;
      }
    }
    
    /* Desktop: 3 columns */
    @media (min-width: 1024px) {
      .feature-grid {
        grid-template-columns: repeat(3, 1fr);
        padding: 4rem 2rem;
      }
    }
  </style>
</head>
```

### Understand responsive design decisions

Beyond code generation, you can ask Claude.ai to explain why specific approaches work for responsive layouts.

**Try:**

"Why use flexbox with flex-wrap instead of CSS Grid for this navigation?"

Claude.ai breaks down trade-offs between different layout methods, explaining browser support considerations, performance implications, and when to use each approach.

---

## Scale up with Claude Code for existing codebases

When responsive issues span multiple stylesheets or affect an entire application, Claude Code acts as a systematic refactoring tool.

**Installation:**
```bash
npm install -g @anthropic-ai/claude-code
```

**Launch in your project:**
```bash
claude
```

### Refactor layouts systematically

Consider a product dashboard that breaks on tablet viewports. Navigation overlaps content, cards don't resize properly, and spacing becomes inconsistent.

Using Claude Code, you can describe the issue and it will:

### Audit existing layouts

Claude Code scans layout.css to identify fixed-width styles and layout patterns that cause overflow issues on smaller viewports.

### Implement targeted fixes

It then updates the CSS by replacing fixed widths with responsive alternatives (max-width, flex basis, grid auto-fit) and adds appropriate media queries.

### Verify the fixes work

The code then tests the updated styles at viewport sizes 320px and 512px to confirm there's no horizontal overflow or layout collapse.

### Test across viewport ranges

Finally, Claude Code generates a comprehensive Playwright test suite that validates responsive behavior across breakpoints, ensuring future changes don't reintroduce layout regressions.

---

## Get started

**Quick prototyping:** Visit Claude.ai to generate responsive layouts and learn design patterns without any setup. Describe your layout requirements and receive working, responsive code immediately.

**Codebase refactoring:** When responsive issues span multiple stylesheets or affect your entire application, install Claude Code to systematically fix existing styles:
```bash
npm install -g @anthropic-ai/claude-code
```

Once installed, describe the layout issues you're facing and Claude Code scans your stylesheets, identifies problems, generates fixes, and verifies them with automated tests.

Stop guessing at breakpoints and testing layouts manually across dozens of devices. Whether you're building prototypes or fixing responsive regressions, let Claude handle the systematic testing and refinement.

---

## FAQ

**How do I know if my responsive layout is working correctly?**

Test at actual breakpoints rather than arbitrary viewport widths. Identify critical breakpoints where your content breaks (usually around 320px, 768px, and 1024px) and verify the layout adapts smoothly. Generate test cases that validate layout behavior at multiple viewport sizes.

**Should I use media queries or framework utilities?**

Both approaches work. Media queries give maximum control but require more code. Framework utilities are faster for prototyping but abstract away the underlying CSS. Many projects combine both—use framework utilities for common patterns and media queries for custom behavior.

**What viewport sizes should I test?**

At minimum: 320px (mobile), 768px (tablet), and 1024px (desktop). However, test at the actual breakpoints where your content breaks rather than arbitrary preset sizes. Real users view your site at many different viewport widths.

**How do I handle images in responsive layouts?**

Use max-width: 100% to prevent overflow, add height: auto to maintain aspect ratios, and consider using multiple image sizes with srcset for different viewport widths. Consider loading lower-resolution images on mobile and higher resolution on desktop to optimize performance.