# PlacePro — Project Report

**Project Name:** PlacePro — Placement Guidance Website  
**Version:** 1.0.0  
**Date:** March 2025  
**Team:** PlacePro Development Team  

---

## 1. Project Overview

PlacePro is a fully responsive, single-page placement guidance website built using HTML5, CSS3, and Vanilla JavaScript. It serves as a complete resource hub for students navigating campus and off-campus placement seasons.

The goal is to consolidate placement preparation — roadmaps, resources, tips, timelines, and FAQs — into one visually compelling, performant web experience without requiring any backend or build tools.

---

## 2. Objectives

- Provide a structured 6-step placement roadmap
- Offer free downloadable resources (templates, cheat sheets, Q&A banks)
- Present insider tips with visual skill-priority data
- Show a recruiter-facing company carousel
- Guide students through a 90-day preparation timeline
- Answer common questions via an interactive FAQ accordion
- Be fully responsive across mobile, tablet, and desktop

---

## 3. Technology Stack

| Layer | Technology | Reason |
|---|---|---|
| Markup | HTML5 | Semantic, accessible structure |
| Styling | CSS3 | Variables, Grid, Flexbox, animations |
| Interactivity | Vanilla JavaScript | Zero dependencies, fast load |
| Fonts | Google Fonts (Playfair Display, DM Sans) | Editorial, distinctive aesthetic |
| Hosting | GitHub Pages compatible | Static, no server required |

---

## 4. Architecture

The project follows a clean separation of concerns:

```
src/index.html      ← Structure only (no inline styles/scripts)
assets/css/         ← All CSS in one organized stylesheet
assets/js/          ← All JS in one module-style file
```

This ensures maintainability and easy onboarding for contributors.

---

## 5. Sections & Components

### 5.1 Navigation
- Fixed, translucent navbar with `backdrop-filter: blur`
- Underline hover animation on links
- Mobile hamburger menu with CSS transform animations

### 5.2 Hero
- Two-column grid layout (text + animated card)
- Floating offer card with `@keyframes float` animation
- Live placement statistics (94% rate, ₹18L avg., 500+ companies)

### 5.3 6-Step Blueprint (Process)
- Dark background section with gold-bordered cards
- Hover reveals gradient overlay
- Steps: Self Assessment → Resume → Skills → Mock Interviews → Research → Negotiate

### 5.4 Resources Grid
- 6 resource cards: DSA sheets, resume templates, Q&A bank, salary data, aptitude drills, roadmaps
- Hover lift + gold border + shadow

### 5.5 Pro Tips + Skill Bars
- Two-column layout: tips list (left) + sticky skill bar chart (right)
- Bars animate in via `IntersectionObserver` when scrolled into view
- Data: DSA (92%), Communication (85%), Projects (80%), System Design (74%)

### 5.6 Company Carousel
- Horizontally scrollable, snap-scroll company chips
- 10 companies: Google, Amazon, Microsoft, Flipkart, Swiggy, Razorpay, Zepto, Infosys, TCS, Meesho

### 5.7 90-Day Timeline
- Vertical timeline with animated entry (translateX + opacity)
- 5 phases: Foundation → Technical → Interview Prep → Company Focus → Final Sprint

### 5.8 FAQ Accordion
- 2-column grid of questions
- Smooth `max-height` transition for answer panels
- Click-to-toggle with auto-close on sibling open

### 5.9 CTA + Footer
- Dark CTA with gold radial orb backgrounds
- Footer with logo, copyright, and quick links

---

## 6. Responsive Design Breakpoints

| Breakpoint | Layout Changes |
|---|---|
| > 1024px | Full two-column hero, side-by-side tips |
| 768px – 1024px | Single-column hero, stacked tips, single-column FAQ |
| < 768px | Mobile menu (hamburger), single-column grids, compact padding |

---

## 7. JavaScript Features

| Feature | Implementation |
|---|---|
| Mobile Menu | Class toggle on hamburger click |
| Scroll Reveal | `IntersectionObserver` with 0.12 threshold |
| Skill Bar Animation | Data attribute `data-width` driven via JS on observe |
| FAQ Accordion | Click handler with sibling collapse |
| Navbar Shadow | Scroll event listener |

---

## 8. Design System

### Colors
| Variable | Value | Usage |
|---|---|---|
| `--ink` | `#0d0d0d` | Primary text, dark backgrounds |
| `--cream` | `#f5f0e8` | Page background |
| `--gold` | `#c8922a` | Accent, highlights |
| `--gold-light` | `#e8b84b` | Hover states, bar fills |
| `--mist` | `#e8e4dc` | Subtle section backgrounds |

### Typography
| Font | Usage |
|---|---|
| Playfair Display 900 | H1, H2, stats, card titles |
| DM Sans 300–600 | Body text, labels, nav links |

---

## 9. Future Enhancements

- [ ] Add a mock interview booking form with backend integration
- [ ] Include a searchable resource library
- [ ] Add a progress tracker for the 90-day plan
- [ ] Dark mode toggle
- [ ] Blog section with placement stories
- [ ] Company-specific interview pattern pages

---

## 10. Conclusion

PlacePro demonstrates how a well-structured, zero-dependency static website can deliver a premium user experience through thoughtful design, purposeful animations, and clean code architecture. It is ready for GitHub hosting and GitHub Pages deployment.
