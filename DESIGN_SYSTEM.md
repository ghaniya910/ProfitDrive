# Profit Drive Design System

> **Version:** 1.0.0 | **Last Updated:** 2026-04-09
>
> Design Language System for the Profit Drive driving-for-dollars real estate investment app.
> Inspired by Airbnb's DLS — adapted for mobile-first real estate prospecting.

---

## 1. Design Philosophy

Profit Drive is a warm, map-forward real estate prospecting app that feels like having a co-pilot for finding deals. The design operates on a foundation of pure white (`#FFFFFF`) with a bold **Rausch Red** (`#FF5A5F`) — representing urgency and opportunity — serving as the singular brand accent. The result is a clean, focused canvas where map tiles, property photography, and the red CTA button are the only sources of color.

The typography uses **Inter** — an open-source variable font with warm, rounded terminals and excellent mobile readability. The font operates in a tight weight range: 500 (medium) for most UI, 600 (semibold) for emphasis, and 700 (bold) for primary headings. This creates a confident, trustworthy voice appropriate for real estate investment.

### Guiding Principles

| Principle | Description |
|-----------|-------------|
| **Focused** | Every pixel serves the driver. No distractions while on the road. |
| **Trustworthy** | Clean white canvas with a single brand accent conveys professionalism. |
| **Actionable** | Large touch targets, high contrast, one-thumb reachability. Every screen answers "what do I do next?" |
| **Data-Rich, Visually Calm** | Property data, owner info, and map layers are dense but never cluttered. Hierarchy does the heavy lifting. |

### Key Characteristics

- Pure white canvas with Rausch Red (`#FF5A5F`) as singular brand accent
- Inter variable font with warm, rounded terminals
- Palette-based token system (`--pd-*` prefix) for systematic color management
- Three-layer card shadows: border ring + soft blur + stronger blur (from Airbnb)
- Generous border-radius: 8px buttons, 12px badges, 16px–20px cards, 32px large elements
- Circular navigation controls (9999px / pill radius)
- Map-first design — the map is always the hero content
- Near-black text (`#222222`) — warm, not cold
- Mobile-first — designed for use while driving/parked

---

## 2. Color System

### 2.1 Color Primitives

| Token | Hex | Usage |
|-------|-----|-------|
| `--pd-red-50` | `#FFF1F1` | Tinted backgrounds, subtle highlights |
| `--pd-red-100` | `#FFD7D8` | Hover tint on light surfaces |
| `--pd-red-200` | `#FFB2B4` | Light accents |
| `--pd-red-400` | `#FF7A7D` | Secondary accent |
| `--pd-red-600` | `#FF5A5F` | **Brand Red** — primary accent |
| `--pd-red-700` | `#D93B3F` | Hover/pressed, red text on white |
| `--pd-red-800` | `#B02A2E` | Dark pressed state |
| `--pd-neutral-0` | `#FFFFFF` | Canvas, card surfaces |
| `--pd-neutral-50` | `#F7F7F7` | Secondary surfaces, disabled backgrounds |
| `--pd-neutral-100` | `#F2F2F2` | Circular nav buttons, pill backgrounds |
| `--pd-neutral-200` | `#E0E0E0` | Borders, dividers |
| `--pd-neutral-300` | `#C1C1C1` | Inactive borders |
| `--pd-neutral-400` | `#B0B0B0` | Tertiary text |
| `--pd-neutral-500` | `#8E8E8E` | Placeholder text |
| `--pd-neutral-600` | `#717171` | Secondary text |
| `--pd-neutral-700` | `#6A6A6A` | Descriptions |
| `--pd-neutral-800` | `#3F3F3F` | Focused state text |
| `--pd-neutral-900` | `#222222` | **Primary text** — warm near-black |

### 2.2 Semantic Color Tokens

| Token | Value | Role |
|-------|-------|------|
| `--color-brand` | `#FF5A5F` | Primary brand accent, filled CTAs |
| `--color-brand-hover` | `#D93B3F` | Brand hover/active state |
| `--color-brand-light` | `#FFF1F1` | Brand tint for backgrounds |
| `--color-text-primary` | `#222222` | Headings, primary body text |
| `--color-text-secondary` | `#717171` | Descriptions, captions |
| `--color-text-tertiary` | `#B0B0B0` | Hints, placeholders |
| `--color-text-inverse` | `#FFFFFF` | Text on dark/brand backgrounds |
| `--color-text-brand` | `#D93B3F` | Red text on white (darker for AA) |
| `--color-surface` | `#FFFFFF` | Page background, cards |
| `--color-surface-secondary` | `#F7F7F7` | Elevated secondary surfaces |
| `--color-surface-interactive` | `#F2F2F2` | Button backgrounds, pill backgrounds |
| `--color-border` | `#E0E0E0` | Default borders |
| `--color-border-strong` | `#C1C1C1` | Emphasized borders |
| `--color-disabled-bg` | `#F7F7F7` | Disabled background |
| `--color-disabled-text` | `rgba(0,0,0,0.24)` | Disabled text |

### 2.3 Status Colors

| Token | Hex | Role |
|-------|-----|------|
| `--color-success` | `#1A7F42` | Success — uses green independently of the brand color |
| `--color-warning` | `#E8A317` | Warning, caution, "under contract" |
| `--color-error` | `#D93025` | Errors, destructive actions |
| `--color-info` | `#1A73E8` | Informational, "contacted" status |

### 2.4 Property Status Colors

| Status | Color | Token |
|--------|-------|-------|
| New / Unseen | `#8E8E8E` | `--color-status-new` |
| Flagged / Interested | `#FF5A5F` | `--color-status-flagged` |
| Contacted | `#1A73E8` | `--color-status-contacted` |
| Under Contract | `#E8A317` | `--color-status-contract` |
| Closed / Won | `#D93B3F` | `--color-status-closed` |
| Skipped | `#C1C1C1` | `--color-status-skipped` |

### 2.5 Do's and Don'ts (Color)

**Do:**
- Use `#222222` (warm near-black) for text — never pure `#000000`
- Apply Rausch Red (`#FF5A5F`) only for primary CTAs and brand moments
- Use `#D93B3F` (dark variant) for any red text on white backgrounds (WCAG AA)
- Use status colors consistently to represent property pipeline stages

**Don't:**
- Don't use pure black (`#000000`) for text — always `#222222`
- Don't apply Rausch Red to large background surfaces — it's an accent only
- Don't introduce additional brand colors beyond the red system
- Don't use status colors for decorative purposes

---

## 3. Typography

### 3.1 Font Family

```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
```

Load Inter Variable with `font-display: swap` to avoid FOIT on slow mobile connections.

### 3.2 Type Scale

| Token | Size | Rem | Weight | Line Height | Letter Spacing | Usage |
|-------|------|-----|--------|-------------|----------------|-------|
| `--text-4xl` | 36px | 2.25rem | 700 | 1.2 | -0.5px | Hero headings |
| `--text-3xl` | 30px | 1.875rem | 700 | 1.2 | -0.4px | Page titles |
| `--text-2xl` | 24px | 1.5rem | 700 | 1.25 | -0.3px | Section headings |
| `--text-xl` | 20px | 1.25rem | 600 | 1.3 | -0.18px | Card titles, feature headings |
| `--text-lg` | 18px | 1.125rem | 600 | 1.4 | normal | Sub-headings |
| `--text-base` | 16px | 1rem | 500 | 1.5 | normal | UI labels, nav items, buttons |
| `--text-sm` | 14px | 0.875rem | 400 | 1.5 | normal | Body text, descriptions |
| `--text-xs` | 12px | 0.75rem | 500 | 1.33 | normal | Captions, tags, badges |
| `--text-2xs` | 11px | 0.688rem | 600 | 1.18 | 0.2px | Micro labels, badge text |

### 3.3 Typography Principles

- **Warm weight range**: Weights 500–700 dominate. No thin weights (300) for headings. Minimum 500 for all UI text.
- **Negative tracking on headings**: `-0.18px` to `-0.5px` letter-spacing on display text creates intimate, approachable headings.
- **Mobile readability**: Minimum body text is 14px. Nothing below 11px anywhere in the app.
- **Weight hierarchy**: 700 for headings, 600 for emphasis/card titles, 500 for UI/buttons, 400 for body paragraphs.

### 3.4 Do's and Don'ts (Typography)

**Do:**
- Use Inter at weight 500–700 for all headings and UI
- Apply negative letter-spacing on headings (-0.18px to -0.5px)
- Use weight 400 only for body paragraphs and descriptions
- Maintain 14px minimum for any readable text

**Don't:**
- Don't use thin weights (300) for any heading
- Don't go below 11px for any text element
- Don't mix more than 2 weights on a single card/component
- Don't use all-caps except for micro labels (11px and below)

---

## 4. Spacing System

Based on an 8px grid, with a 4px half-step for fine adjustments.

| Token | Value | Usage |
|-------|-------|-------|
| `--space-0` | 0px | — |
| `--space-px` | 1px | Hairline borders |
| `--space-0.5` | 2px | Micro adjustments |
| `--space-1` | 4px | Icon-to-text gap, fine spacing |
| `--space-2` | 8px | Tight internal padding |
| `--space-3` | 12px | Standard internal padding |
| `--space-4` | 16px | Card padding, section gaps |
| `--space-5` | 20px | Between components |
| `--space-6` | 24px | Section padding |
| `--space-8` | 32px | Major section gaps |
| `--space-10` | 40px | Large section spacing |
| `--space-12` | 48px | Page-level vertical rhythm |
| `--space-16` | 64px | Hero section spacing |

### Spacing Principles

- Spacing between related elements: `--space-2` to `--space-3` (8–12px)
- Spacing between groups: `--space-4` to `--space-6` (16–24px)
- Spacing between sections: `--space-8` to `--space-12` (32–48px)
- Internal card padding: `--space-4` (16px)
- List item vertical padding: `--space-3` (12px)

---

## 5. Elevation & Shadows

Three-layer shadow system inspired by Airbnb. Each layer serves a purpose:
- **Layer 1** (`0 0 0 1px` at low opacity): Ultra-subtle border defining the edge
- **Layer 2** (small blur): Soft ambient shadow
- **Layer 3** (larger blur): Primary lift/depth

| Token | Value | Usage |
|-------|-------|-------|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.04), 0 1px 3px rgba(0,0,0,0.06)` | Subtle lift, chips, tags |
| `--shadow-md` | `0 0 0 1px rgba(0,0,0,0.02), 0 2px 6px rgba(0,0,0,0.04), 0 4px 8px rgba(0,0,0,0.1)` | Cards, search bar (default resting) |
| `--shadow-lg` | `0 4px 12px rgba(0,0,0,0.08), 0 8px 24px rgba(0,0,0,0.12)` | Modals, bottom sheets |
| `--shadow-xl` | `0 8px 28px rgba(0,0,0,0.12), 0 16px 48px rgba(0,0,0,0.16)` | Full-screen overlays |
| `--shadow-hover` | `0 4px 12px rgba(0,0,0,0.08)` | Interactive hover lift |
| `--shadow-inset` | `inset 0 2px 4px rgba(0,0,0,0.06)` | Pressed/active states |
| `--shadow-focus` | `0 0 0 2px #FFFFFF, 0 0 0 4px var(--color-brand)` | Focus ring (double ring) |

### Shadow Principles

- Shadows should feel like natural light, not CSS effects
- Never exceed 0.16 opacity on the outermost shadow layer
- Use the three-layer pattern (`border ring + soft blur + primary blur`) for all elevated surfaces
- Hover adds a subtle single-layer lift, not a full three-layer upgrade

---

## 6. Border Radius

Generous, warm radii that make the interface feel tactile and inviting.

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-sm` | 8px | Buttons, inputs, chips, small elements |
| `--radius-md` | 12px | Tags, badges, small cards |
| `--radius-lg` | 16px | Cards, panels, images |
| `--radius-xl` | 20px | Large cards, property cards |
| `--radius-2xl` | 24px | Modals, dialogs |
| `--radius-3xl` | 32px | Search bar, bottom sheet top |
| `--radius-full` | 9999px | Pills, avatars, FAB, circular controls |

### Radius Principles

- Cards: `16px`–`20px` — generously rounded
- Buttons: `8px` for standard, `9999px` for pill/FAB
- Inputs: `8px` matching buttons
- Images within cards: match the card radius or slightly smaller
- Circular controls: always `9999px` (pill/circle)

---

## 7. Iconography

- **Icon set**: Lucide Icons (open source, consistent 1.5px stroke, good map/real estate icons)
- **Sizes**: 16px (inline), 20px (default), 24px (prominent), 32px (hero)
- **Stroke**: 1.5px (matches Inter's weight at regular)
- **Color**: Inherits `currentColor` — controlled by parent text color
- **Map pins**: Custom filled variants using property status colors

---

## 8. Motion & Transitions

| Token | Value | Usage |
|-------|-------|-------|
| `--duration-fast` | 150ms | Micro-interactions, hover, focus |
| `--duration-normal` | 250ms | Page transitions, reveals |
| `--duration-slow` | 400ms | Bottom sheet slide, modals |
| `--easing-default` | `cubic-bezier(0.2, 0, 0, 1)` | Standard smooth deceleration |
| `--easing-spring` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Playful overshoot (FAB, toggles) |

### Motion Principles

- Always respect `prefers-reduced-motion`: reduce all animations to instant transitions
- Use `--easing-default` for most transitions
- Reserve `--easing-spring` for celebratory/attention moments (FAB appear, success state)
- Bottom sheet drag/snap requires JS — CSS provides the styling and transition curves

---

## 9. Layout Patterns

### 9.1 Map-Primary Layout (Default)
- Map fills viewport
- Bottom sheet slides up: peek (showing 2 property cards), half (scrollable list), full (detail view)
- Floating search bar at top
- FAB for "Add Property" bottom-right

### 9.2 List-Primary Layout
- Scrollable property list
- Sticky map peek at top (1/3 viewport, collapsible)
- Useful for reviewing saved properties

### 9.3 Split View (Tablet/Desktop only)
- Map: 60% left
- List/Detail: 40% right
- Only on viewports >= 1024px

### 9.4 Touch Targets
- **Minimum**: 48x48px (larger than Apple's 44px — accounts for driving context)
- FAB: 56x56px
- Bottom nav items: full tab width, 56px height
- Map pins: 40x40px visual, 48x48px hit area

### 9.5 Safe Areas
- Account for notch, home indicator, status bar
- Bottom navigation respects `env(safe-area-inset-bottom)`

---

## 10. Breakpoints

| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | < 480px | Single column, map-primary, bottom sheet |
| Large Phone | 480–767px | Wider cards, larger map view |
| Tablet | 768–1023px | 2-column list, map can be toggled |
| Desktop | 1024–1279px | Split view: map + list side-by-side |
| Large Desktop | >= 1280px | Max-width container, 3-column list |

**Mobile-first**: All styles start at mobile and scale up.

---

## 11. Component Catalog

### 11.1 Property Card
- White background, `--radius-xl` (20px), `--shadow-md`
- Photo area on top (16:10 ratio) with status badge overlay
- Below photo: address (20px/600), owner name (14px/400 secondary), property details
- Bottom row: status badge + action buttons (contact, skip, save)
- Compact variant: horizontal layout (photo left, details right)

### 11.2 Map Pin
- Circle base: 32px with 3px white border ring
- Fill color: property status color
- Selected state: scale(1.3) + `--shadow-lg`
- Pulse animation for newly added properties

### 11.3 Bottom Sheet
- `--radius-3xl` (32px) on top corners
- Drag handle: 36px wide, 4px tall, `--color-border` centered
- Three snap points: peek (20%), half (50%), full (90%)
- `--shadow-lg` applied

### 11.4 Search Bar (Airbnb-style pill)
- White background, `--shadow-md`, `--radius-3xl` (32px)
- Search icon left, text center (14px/400)
- Filter icon button right
- Focus: `--shadow-focus` ring

### 11.5 Buttons

| Variant | Background | Text | Border | Radius |
|---------|------------|------|--------|--------|
| Primary | `--color-brand` | white | none | 8px |
| Secondary | `#222222` | white | none | 8px |
| Outline | transparent | `#222222` | `--color-border` | 8px |
| Ghost | transparent | `#222222` | none | 8px |
| Icon | `--color-surface-interactive` | `#222222` | none | 9999px |
| FAB | `--color-brand` | white | none | 9999px |

- Padding: 12px 24px (standard), 10px 16px (small)
- Font: 16px / weight 500
- Hover: darken background, optional `--shadow-hover`
- Active/Pressed: `--shadow-inset` or darken further
- Disabled: `--color-disabled-bg` + `--color-disabled-text`

### 11.6 Status Badge
- Pill shape (`--radius-full`)
- 12px text, weight 600, uppercase
- Background: status color at 12% opacity
- Text: status color at full saturation
- Height: 24px, padding 0 10px

### 11.7 Bottom Navigation
- White background, top border `--color-border`
- 5 tabs: Drive, Properties, Routes, Contacts, More
- Icon (24px) + label (11px/500)
- Active: `--color-brand` icon + text
- Inactive: `--color-text-secondary`
- Height: 56px + safe area inset
- Respects `env(safe-area-inset-bottom)`

### 11.8 Filter Chip
- Pill shape (`--radius-full`)
- 14px text, weight 500
- Default: `--color-surface-interactive` background, `#222222` text
- Active: `#222222` background, white text
- Horizontal scrollable chip group

### 11.9 Input Field
- White background, 1px `--color-border`, `--radius-sm` (8px)
- Padding: 12px 16px
- Label: 14px/500, `--color-text-primary`, above field
- Focus: border changes to `--color-brand`, `--shadow-focus`
- Error: border changes to `--color-error`, error text below

### 11.10 Toast / Snackbar
- `--radius-sm` (8px), `--shadow-lg`
- Dark background (`#222222`), white text
- 14px/500 text
- Optional action button (red text on dark)
- Auto-dismiss after 4 seconds

### 11.11 Empty State
- Centered layout
- Illustration/icon: 48px, `--color-text-tertiary`
- Heading: 20px/600
- Description: 14px/400, `--color-text-secondary`
- CTA button below

---

## 12. Accessibility

- **Contrast**: All text/background combinations meet WCAG AA (4.5:1 normal text, 3:1 large text)
- **Brand red on white**: `#FF5A5F` passes AA for large text only (3.5:1). Use `#D93B3F` for small text on white (4.6:1 — passes AA).
- **Focus ring**: `0 0 0 2px #FFFFFF, 0 0 0 4px var(--color-brand)` — double ring visible on any background
- **Touch targets**: 48px minimum everywhere
- **Reduced motion**: `@media (prefers-reduced-motion: reduce)` — all animations become instant
- **Screen reader**: Status badges include `aria-label` with full status name
- **Color independence**: Status colors always paired with text labels or icons — never color alone

---

## 13. Dark Mode (Phase 2)

Token mappings for dark mode (to be implemented):

| Light Token | Dark Value |
|-------------|------------|
| `--color-surface` | `#1A1A1A` |
| `--color-surface-secondary` | `#2A2A2A` |
| `--color-text-primary` | `#F5F5F5` |
| `--color-text-secondary` | `#A0A0A0` |
| `--color-brand` | `#FF7A7D` (lighter for dark bg contrast) |
| `--color-border` | `#3A3A3A` |
| Shadows | Higher opacity, darker blacks |

---

## 14. Agent Prompt Guide

### Quick Color Reference
- Background: Pure White (`#FFFFFF`)
- Text: Near Black (`#222222`)
- Brand accent: Rausch Red (`#FF5A5F`)
- Brand hover: `#D93B3F`
- Brand tint: `#FFF1F1`
- Secondary text: `#717171`
- Disabled: `rgba(0,0,0,0.24)`
- Card shadow: `0 0 0 1px rgba(0,0,0,0.02), 0 2px 6px rgba(0,0,0,0.04), 0 4px 8px rgba(0,0,0,0.1)`
- Button surface: `#F2F2F2`

### Example Component Prompts
- "Create a property card: white background, 20px radius, three-layer shadow. Photo area on top (16:10 ratio), below: 20px Inter weight 600 address in #222222, 14px weight 400 owner name in #717171. Status badge pill at bottom-left."
- "Design search bar: white background, full card shadow, 32px radius. Search text at 14px Inter weight 400. Red search icon (#FF5A5F)."
- "Build filter chip bar: horizontal scrollable row. Each chip: 14px Inter weight 500, pill shape. Default: #F2F2F2 bg, #222222 text. Active: #222222 bg, white text."
- "Create a primary CTA button: #FF5A5F background, white text, 8px radius, 16px Inter weight 500, 12px 24px padding. Hover: #D93B3F."
- "Design FAB: 56x56px, #FF5A5F background, white plus icon, 9999px radius, --shadow-md. Position: fixed bottom-right, 16px from edges."

### Iteration Guide
1. Start with white — the map and photography provide all the color
2. Rausch Red (#FF5A5F) is the singular accent — use sparingly for CTAs only
3. Near-black (#222222) for text — the warmth matters
4. Three-layer shadows create natural, warm lift — always use all three layers
5. Generous radius: 8px buttons, 16px–20px cards, 9999px controls
6. Inter at 500–700 weight — no thin weights for any heading
7. Map is hero — the map view is the default landing experience
8. 48px touch targets minimum — users may be in vehicles

---

## 15. Map Design System

The drive mode map uses **figure-ground separation** — inspired by architectural wayfinding maps like Les Olympiades. The active neighborhood is rendered in full detail and color while the surrounding context fades to a muted, low-contrast layer that remains legible for navigation.

### 15.1 Map Layer Hierarchy (back → front)

| Z-Order | Layer | Purpose |
|---------|-------|---------|
| 1 | Context area (warm beige base) | Ambient wayfinding — streets, intersections |
| 2 | Active zone polygon | Defines the target neighborhood boundary |
| 3 | Streets (context + zone) | Navigation grid — brighter inside zone |
| 4 | Route trail (SVG overlay) | Driven path, active segment, suggested route |
| 5 | Property parcels (filled shapes) | Building footprints with status-colored fills |
| 6 | Status dots (on parcel centroids) | Scannable markers — semantic color + priority size |
| 7 | GPS position indicator | Driver's current location — strongest visual element |
| 8 | UI overlays (search, counter, legend) | Floating chrome above the map |

### 15.2 Active Zone

The target neighborhood is defined by a subtle polygon boundary:

| Property | Light Mode | Dark Mode |
|----------|-----------|-----------|
| Background | `rgba(255, 255, 255, 0.4)` | `rgba(255, 255, 255, 0.04)` |
| Border | `1.5px solid rgba(255, 90, 95, 0.3)` | `1.5px solid rgba(255, 122, 125, 0.25)` |
| Border Radius | `16px` | `16px` |
| Zone Label | `--pd-red-700` on `rgba(255,90,95,0.12)` | `#FF7A7D` on `rgba(255,122,125,0.12)` |

- Streets **inside** the zone are brighter (`rgba(255,255,255,0.65)`) than context streets (`rgba(255,255,255,0.5)`)
- Street labels inside the zone are more legible (higher opacity)
- Zone label chip shows neighborhood name + property count (e.g., "Oak Valley · 12 properties")

### 15.3 Context Area

Everything **outside** the active zone serves navigation only:

| Element | Light Mode | Dark Mode |
|---------|-----------|-----------|
| Base background | `#EDE8E1` (warm beige) | `#1E1E1E` (near-black) |
| Streets | `rgba(255,255,255,0.5)` | `rgba(255,255,255,0.06)` |
| Street labels | `rgba(34,34,34,0.25)` at 8px uppercase | `rgba(255,255,255,0.2)` |
| Historical dots | `6px` circle, `--pd-neutral-300` | `6px` circle, `#555` |

- No property detail outside the zone — only tiny neutral dots for historical captures
- Street names remain readable for wayfinding
- Intersections and landmarks provide orientation context

### 15.4 Route States

The driver's route has three visual states, each with a distinct stroke treatment:

| State | Style | Color (Light) | Color (Dark) | Purpose |
|-------|-------|--------------|-------------|---------|
| **Driven** (past) | Dotted breadcrumb (`dasharray: 3 9`) | `--pd-neutral-300` | `#555` | "Where have I been?" |
| **Active** (now) | Solid line with drop shadow | `--pd-red-600` | `#FF7A7D` | Last ~200m segment |
| **Suggested** (next) | Dashed line (`dasharray: 14 8`) | `--pd-red-200` at 70% | `#FFB2B4` | AI-recommended next turn |

- Route lines are `4–5px` stroke width, with `stroke-linecap: round`
- Streets the driver has covered get a subtle red wash (`rgba(255,90,95,0.05)`) — the "coverage" indicator
- All route rendering is via SVG overlay (`pointer-events: none`)

### 15.5 Lead Indication — Parcels + Dots

Properties are shown as **two-layer indicators** inside the active zone:

**Layer 1 — Parcel Fill (building footprint)**

| Status | Fill Color (Light) | Fill Color (Dark) |
|--------|-------------------|------------------|
| New | `rgba(142, 142, 142, 0.15)` | `rgba(142, 142, 142, 0.12)` |
| Flagged | `rgba(255, 90, 95, 0.12)` | `rgba(255, 122, 125, 0.1)` |
| Contacted | `rgba(26, 115, 232, 0.12)` | `rgba(91, 163, 245, 0.1)` |
| Under Contract | `rgba(232, 163, 23, 0.14)` | `rgba(232, 163, 23, 0.1)` |
| Skipped | `transparent` + dashed border | `transparent` + dashed border |

- Parcels are small rectangles (`30–44px` × `18–26px`, `3px` border-radius)
- Selected parcel gets a `2px` outline in status color at `50%` opacity

**Layer 2 — Status Dot (on parcel centroid)**

| Priority | Dot Size | Visual Extras |
|----------|----------|---------------|
| Hot (Deal 80+) | `16px` | Soft pulsing glow ring |
| Warm (50–79) | `12px` | Standard |
| Low (<50) | `9px` | `1.5px` border (thinner) |

- Dots use a `2px solid white` border (light) or `2px solid #2A2A2A` (dark)
- Dot colors match the property status color system (Section 2.4)
- Key parcels display address labels below (`7.5px`, `font-weight: 600`, muted color)

**Outside the zone**, only `6px` neutral dots appear — no parcel fill, no status color.

### 15.6 GPS Indicator

The driver's position is the **strongest visual element** on the map:

| Component | Light Mode | Dark Mode |
|-----------|-----------|-----------|
| Dot | `20px`, `--pd-red-600` fill, `3px white` border | `20px`, `#FF7A7D` fill, `3px #2A2A2A` border |
| Heading cone | Triangle above dot, `rgba(255,90,95,0.35)` | `rgba(255,122,125,0.35)` |
| Pulse ring | `48px`, `rgba(255,90,95,0.12)`, pulsing animation | `rgba(255,122,125,0.12)` |
| Shadow | `0 2px 8px rgba(255,90,95,0.4)` | `0 2px 8px rgba(255,122,125,0.4)` |

- GPS uses **Rausch Red** (not blue) to reinforce brand identity
- Heading cone shows driving direction
- Pulse animation: `scale(0.5→1.5)` over `2s ease-out infinite`

### 15.7 Map Legend

Enhanced legend showing both property and route indicators:

**Properties section:**
- Each status shown as a miniature parcel swatch (`20×12px`, colored fill) with an inner dot (`7px`)

**Route section:**
- Three line swatches: dotted (driven), solid (active), dashed (suggested)

- Legend uses `--shadow-md`, `--radius-sm`, positioned bottom-left
- Dark mode: `#2A2A2A` background, lighter text

### 15.8 Map Design Tokens

| Token | Light | Dark |
|-------|-------|------|
| `--map-context-bg` | `#EDE8E1` | `#1E1E1E` |
| `--map-street` | `rgba(255,255,255,0.5)` | `rgba(255,255,255,0.06)` |
| `--map-street-zone` | `rgba(255,255,255,0.65)` | `rgba(255,255,255,0.08)` |
| `--map-zone-fill` | `rgba(255,255,255,0.4)` | `rgba(255,255,255,0.04)` |
| `--map-zone-border` | `rgba(255,90,95,0.3)` | `rgba(255,122,125,0.25)` |
| `--map-coverage-wash` | `rgba(255,90,95,0.05)` | `rgba(255,90,95,0.04)` |
| `--map-label-context` | `rgba(34,34,34,0.25)` | `rgba(255,255,255,0.2)` |
| `--map-label-zone` | `rgba(34,34,34,0.4)` | `rgba(255,255,255,0.25)` |
| `--map-gps` | `--pd-red-600` | `#FF7A7D` |

---

## 16. Consistency Rules for Future Development

These rules **must** be followed in all future screens and components to maintain design language consistency:

1. **Single accent**: Only Rausch Red (`#FF5A5F`) and its scale variants. Never introduce a second brand color.
2. **Warm blacks**: All dark text/backgrounds use `#222222`, never `#000000`.
3. **Shadow system**: Every elevated surface uses the three-layer shadow. No single `box-shadow` shortcuts.
4. **Radius scale**: Use only the defined tokens (8, 12, 16, 20, 24, 32, 9999). No arbitrary radii.
5. **Weight floor**: No heading or UI label below weight 500. Weight 400 is reserved for body text only.
6. **Spacing grid**: All spacing values from the defined scale. No arbitrary pixel values.
7. **Token usage**: Always use `--pd-*` or semantic tokens. Never hardcode hex values in components.
8. **Status colors**: The 6 property status colors are fixed. Don't repurpose or add new ones without updating this document.
9. **Touch targets**: 48px minimum on all interactive elements. No exceptions for mobile.
10. **Photography ratio**: Property images are always 16:10 in cards.
11. **Map design**: Active zones use figure-ground separation. Properties are parcel fills + status dots, not simple pins. Routes have three visual states (driven/active/suggested). GPS is always Rausch Red.
