---
name: ckm:design-system
description: Design token architecture, component specifications, CSS variable systems, spacing/typography scales, design-to-code handoff, Tailwind theme configuration, and strategic HTML presentation/slide generation with Chart.js.
argument-hint: "[tokens|slides|components] [args]"
license: MIT
metadata:
  author: claudekit
  version: "1.0.0"
---

# Design System

Token architecture, component specs, and presentation generation.

## When to Use

- Design token creation and CSS variable systems
- Component state definitions and specifications
- Spacing and typography scales
- Design-to-code handoff processes
- Tailwind theme configuration
- Presentation/slide generation with design tokens

## Token Architecture

Three-layer token structure:

```
Primitive (raw values)  →  Semantic (purpose aliases)  →  Component (component-specific)
#2563EB                     --color-primary               --button-bg
16px                        --spacing-base                --card-padding
Inter                       --font-body                   --input-font
```

This hierarchy enables theme switching and maintains consistency across implementations.

## Critical Rule

**ALL slides MUST:**
- Import `assets/design-tokens.css` — single source of truth
- Use `var()` CSS variables exclusively — no hardcoded values

## Slide Generation

A contextual decision engine uses BM25 search across multiple CSVs (strategies, layouts, typography, colors, backgrounds, charts) to recommend slide designs based on emotional arcs and positioning within decks.

### Slide Search

```bash
python3 scripts/search-slides.py "<topic> <goal>" --domain strategy
python3 scripts/search-slides.py "<layout need>" --domain layout
python3 scripts/search-slides.py "<brand keywords>" --domain color
```

### Token Validation

```bash
python3 scripts/validate-tokens.py assets/design-tokens.css
python3 scripts/check-slide-tokens.py path/to/slide.html
```

### Token Generation

```bash
python3 scripts/generate-tokens.py --input brand.json --output assets/design-tokens.css
```

### Background Fetch

```bash
python3 scripts/fetch-backgrounds.py --query "abstract gradient" --count 5
```

## Design Token Structure

```css
/* assets/design-tokens.css */

/* Primitives */
:root {
  /* Colors */
  --primitive-blue-500: #3b82f6;
  --primitive-gray-900: #111827;

  /* Spacing */
  --primitive-space-4: 1rem;
  --primitive-space-8: 2rem;

  /* Typography */
  --primitive-font-sans: 'Inter', sans-serif;
  --primitive-text-base: 1rem;
}

/* Semantic tokens */
:root {
  --color-primary: var(--primitive-blue-500);
  --color-surface: #ffffff;
  --color-on-surface: var(--primitive-gray-900);

  --space-component: var(--primitive-space-4);
  --space-section: var(--primitive-space-8);

  --font-body: var(--primitive-font-sans);
  --text-body: var(--primitive-text-base);
}

/* Component tokens */
:root {
  --button-bg: var(--color-primary);
  --card-padding: var(--space-component);
  --input-font: var(--font-body);
}
```

## Slide Layout Patterns

| Pattern | Use Case | Emotional Arc |
|---------|----------|---------------|
| Hero Full-Bleed | Opening, impact | High energy |
| Two-Column Text+Visual | Explanation | Neutral/informative |
| Data Grid | Metrics, stats | Authority |
| Quote Pull | Testimonial | Trust |
| Timeline | Process, history | Progressive |
| Comparison Table | Before/after | Persuasion |

## Chart.js Integration

Supported chart types for slides:

| Chart | Best For |
|-------|----------|
| Line | Trends over time |
| Bar | Category comparison |
| Doughnut | Proportions (≤5 segments) |
| Radar | Multi-attribute comparison |
| Scatter | Correlation |

All chart colors must reference design tokens:
```javascript
backgroundColor: 'var(--color-primary)',
borderColor: 'var(--color-primary)',
```

## Animation Library

Apply via CSS classes on slide elements:

```html
<div class="animate-fade-in">...</div>
<div class="animate-slide-up" style="--delay: 200ms">...</div>
<div class="animate-scale-in" style="--delay: 400ms">...</div>
```

## Tailwind Theme Configuration

```javascript
// tailwind.config.js
export default {
  theme: {
    extend: {
      colors: {
        primary: 'var(--color-primary)',
        surface: 'var(--color-surface)',
        'on-surface': 'var(--color-on-surface)',
      },
      fontFamily: {
        body: 'var(--font-body)',
        heading: 'var(--font-heading)',
      },
      spacing: {
        component: 'var(--space-component)',
        section: 'var(--space-section)',
      },
    },
  },
}
```

## References

| Topic | File |
|-------|------|
| Token Spec | `references/token-architecture.md` |
| Component States | `references/component-states.md` |
| Spacing Scale | `references/spacing-scale.md` |
| Typography Scale | `references/typography-scale.md` |
| Slide Templates | `templates/` |

## Scripts

| Script | Purpose |
|--------|---------|
| `scripts/generate-tokens.py` | Generate tokens from JSON config |
| `scripts/validate-tokens.py` | Validate CSS variable usage |
| `scripts/search-slides.py` | BM25 search for slide strategies/layouts |
| `scripts/fetch-backgrounds.py` | Fetch background images (Pexels/Unsplash) |
| `scripts/check-slide-tokens.py` | Check slide token compliance |

## Integration

**Depends on:** brand skill (source of truth for colors, typography, voice)
**Used by:** ui-styling, design, slides skills
**Source of truth file:** `assets/design-tokens.css`
