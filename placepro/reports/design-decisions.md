# PlacePro — Design Decisions & UI/UX Rationale

---

## 1. Aesthetic Direction

**Chosen Theme:** Editorial / Luxury Minimal

The placement space is typically dominated by generic blue-and-white corporate websites. PlacePro deliberately breaks from this with:

- A warm cream (`#f5f0e8`) base instead of cold white
- Gold (`#c8922a`) as the accent — signifying achievement and aspiration
- Ink black (`#0d0d0d`) for authority and contrast
- Playfair Display for headlines — a serif with editorial weight that conveys credibility

**Goal:** Make students feel they are using a premium career platform, not a generic college portal.

---

## 2. Typography Pairing

| Font | Weight | Role |
|---|---|---|
| Playfair Display | 900 | Section titles, hero H1, stat numbers |
| Playfair Display | 700 | Card titles, step titles |
| DM Sans | 600 | Navigation, CTAs, labels |
| DM Sans | 400–300 | Body text, descriptions |

**Rationale:** Playfair's high contrast strokes create visual drama for large headlines. DM Sans's geometric clarity ensures body text is readable at small sizes. Together they balance elegance with utility.

---

## 3. Color System

```
--ink        #0d0d0d   Deep black — authority, text
--cream      #f5f0e8   Warm white — welcoming, premium background
--gold       #c8922a   Primary accent — achievement, CTA borders
--gold-light #e8b84b   Hover states, gradient fills
--mist       #e8e4dc   Subtle section alternation without stark contrast
```

**Why gold over blue?** Blue is overused in ed-tech. Gold signals career success, financial achievement, and aspiration — perfectly aligned with the placement context.

---

## 4. Layout Decisions

### Hero — Two Column Grid
Split layout places narrative on the left and a visual "result" (animated offer card) on the right. This mirrors the user's aspiration: you read the pitch, you see the outcome.

### Dark Process Section
Breaking from the light background pattern signals a shift in content weight. The dark section creates visual breathing room and draws attention to the 6-step process as a premium feature.

### Sticky Tips Panel
The skill bar chart sticks to the viewport while the tips list scrolls. This creates a layered reading experience — the chart acts as a persistent data reference while you absorb each tip.

### Horizontal Company Carousel
Avoids overwhelming the page with a grid of logos. The scroll gesture creates interaction and implies "there are many more" — driving curiosity.

---

## 5. Animation Philosophy

**Principle:** Animate with purpose, not decoration.

| Animation | Trigger | Purpose |
|---|---|---|
| Hero card float | Auto (CSS keyframe) | Draws immediate attention to the result card |
| Scroll reveal (sections) | IntersectionObserver | Prevents information overload; reveals progressively |
| Skill bar fill | On section enter | Gamifies skill data — feels alive, not static |
| Timeline slide-in | Scroll observe | Creates narrative momentum through phases |
| Hover lifts (cards) | Mouse enter | Confirms interactivity; feels tactile |
| FAQ max-height | Click | Smooth disclosure without layout shift |

**Performance note:** All animations are CSS-driven where possible. JS only handles class toggling and data-attribute reading. No heavy animation libraries.

---

## 6. Responsive Strategy

**Mobile-first in intent, desktop-first in implementation.**

Critical breakpoints:
- `1024px`: Collapse two-column hero; stack tips layout
- `768px`: Replace nav links with hamburger; single column grids

The mobile menu uses a full-screen overlay with large Playfair Display links — easy to tap, visually striking.

---

## 7. Accessibility Considerations

- All interactive elements have `:hover` and `:focus` states
- Hamburger button has `aria-label="Menu"`
- Color contrast ratios between gold (#c8922a) and ink (#0d0d0d) meet WCAG AA
- FAQ accordion uses visible chevron indicators
- Semantic HTML: `<nav>`, `<section>`, `<footer>`, `<h1>`–`<h3>` hierarchy maintained

---

## 8. Performance Choices

- **Zero JS frameworks** — No React, Vue, or jQuery. Vanilla JS keeps bundle size at ~2KB
- **Google Fonts** — Single `@import` with two families, two weights each
- **CSS custom properties** — Enables instant theming without JS
- **IntersectionObserver** — Modern, performant scroll detection vs scroll event listeners
- **No images** — All visuals are CSS/emoji-based, eliminating image load overhead

---

## 9. What Was Intentionally Avoided

| Avoided | Reason |
|---|---|
| Purple gradient backgrounds | Overused AI/SaaS cliché |
| Inter / Roboto fonts | Generic, unmemorable |
| Stock photo hero images | Inconsistent quality, adds load |
| Excessive micro-interactions | Distracting, no semantic value |
| Heavy animation libraries | Overkill for CSS-achievable effects |
| Bootstrap / Tailwind | Custom CSS gives full design control |
