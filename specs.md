# Company Profile Web Template — Specification

## Project Overview

Build a modern, production-ready company profile website template using **placeholder/fictional data only**. No real company names, personal names, or identifying information. The design must feel intentional, refined, and professional — not generic.

---

## Rules (Non-Negotiable)

| Rule | Detail |
|---|---|
| No real data | All names, addresses, emails, phone numbers, team members, and company names must be fictional placeholders |
| No emoji in headings | Headings (`h1`–`h6`) must be text-only |
| No generic startup copywriting | Avoid phrases like "We empower teams", "Disrupting the industry", "World-class solutions", "Seamless experience" |
| No inconsistent spacing | Use a strict spacing scale (e.g. 4px base unit: 4, 8, 16, 24, 32, 48, 64, 96px) applied consistently |
| No over-animation | Animations must be purposeful. Max 1 entrance animation per section. No looping decorative animations. Duration ≤ 400ms for UI feedback, ≤ 800ms for page transitions |
| No skipping interaction states | All interactive elements must have `:hover`, `:focus`, `:active`, and `:disabled` states |

---

## Tech Stack

- **Framework**: Vanilla HTML + CSS + JS (single `index.html`) — no build tools required
- **Fonts**: Load from Google Fonts (2 fonts max — 1 display, 1 body)
- **Icons**: Inline SVG only — no external icon libraries
- **Animation**: CSS transitions/keyframes + IntersectionObserver for scroll reveals
- **No dependencies**: No jQuery, Bootstrap, Tailwind CDN, or JS frameworks

---

## Aesthetic Direction

**Tone**: Editorial / Refined Industrial  
**Theme**: Dark base (`#0D0D0D`) with warm off-white text (`#F0EDE8`) and a single sharp accent (`#C8A96E` — muted gold)  
**Typography**:
- Display: `Playfair Display` (headings) — elegant, editorial weight
- Body: `DM Sans` (body, UI) — modern, legible

**Layout**: Asymmetric sections. Full-bleed hero. Grid-breaking pull quotes. Generous vertical rhythm. Thin horizontal rules as section dividers.

**Motion philosophy**: Reveal, don't decorate. Content fades + slides up on scroll entry (once only). Hover states use subtle color shifts and underline animations, not scale transforms.

---

## Site Structure

### 1. Navigation (Sticky)
- Logo (text-based, fictional company name)
- Nav links: About, Services, Work, Team, Contact
- CTA button: "Get in Touch"
- Mobile: hamburger menu with slide-in drawer
- States: default, scrolled (adds background), mobile open

### 2. Hero Section
- Large headline (2–3 lines, display font)
- Subtext paragraph (2–3 sentences, specific to the fictional company's domain — e.g. architecture, consulting, manufacturing)
- Two CTAs: Primary button + Ghost/outline button
- Background: Full-bleed dark with subtle noise texture overlay
- Scroll indicator (animated chevron or line)

### 3. About Section
- Section label (small caps, muted)
- Headline + body copy (3–4 sentences, specific and grounded, no buzzwords)
- Stats row: 3 numbers with labels (e.g. "14 Years", "200+ Projects", "18 Countries")
- No stock photo placeholders — use abstract geometric SVG shape as visual element

### 4. Services Section
- Section label + headline
- 3–4 service cards in a grid
- Each card: icon (inline SVG), service name, 2-sentence description
- Card hover: border accent reveals, background shifts slightly
- Services must match a believable fictional business domain

### 5. Selected Work / Portfolio
- 3 project items in alternating layout (image left / right)
- Image: CSS-generated placeholder (gradient block with aspect ratio preserved)
- Project name, category tag, 1-sentence description
- "View Project" link with arrow
- Tags: no emoji, use text labels only

### 6. Team Section
- Section label + headline
- 4 team members in a grid
- Each member: avatar placeholder (initials in circle), name, title, 1-line bio
- No social links (keep it clean)

### 7. Testimonials / Clients
- 2–3 testimonial quotes
- Quote: max 2 sentences, specific (not vague praise)
- Attribution: fictional full name, fictional company, fictional role
- Layout: large pull-quote style, left-border accent

### 8. Contact Section
- Headline (direct, not "Let's Connect!")
- Short paragraph
- Contact form: Name, Email, Subject (select), Message, Submit button
- All form fields: `:focus`, `:hover`, `:invalid`, `:disabled` states styled
- Sidebar: fictional address, phone, email (all placeholder format)

### 9. Footer
- Logo (text)
- Nav columns: Company, Services, Legal
- Copyright line: `© 2025 [Fictional Co.] All rights reserved.`
- No social media icons

---

## Spacing Scale

```
--space-1:  4px
--space-2:  8px
--space-3:  16px
--space-4:  24px
--space-5:  32px
--space-6:  48px
--space-7:  64px
--space-8:  96px
--space-9:  128px
```

All padding, margin, and gap values **must** use these variables only.

---

## Color Tokens

```css
--color-bg:         #0D0D0D;
--color-bg-raised:  #161616;
--color-bg-subtle:  #1E1E1E;
--color-border:     #2A2A2A;
--color-text:       #F0EDE8;
--color-text-muted: #8A8680;
--color-accent:     #C8A96E;
--color-accent-dim: rgba(200, 169, 110, 0.15);
```

---

## Animation Specification

### Scroll Reveal (IntersectionObserver)
- Trigger: element enters viewport (threshold: 0.15)
- Effect: `opacity: 0 → 1` + `translateY(24px → 0)`
- Duration: `600ms`
- Easing: `cubic-bezier(0.16, 1, 0.3, 1)`
- Stagger: sequential children delay by `80ms`
- Fire **once only** — no re-trigger on scroll out

### Hover States
- Links: underline slides in from left (`transform: scaleX`)
- Buttons: background lightens, no scale
- Cards: `border-color` shifts to accent, background shifts to `--color-bg-raised`
- Duration: `200ms ease`

### Page Load
- Navigation fades in: `400ms`
- Hero headline: staggered word/line reveal, `600ms` total
- No loading spinners, no splash screens

### Prohibited Animations
- No `scale()` transforms on hover (except CTA button: max `scale(1.02)`)
- No infinite looping animations
- No parallax scrolling
- No cursor-following effects
- No particle systems

---

## Interaction States Checklist

Every interactive element must implement:

- [ ] `:hover` — visual feedback
- [ ] `:focus-visible` — clear focus ring (2px solid `--color-accent`, 2px offset)
- [ ] `:active` — pressed state (slightly darker)
- [ ] `:disabled` — reduced opacity (0.4), `cursor: not-allowed`
- [ ] Form `:invalid` after first interaction — red border + error message
- [ ] Nav link `aria-current="page"` styling

---

## Accessibility Requirements

- Semantic HTML: `<header>`, `<main>`, `<section>`, `<footer>`, `<nav>`, `<article>`
- All images/SVGs have `alt` or `aria-hidden="true"` if decorative
- Color contrast: text on background ≥ 4.5:1
- Focus trap in mobile nav drawer
- `prefers-reduced-motion` media query: disable all non-essential animations
- Form labels associated with inputs via `for`/`id`

---

## Fictional Data to Use

**Company**: Aldervane Studio  
**Tagline**: "Infrastructure that holds."  
**Domain**: Civil engineering & architectural consulting  
**Founded**: 2011  
**Location**: 14 Meridian Row, Sector 7, Halcyon City  
**Phone**: +1 (800) 204-5571  
**Email**: contact@aldervanestudio.example  

**Team Members**:
- Maren Voss — Principal Engineer
- Theo Calabrese — Creative Director
- Sina Okafor — Project Lead
- Lena Hartwig — Senior Consultant

**Services**:
- Structural Analysis
- Site Planning & Assessment
- Materials Consultation
- Project Oversight

**Testimonials**:
- "Aldervane's analysis identified load issues we had missed for two years. Their documentation alone saved us significant rework." — Petra Holm, Operations Director, Brynfeld Group
- "The site assessment was thorough and delivered three weeks early. Rare in this field." — Marcus Deane, CEO, Ironfeld Developments

---

## File Output

Single file: `index.html`  
All CSS in `<style>` tag in `<head>`  
All JS in `<script>` tag before `</body>`  
No external files except Google Fonts `<link>`

---

## Quality Checklist (Before Delivery)

- [ ] All sections render correctly at 375px, 768px, 1280px, 1440px
- [ ] No lorem ipsum — all copy is specific fictional content
- [ ] No emoji in any heading
- [ ] All interactive elements have all 4+ states
- [ ] Spacing uses only defined scale variables
- [ ] Animations respect `prefers-reduced-motion`
- [ ] Console shows zero errors
- [ ] No inline styles (except CSS variables on `:root`)
- [ ] Navigation is keyboard-navigable
- [ ] Form validation works without JS frameworks