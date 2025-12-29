---
name: frontend-design
description: Create distinctive, production-grade frontend interfaces with high design quality. Use this skill when the user asks to build web components, pages, or applications. Generates creative, polished code that avoids generic AI aesthetics.
license: MIT
---

# Frontend Design Skill

## Overview

This skill guides creation of distinctive, production-grade frontend interfaces that avoid generic "AI slop" aesthetics.

**CRITICAL PRINCIPLE:** Claude tends to converge toward generic outputs (Inter fonts, purple gradients, predictable layouts). This skill provides specific alternatives and creative direction to overcome distributional convergence.

## When This Skill Activates

- Building web pages, components, or applications
- Designing UI/UX
- Creating HTML/CSS/JavaScript
- Working with React, Vue, or other frontend frameworks

## Design Thinking Framework

Before coding, commit to a BOLD aesthetic direction:

### 1. Understand Context
- **Purpose**: What problem does this interface solve?
- **Audience**: Who uses it? (developers, executives, consumers)
- **Constraints**: Technical requirements, brand guidelines, accessibility

### 2. Choose Aesthetic Direction

Pick ONE clear direction and execute it fully:

**Minimalist/Refined:**
- Generous white space
- Subtle shadows and borders
- Elegant typography
- Restrained color palette
- Example: Apple, Stripe

**Maximalist/Expressive:**
- Rich colors and gradients
- Bold typography mixing
- Layered elements
- Playful animations
- Example: Spotify, Dribbble

**Editorial/Magazine:**
- Strong typography hierarchy
- Grid-breaking layouts
- High contrast
- Image-forward design
- Example: Medium, New York Times

**Brutalist/Raw:**
- Harsh contrasts
- Unconventional layouts
- Monospace fonts
- Minimal decoration
- Example: Craigslist (modern version)

**Other directions:**
Retro-futuristic, Organic/Natural, Art Deco, Industrial, Soft/Pastel, etc.

### 3. Differentiation Question

**What makes this interface UNFORGETTABLE?**
- Unique interaction pattern?
- Unexpected color combination?
- Bold typography choice?
- Innovative layout?

## Frontend Aesthetics Guidelines

### Typography

**AVOID AT ALL COSTS:**
- Inter, Roboto, Arial, Helvetica
- Open Sans, Lato, Montserrat
- Default system fonts

**RECOMMENDED ALTERNATIVES:**

**Code/Technical:**
```css
font-family: 'JetBrains Mono', 'Fira Code', 'Space Grotesk', monospace;
```

**Editorial/Elegant:**
```css
font-family: 'Playfair Display', 'Crimson Pro', 'Lora', serif;
```

**Modern/Technical:**
```css
font-family: 'IBM Plex Sans', 'Source Sans 3', 'Inter Display', sans-serif;
/* Note: Inter Display is OK as display font, but not for body */
```

**Distinctive:**
```css
font-family: 'Bricolage Grotesque', 'Newsreader', 'Cabinet Grotesk', sans-serif;
```

**Pairing Principle:**
- High contrast = interesting
- Display font + Monospace
- Serif + Geometric Sans
- Variable font across weights (100/200 vs 800/900, not 400 vs 600)
- Size jumps: 3x+ difference, not 1.5x

**Load from Google Fonts:**
```html
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;700&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
```

### Color & Theme

**AVOID:**
- Purple gradients on white (`#667eea` → `#764ba2`)
- Default blue (`#007bff`)
- Evenly distributed rainbow palettes
- Low contrast pastels

**RECOMMENDED PATTERNS:**

**Dominant + Accent:**
```css
:root {
  /* One dominant color */
  --primary: #1a1a2e;
  --primary-light: #2e2e4e;

  /* Sharp accent */
  --accent: #ff6b6b;

  /* Neutral */
  --bg: #f5f5f5;
  --text: #2d3436;
}
```

**Monochromatic Depth:**
```css
:root {
  --color-50: #fdf8f6;
  --color-100: #f2e8e5;
  --color-500: #c2410c;
  --color-900: #431407;
}
```

**Complementary Contrast:**
```css
:root {
  --warm: #d97757;  /* Orange */
  --cool: #4a5f7f;  /* Blue */
}
```

**Draw inspiration from:**
- IDE themes (Dracula, Nord, Solarized)
- Cultural aesthetics (Japanese wabi-sabi, Scandinavian minimalism)
- Nature (desert sunset, ocean depths, forest canopy)

### Motion & Animation

**Principle:** One well-orchestrated moment > scattered micro-interactions

**Page Load Animation (High Impact):**
```css
/* Staggered reveal */
.card {
  opacity: 0;
  transform: translateY(20px);
  animation: fadeInUp 0.6s ease-out forwards;
}

.card:nth-child(1) { animation-delay: 0.1s; }
.card:nth-child(2) { animation-delay: 0.2s; }
.card:nth-child(3) { animation-delay: 0.3s; }

@keyframes fadeInUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

**Hover States (Surprising):**
```css
.button {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.button:hover {
  transform: translateY(-2px) scale(1.02);
  box-shadow: 0 8px 16px rgba(0,0,0,0.2);
}
```

**Scroll-Triggered:**
- Use Intersection Observer API
- Animate as elements enter viewport
- Parallax effects for depth

**For React:**
Use Framer Motion library when available:
```jsx
import { motion } from 'framer-motion';

<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ delay: 0.2, duration: 0.6 }}
>
  Content
</motion.div>
```

### Backgrounds & Visual Details

**AVOID:**
- Solid white (`#ffffff`)
- Solid colors without depth

**RECOMMENDED:**

**Layered Gradients:**
```css
background:
  linear-gradient(135deg, rgba(255,107,107,0.1) 0%, rgba(74,95,127,0.1) 100%),
  linear-gradient(45deg, #f5f5f5 25%, transparent 25%);
```

**Subtle Noise Texture:**
```css
background: #fafafa url("data:image/svg+xml,%3Csvg...noise pattern...%3C/svg%3E");
```

**Geometric Patterns:**
```css
background-image:
  repeating-linear-gradient(45deg, transparent, transparent 10px, rgba(0,0,0,0.03) 10px, rgba(0,0,0,0.03) 20px);
```

**Mesh Gradients (Modern):**
```css
background: radial-gradient(at 20% 30%, #ff6b6b 0px, transparent 50%),
            radial-gradient(at 80% 70%, #4a5f7f 0px, transparent 50%),
            #f5f5f5;
```

### Spatial Composition

**AVOID:**
- Centered, symmetric layouts only
- Predictable grid structures

**RECOMMENDED:**
- **Asymmetry**: Intentional imbalance creates interest
- **Overlap**: Layer elements for depth
- **Diagonal Flow**: Guide eye movement
- **Grid-Breaking**: Let key elements escape the grid
- **Generous Negative Space** OR **Controlled Density** (pick one!)

## Quality Checklist

Before finishing, verify:

- [ ] **NO** Inter, Roboto, Arial fonts
- [ ] **NO** purple gradient (#667eea → #764ba2)
- [ ] **NO** default Bootstrap/Tailwind colors
- [ ] **YES** Distinctive font choice with clear rationale
- [ ] **YES** Cohesive color system (CSS variables)
- [ ] **YES** At least one animation (page load or interaction)
- [ ] **YES** Background has depth (not solid color)
- [ ] **YES** Unique characteristic (what makes it memorable?)

## Advanced: Matching Complexity to Vision

**Minimalist designs require:**
- Precise spacing (every pixel matters)
- Perfect typography (size, weight, line-height)
- Subtle shadows and borders
- Restraint (remove everything non-essential)

**Maximalist designs require:**
- Elaborate code (multiple animations, effects)
- Layered backgrounds
- Rich interactions
- Confident execution (go all-in!)

**Don't half-commit.** Either go minimal with precision or maximal with conviction.

## For More Details

See reference files for deep dives:
- Typography principles → `references/typography.md`
- Color theory → `references/color-theory.md`
- Animation patterns → `references/motion-design.md`
- Background techniques → `references/backgrounds.md`
- Responsive design → `references/responsive.md`
- What NOT to do → `references/anti-patterns.md`
