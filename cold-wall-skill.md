---
name: cold-wall
description: A neumorphic design system for architecture and construction SaaS — tactile surfaces, structural precision, and the quiet confidence of built form.
platform: both
---

# Cold Wall Design System — Agent Specification

## 1. Philosophy

Cold Wall draws its identity from the physicality of construction — surfaces that feel molded, extruded, or pressed into a uniform material. Every element shares the same base color as its background; depth and hierarchy come exclusively from light and shadow, never from color contrast between containers. This is the core neumorphic principle: the interface is carved from a single slab.

The emotional tone is calm authority. Like a well-drafted blueprint or a precisely poured concrete form, Cold Wall communicates through structure and restraint rather than decoration. Color is used sparingly and intentionally — vivid accents mark interactive elements and status indicators, but they sit atop a cool, monochrome canvas. The system favors generous whitespace, soft rounding, and tactile feedback (pressed states, inset wells for inputs) that make digital surfaces feel physical.

The design principles in priority order: (1) Shadow over border — never use borders to define containers; (2) Uniformity of surface — all elements share the background color; (3) Touch-first density — generous padding, minimum 44px touch targets on mobile; (4) Structural clarity — typography hierarchy and spatial rhythm do the organizational work.

## 2. Design Tokens

### Colors

**Core:**
- `--cold-wall-primary: #4A7CFF` — main interactive color, buttons, links, active states
- `--cold-wall-primary-hover: #3A6AEE` — hover state for primary elements
- `--cold-wall-primary-subtle: #D6E2FF` — low-emphasis backgrounds, selected rows
- `--cold-wall-secondary: #6C7A8D` — secondary actions, muted interactive elements
- `--cold-wall-accent: #FF6B5A` — highlights, CTAs, destructive-adjacent warmth
- `--cold-wall-accent-warm: #FF8A65` — gradient partner for accent
- `--cold-wall-purple: #7C5CFC` — gradient partner for primary, decorative
- `--cold-wall-teal: #4ECDC4` — tertiary accent, chart color, success-adjacent

**Surface & Background:**
- `--cold-wall-bg: #E0E5EC` — page background AND surface color (they are the same)
- `--cold-wall-surface: #E0E5EC` — card/panel backgrounds (identical to bg)
- `--cold-wall-surface-raised: #E8ECF2` — elevated surfaces (dropdowns, tooltips)

**Shadows (the primary depth mechanism):**
- `--cold-wall-shadow-dark: #b8bec7` — bottom-right shadow color
- `--cold-wall-shadow-light: #ffffff` — top-left highlight color

**Border:**
- `--cold-wall-border: #CBD2DC` — used only for table rows and dividers, never cards
- `--cold-wall-border-subtle: #D5DAE2` — hairline dividers

**Text:**
- `--cold-wall-text: #2D3142` — primary body text
- `--cold-wall-text-muted: #7A8599` — secondary/helper text
- `--cold-wall-text-disabled: #A8B0BE` — disabled state text

**Semantic:**
- `--cold-wall-success: #34C77B` / `--cold-wall-success-bg: #E6F9EF`
- `--cold-wall-warning: #FFB74D` / `--cold-wall-warning-bg: #FFF4E0`
- `--cold-wall-error: #EF5350` / `--cold-wall-error-bg: #FDECEC`
- `--cold-wall-info: #42A5F5` / `--cold-wall-info-bg: #E3F2FD`

**Neutral scale:** 50: #F5F7FA, 100: #E8ECF2, 200: #E0E5EC, 300: #CBD2DC, 400: #A8B0BE, 500: #8892A4, 600: #7A8599, 700: #5A6478, 800: #3D4558, 900: #2D3142

**Dark mode overrides:**
- `--cold-wall-bg: #2A2D35`
- `--cold-wall-shadow-dark: #22252d`
- `--cold-wall-shadow-light: #3e424b`
- `--cold-wall-text: #E8ECF2`
- `--cold-wall-text-muted: #8892A4`
- `--cold-wall-border: #444854`

### Typography

**Font stacks:**
- Display: `'Fraunces', serif` — Google Fonts import: `Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,600;0,9..144,700;1,9..144,400`
- Body: `'DM Sans', sans-serif` — Google Fonts import: `DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,600;0,9..40,700;1,9..40,400`
- Mono: `'Space Mono', monospace` — Google Fonts import: `Space+Mono:wght@400;700`

**Type scale (web):**
- H1: Fraunces 700, 48px / 1.1, letter-spacing: -1.5px — page titles
- H2: Fraunces 700, 36px / 1.15, letter-spacing: -1px — section titles
- H3: Fraunces 600, 28px / 1.2, letter-spacing: -0.5px — card titles, subsections
- H4: Fraunces 600, 22px / 1.3 — component headers
- H5: Fraunces 600, 18px / 1.4 — small headings
- H6: Fraunces 600, 15px / 1.4 — label headings
- Lead: DM Sans 400, 18px / 1.6 — intro paragraphs
- Body: DM Sans 400, 15px / 1.65 — standard text
- Small: DM Sans 400, 13px / 1.5 — helper text, captions
- Caption: DM Sans 400, 11px / 1.5 — footnotes, metadata
- Code: Space Mono 400, 13px / 1.7 — inline code, data

**Type scale (mobile):**
- H1: 32px, H2: 24px, H3: 20px, H4: 17px — all other specs same
- Body: 15px, Lead: 16px

**Font weight usage:** 300 (light, rarely), 400 (body), 500 (medium, nav items), 600 (semibold, headings H3-H6, labels), 700 (bold, H1-H2, stats)

### Spacing

Base unit: 4px. Scale:
- space-1: 4px — tight internal gaps
- space-2: 8px — icon-to-text gaps
- space-3: 12px — compact component padding
- space-4: 16px — standard component padding
- space-6: 24px — card padding, section gaps
- space-8: 32px — section padding
- space-12: 48px — large section gaps
- space-16: 64px — page-level spacing
- space-24: 96px — hero/major section spacing

### Border Radius

- `radius-none: 0px` — data tables only
- `radius-sm: 6px` — small chips, code inline
- `radius-md: 10px` — inputs, small cards, nav items
- `radius-lg: 16px` — standard cards, buttons, modals
- `radius-xl: 24px` — large cards, page containers
- `radius-2xl: 32px` — device frames, hero sections
- `radius-full: 9999px` — pills, badges, avatars, toggles

### Shadows

The shadow system is the backbone of neumorphism. All shadows use `--cold-wall-shadow-dark` and `--cold-wall-shadow-light`.

- `neu-sm: 3px 3px 6px var(--shadow-dark), -3px -3px 6px var(--shadow-light)` — small elements, badges
- `neu: 6px 6px 12px var(--shadow-dark), -6px -6px 12px var(--shadow-light)` — standard cards, containers
- `neu-lg: 10px 10px 20px var(--shadow-dark), -10px -10px 20px var(--shadow-light)` — prominent panels
- `neu-xl: 15px 15px 30px var(--shadow-dark), -15px -15px 30px var(--shadow-light)` — modals, overlays
- `neu-inset: inset 3px 3px 6px var(--shadow-dark), inset -3px -3px 6px var(--shadow-light)` — inputs, pressed buttons, active tabs
- `neu-inset-lg: inset 6px 6px 12px var(--shadow-dark), inset -6px -6px 12px var(--shadow-light)` — chart containers, wells

### Transitions

- `fast: 150ms ease` — hover states, color changes
- `base: 250ms ease` — toggle animations, tab switches
- `slow: 400ms ease` — modal entrance, page transitions

---

## 3. Component Specifications

### Button

**Anatomy:**
```html
<button class="neu-btn">Label</button>
<button class="neu-btn-primary">Label</button>
<button class="neu-btn-accent">Label</button>
```

**Variants & classes:**
- Primary: `background: linear-gradient(135deg, #4A7CFF, #3A6AEE); color: white; box-shadow: neu-sm;`
- Accent: `background: linear-gradient(135deg, #FF6B5A, #FF8A65); color: white; box-shadow: neu-sm;`
- Secondary: `background: var(--cw-bg); color: var(--cw-text); box-shadow: neu-sm;`
- Ghost: `background: transparent; box-shadow: none; color: var(--cw-text);`
- Destructive: `background: linear-gradient(135deg, #EF5350, #E53935); color: white;`

**Sizes:** XS (6px 14px, 12px font), SM (8px 18px, 13px), MD (12px 28px, 15px), LG (16px 36px, 16px), XL (18px 48px, 17px)

**States:**
- Hover: `filter: brightness(1.05)`
- Active/Pressed: `box-shadow: neu-inset` (the defining neumorphic interaction)
- Disabled: `opacity: 0.5; cursor: not-allowed`
- Loading: add spinning SVG circle before label text

**Do:** Use gradient backgrounds for primary CTAs.
**Don't:** Never mix `box-shadow: none` with neumorphic containers — it breaks visual consistency.

### Input / Textarea / Select

**Anatomy:**
```html
<label>Label</label>
<input class="neu-input" placeholder="...">
<p class="helper-text">Helper text</p>
```

**Classes:** `neu-input` applies `background: var(--cw-bg); border-radius: 12px; box-shadow: neu-inset; border: none; padding: 12px 16px;`

**States:**
- Focus: add `0 0 0 2px var(--cw-primary)` to existing inset shadow
- Error: add `0 0 0 2px #EF5350` to existing inset shadow
- Disabled: `opacity: 0.5; cursor: not-allowed`

**Do:** Always pair with a label and optional helper text.
**Don't:** Never add borders to inputs — the inset shadow is the boundary.

### Checkbox / Radio / Toggle

**Checkbox:** 24x24px `neu-inset` container with `border-radius: 6px`. Checked state shows blue SVG checkmark inside.

**Radio:** 24x24px `neu-inset` container with `border-radius: 50%`. Selected state shows 12px filled circle in primary color.

**Toggle:** 52x28px `neu-inset` pill container. 22px circular thumb with `neu-sm` shadow. Active: container fills with primary color, thumb slides right with white background.

### Card

**Anatomy:**
```html
<div class="card-neu">
  <!-- content -->
</div>
```

**Classes:** `background: var(--cw-bg); border-radius: 20px; box-shadow: 8px 8px 16px var(--shadow-dark), -8px -8px 16px var(--shadow-light);`

**Variants:** Basic card (icon + title + body + badges), Stat card (label + large number + trend), Feature card (icon + title + description), Horizontal card (image area + text stack).

**Do:** Use `padding: 24px` for standard cards, `padding: 20px` on mobile.
**Don't:** Never nest cards inside cards. Never add borders to cards.

### Badge / Tag

**Classes:** `badge-neu` — `display: inline-flex; padding: 6px 14px; border-radius: 9999px; font-size: 12px; font-weight: 600; box-shadow: neu-sm; background: var(--cw-bg);`

Color is applied via `color:` only (text color changes, background stays the same as surface).

**Variants:** Default, Primary (#4A7CFF), Success (#34C77B), Warning (#FFB74D), Error (#EF5350), Info (#42A5F5).

**With dot:** Prepend `<span>` with 6px colored circle.

### Tabs

**Pill tabs (neumorphic):** Container with `neu` shadow, `padding: 6px`, `border-radius: 16px`. Tab items `padding: 10px 20px; border-radius: 12px`. Active tab: `box-shadow: neu-inset; color: var(--cw-primary); font-weight: 600`.

**Underline tabs:** No container shadow. Items separated by 2px border-bottom. Active item: `border-bottom: 2px solid var(--cw-primary); color: var(--cw-primary)`.

### Table

Tables sit inside `card-neu` containers with `padding: 0; overflow: hidden`. Headers use `background: rgba(0,0,0,0.03)`. Rows separated by `border-top: 1px solid var(--cw-border)` (the only place borders are acceptable). Status columns use `badge-neu`. Pagination row at bottom with `neu-btn` page controls.

### Modal / Dialog

**Overlay:** `position: fixed; inset: 0; background: rgba(0,0,0,0.3); backdrop-filter: blur(4px);`
**Content:** `background: var(--cw-bg); border-radius: 24px; box-shadow: neu-xl; padding: 32px; max-width: 480px; animation: fadeInUp 0.3s ease;`
**Structure:** Title (Fraunces H4) → description → body/form → action buttons (Cancel secondary + Confirm primary).

### Navigation

**Sidebar (web):** 240-260px fixed width. Items: `padding: 10px 14px; border-radius: 12px`. Active: `box-shadow: neu-inset; color: var(--cw-primary); font-weight: 600`. Section labels: `font-family: Fraunces; font-size: 11px; uppercase; letter-spacing: 2px`.

**Top navbar:** `neu` shadow container. Logo + nav items + CTA + avatar. Active nav: inset shadow style.

**Bottom nav (mobile):** Sticky bottom, 5-item max. Icons (22px) + labels (10px). Active: primary color.

### Form Layout

Labels: 13px, font-weight 600, margin-bottom 8px.
Inputs: full width, `neu-input` class.
Helper text: 12px, `color: var(--cw-text-muted)`, margin-top 6px.
Error text: 12px, `color: #EF5350`, margin-top 6px.
Field gap: 16-20px vertical.

### Alert / Toast

Same surface as cards but with a left-side colored border (4px) for semantic indication. `padding: 16px 20px; border-radius: 16px; box-shadow: neu;`

### Avatar

Circular `neu-box-sm`. Sizes: sm (32px), md (40px), lg (56px). Can contain initials on gradient background or image.

### Pagination

Row of `neu-btn` elements. Active page: `font-weight: 600; color: var(--cw-primary)`. Prev/Next with muted text.

---

## 4. Layout System

### Web
- Sidebar: 240-260px fixed, full height, independently scrollable
- Top bar: 64px height, fixed, left-offset by sidebar width
- Content: margin-left matches sidebar, padding 32px 40px
- Container max-width: none (fluid within content area)
- Section rhythm: 40px padding-top/bottom per section, 1px border-top dividers
- Grid: CSS Grid, auto-fill columns `minmax(280px, 1fr)` for cards

### Mobile
- Fixed 480px canvas centered on page with 32px border-radius frame
- Bottom nav: sticky, 5 items max, icons + labels
- Top tabs: horizontal scroll, chip style
- Content padding: 20px
- Touch targets: minimum 44px height
- Card padding: 20px
- Field gap: 18-20px

---

## 5. Page Templates

### Dashboard
- Shell: sidebar + top bar + main content
- Content: greeting row → 4-column stat cards → chart in `neu-inset-lg` well → activity feed (list of `neu-box-sm` items with status dots)
- Components: StatCard, BarChart (CSS bars), ActivityItem, Badge

### Home Page
- Shell: top navbar → hero → features → pricing → footer
- Hero: centered text, badge, headline (Fraunces H1), subtext, two CTAs (primary + secondary)
- Features: 3-column grid of `neu-box` cards with gradient icon boxes
- Pricing: 3-column, middle card uses primary gradient background with white text and elevated shadow

### Auth Page
- Web: two-panel split. Left: dark gradient panel with branding. Right: form panel with inputs.
- Mobile: centered logo/brand → form → social logins → sign up link.
- Form: email input + password input + remember checkbox + forgot link + primary submit + social buttons.

### CRUD Page
- Header: title + "New" button
- Toolbar: search input + filter selects + bulk action
- Table: `card-neu` container, header row, data rows with badges, pagination
- Modal form for create/edit

### Form Page
- Multi-step: progress dots at top
- Steps: personal info → preferences (toggles, selects) → review
- Navigation: Prev/Next `neu-btn` buttons, final Submit as primary

---

## 6. Code Standards

### General
- Use semantic HTML: `<nav>`, `<main>`, `<section>`, `<article>`, `<header>`, `<footer>`
- Focus rings: `focus-visible` with `0 0 0 2px var(--cw-primary)` added to existing shadow
- Icons: inline SVG only, 16-24px, `stroke-width: 2`
- No hardcoded hex in markup — always use CSS custom properties or Tailwind config
- All spacing via Tailwind scale or CSS variables

### Component Reusability
- Each component is a self-contained block using CSS classes (`.neu-box`, `.neu-btn`, `.badge-neu`, etc.)
- Class variations are additive: base class + modifier
- Components never hardcode content

### Clean Code Rules
- Max 3 levels of nesting
- Group classes: layout → sizing → spacing → typography → color → shadow → transition → state
- JS only for: toggle states, tab switching, modal open/close, dark mode — never for layout

### Accessibility
- All inputs have associated `<label>` via `for`/`id`
- Icon-only buttons have `aria-label`
- Modals: `role="dialog"`, `aria-modal="true"`, focus trap
- Color contrast: WCAG AA minimum (the primary blue #4A7CFF on #E0E5EC bg passes)
- Never remove focus styles

---

## 7. Anti-Patterns

- ❌ Don't use borders on cards or containers — shadow is the only boundary mechanism
- ❌ Don't use different background colors for nested containers — everything shares `--cold-wall-bg`
- ❌ Don't mix standard `box-shadow` with neumorphic shadows — they use different light models
- ❌ Don't use flat/borderless buttons alongside neumorphic elements without clear hierarchy
- ❌ Don't use Tailwind's built-in `shadow-*` utilities — always use the custom `neu-*` shadow tokens
- ❌ Don't nest cards inside cards — it creates visual confusion in a uniform-surface system
- ❌ Don't use `bg-white` or `bg-gray-*` — always use the surface token
- ❌ Don't strip focus styles for aesthetics
- ❌ Don't use less than 12px border-radius on standard interactive elements
