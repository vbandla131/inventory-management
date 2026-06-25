# Design System Documentation

## Overview

This document outlines the design system and component patterns used in the Inventory Management System. The system follows a modern SaaS aesthetic with a focus on clarity, consistency, and responsive design.

---

## CSS Custom Properties (Design Tokens)

Located in `client/src/App.vue` `:root` selector:

```css
:root {
  --sidebar-width: 240px;
  --sidebar-collapsed-width: 60px;
  --color-primary: #2563eb;
  --color-surface: #ffffff;
  --color-bg: #f8fafc;
  --color-border: #e2e8f0;
  --color-text: #0f172a;
  --color-text-muted: #64748b;
}
```

### Token Usage

| Token | Value | Usage |
|-------|-------|-------|
| `--sidebar-width` | 240px | Full sidebar width (expanded) |
| `--sidebar-collapsed-width` | 60px | Icon-only sidebar width (collapsed) |
| `--color-primary` | #2563eb | Primary blue — links, active states, CTA buttons |
| `--color-surface` | #ffffff | White surfaces — cards, sidebar, modals |
| `--color-bg` | #f8fafc | Light background — page bg, filter bar, hover states |
| `--color-border` | #e2e8f0 | Border color — dividers, card borders, separators |
| `--color-text` | #0f172a | Main text — headings, body copy |
| `--color-text-muted` | #64748b | Secondary text — labels, captions, hints |

**All colors are defined as custom properties and should be updated here for global theme changes.**

---

## Color Palette

### Primary Colors
- **Primary Blue**: #2563eb — Used for links, active states, CTAs
- **Primary Dark**: #1e40af — Hover/focus states, gradients
- **Primary Light**: #eff6ff — Active background highlight

### Semantic Colors
- **Success**: #059669 (text), #d1fae5 (bg) — Positive states, success messages
- **Warning**: #ea580c (text), #fed7aa (bg) — Caution, attention needed
- **Danger**: #dc2626 (text), #fecaca (bg) — Errors, destructive actions
- **Info**: #2563eb (text), #dbeafe (bg) — Informational states

### Neutral Grays (Slate)
- **Dark**: #0f172a — Primary text
- **Medium-Dark**: #1e293b — Secondary text
- **Medium**: #475569 — Labels, metadata
- **Medium-Light**: #64748b — Muted text, placeholders
- **Light**: #94a3b8 — Subtle dividers
- **Very Light**: #e2e8f0 — Borders
- **Very Very Light**: #f1f5f9 — Hover backgrounds
- **White**: #ffffff — Surfaces

---

## Typography

### Font Stack
```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
```

### Type Scales

| Element | Size | Weight | Line-Height | Usage |
|---------|------|--------|-------------|-------|
| Page Title (h2) | 1.875rem (30px) | 700 | auto | Page headers |
| Card Title (h3) | 1.125rem (18px) | 700 | auto | Card headers |
| Body | 0.875rem (14px) | 400 | 1.6 | Regular text |
| Small | 0.813rem (13px) | 400 | 1.6 | Captions, metadata |
| Label | 0.75rem (12px) | 600 | auto | Form labels, badges (uppercase) |
| Stat Value | 2.25rem (36px) | 700 | auto | Large metrics (KPIs) |

### Letter Spacing
- **Headings**: -0.025em (tighter, modern feel)
- **Labels**: 0.025em (wider, uppercase labels)
- **Badge/Status**: 0.025em (wider, uppercase)

---

## Spacing Scale

All spacing uses a consistent 0.25rem (4px) base unit:

| Scale | Value | Usage |
|-------|-------|-------|
| xs | 0.25rem (4px) | Micro spacing, borders |
| sm | 0.5rem (8px) | Small gaps, compact spacing |
| md | 0.75rem (12px) | Standard component padding |
| lg | 1rem (16px) | Card padding, section spacing |
| xl | 1.25rem (20px) | Large sections, margins |
| 2xl | 1.5rem (24px) | Page-level spacing |
| 3xl | 2rem (32px) | Large gaps |

### Common Patterns
- **Card padding**: 1.25rem (20px)
- **Button padding**: 0.625rem (10px) vertical, 1.25rem (20px) horizontal
- **Section gap**: 1.25rem (20px)
- **Page padding**: 1.5rem (24px) top/bottom, 2rem (32px) left/right

---

## Sidebar Layout

### Expanded State (240px)
```
┌────────────────────┐
│ 🟦 Catalyst     ◀  │  Header (64px)
├────────────────────┤
│ 🏠 Overview        │
│ 📦 Inventory       │  Nav (flex: 1)
│ 📋 Orders          │
│ 💰 Finance         │
│ 📈 Demand          │
│ 📊 Reports         │
│ 🔄 Restocking      │
├────────────────────┤
│ 🌐 EN/JA           │
│ VB Venkatesh B...  │  Footer
└────────────────────┘
```

### Collapsed State (60px)
```
┌────┐
│ 🟦◀│
├────┤
│ 🏠 │
│ 📦 │  Icon-only
│ 📋 │
│ 💰 │
│ 📈 │
│ 📊 │
│ 🔄 │
├────┤
│ 🌐 │
│ VD │
└────┘
```

### Responsive Breakpoints
- **Desktop (≥1024px)**: Full 240px sidebar (expanded by default)
- **Tablet (640px–1023px)**: Auto-collapse to 60px (icon-only)
- **Mobile (<640px)**: Icon-only 60px sidebar

**Note:** User can manually toggle at any breakpoint; preference is saved to localStorage.

---

## Component Patterns

### Cards
```vue
<div class="card">
  <div class="card-header">
    <h3 class="card-title">Card Title</h3>
  </div>
  <!-- content -->
</div>
```

**Styles:**
- Background: white (#ffffff)
- Border: 1px solid #e2e8f0
- Border Radius: 10px
- Padding: 1.25rem (20px)
- Margin Bottom: 1.25rem (20px)
- Hover: border-color #cbd5e1, shadow 0 4px 12px rgba(0,0,0,0.06)

### Stat Cards
```vue
<div class="stat-card success">
  <div class="stat-label">Orders Fulfilled</div>
  <div class="stat-value">1,250</div>
</div>
```

**Variants:**
- `.stat-card.success` — green (#059669)
- `.stat-card.warning` — orange (#ea580c)
- `.stat-card.danger` — red (#dc2626)
- `.stat-card.info` — blue (#2563eb)

**Grid:**
- `display: grid`
- `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`
- Gap: 1.25rem (20px)

### Badges
```vue
<span class="badge success">Delivered</span>
```

**Variants:**
- `.badge.success` — green bg/text
- `.badge.warning` — orange bg/text
- `.badge.danger` — red bg/text
- `.badge.info` — blue bg/text
- `.badge.increasing` — green (demand trends)
- `.badge.decreasing` — red (demand trends)
- `.badge.stable` — indigo (demand trends)

**Styles:**
- Padding: 0.313rem (5px) vertical, 0.75rem (12px) horizontal
- Border Radius: 6px
- Font Size: 0.75rem (12px)
- Font Weight: 600
- Text Transform: uppercase
- Letter Spacing: 0.025em

### Buttons
```vue
<button class="place-order-btn" @click="placeOrder">
  Place Order
</button>
```

**Primary Button (.place-order-btn):**
- Background: #2563eb (primary blue)
- Color: white
- Padding: 10px 20px
- Border Radius: 6px
- Font Weight: 600
- Hover: #1d4ed8 (darker blue)
- Disabled: opacity 0.5, cursor: not-allowed

### Tables
```vue
<table>
  <thead>
    <tr>
      <th>Column Header</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Row data</td>
    </tr>
  </tbody>
</table>
```

**Styles:**
- `thead` background: #f8fafc, border-top/bottom: #e2e8f0
- `th` font-size: 0.75rem, weight: 600, uppercase, letter-spacing: 0.05em
- `td` padding: 0.5rem 0.75rem, border-top: #f1f5f9
- `tbody tr:hover` background: #f8fafc

### Forms
```vue
<select class="filter-select">
  <option>Option</option>
</select>
```

**Select/Input Styles:**
- Padding: 0.4rem 0.75rem
- Border: 1px solid #cbd5e1
- Border Radius: 6px
- Font Size: 0.813rem
- Background: white
- Focus: border #3b82f6, box-shadow 0 0 0 3px rgba(59,130,246,0.1)

---

## State Classes

### Loading
```vue
<div class="loading">Loading...</div>
```
- Text align: center
- Padding: 3rem
- Color: #64748b

### Error
```vue
<div class="error">Error message</div>
```
- Background: #fef2f2
- Border: 1px solid #fecaca
- Color: #991b1b
- Padding: 1rem
- Border Radius: 8px

### Active/Selected States
```css
.active {
  color: #2563eb;
  background: #eff6ff;
  border-left-color: #2563eb;
  font-weight: 600;
}
```

---

## Responsive Design

### Breakpoints
```css
@media (max-width: 1024px) {
  /* Tablet: auto-collapse sidebar */
}

@media (max-width: 640px) {
  /* Mobile: adjustments for small screens */
}
```

### Grid Layouts
- **Stats Grid**: `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`
- **Two-Column Grid**: `grid-template-columns: repeat(auto-fit, minmax(450px, 1fr))`
- **Three-Column Grid**: `grid-template-columns: repeat(3, 1fr)`

All grids use `gap: 1.25rem` (20px).

---

## Animation & Transitions

### Standard Timing
- **Quick UI feedback**: 0.15s ease (hover, focus, toggles)
- **Layout changes**: 0.2s ease (sidebar collapse, dropdowns)
- **Smooth scrolling**: native browser

### Easing Functions
```css
transition: all 0.15s ease;  /* Quick, snappy */
transition: all 0.2s ease;   /* Sidebar, dropdowns */
```

---

## Implementation Guidelines

### When to Use Custom Properties
✅ Always use `--color-*` for colors  
✅ Use `--sidebar-width` when referencing sidebar widths  
✅ Update `:root` for global theme changes  

### When to Use Global Classes
✅ `.card`, `.stat-card`, `.badge` — guaranteed to exist in App.vue  
✅ `table`, `th`, `td` — globally styled  
✅ `.page-header`, `.main-content` — page structure  

### Scoped Styles (Component-level)
✅ Override global classes if component-specific needs exist  
✅ Add `:deep()` to modify child component styles from parent  
✅ Use BEM naming for new component-specific classes (e.g., `.sidebar-nav-item`)  

### Color Accessibility
- **Contrast**: All text meets WCAG AA standards (4.5:1 for normal text)
- **Dark on Light**: #0f172a (dark slate) on white or light gray
- **Status Colors**: Don't rely on color alone; use icons/badges + text

---

## File Locations

- **Global styles**: `client/src/App.vue` `<style>` block
- **Component styles**: `component-name.vue` `<style scoped>` blocks
- **Custom properties**: `client/src/App.vue` `:root` selector
- **Icons**: Inline SVGs in component templates (e.g., AppSidebar.vue)

---

## Common Updates

### Changing the Primary Color
Update in `client/src/App.vue`:
```css
:root {
  --color-primary: #YOUR_NEW_COLOR;
}
```

This updates links, active states, and CTAs globally.

### Adding a New Status Color
1. Add custom property: `--color-status-new: #xxxx`
2. Add badge variant:
   ```css
   .badge.new { background: var(--color-status-new); color: white; }
   ```
3. Use in template: `<span class="badge new">New</span>`

### Adjusting Spacing
Update the relevant scale value in card padding, margin, or gap declarations. All major spacing is defined, reducing ad-hoc magic numbers.

---

## Design Decisions

### Why 240px sidebar?
- Readable labels without excess horizontal space
- Comfortable for navigation at 1024px+ screens
- Collapses gracefully to 60px on smaller screens

### Why light gray backgrounds?
- Less contrast fatigue than pure white
- Subtle visual hierarchy between content areas
- Works well with light and dark modes in future

### Why custom properties for colors?
- Single source of truth for theme
- Easy dark mode implementation later
- Consistent across all components

### Why inline SVG icons?
- No HTTP requests for icon assets
- Automatic color inheritance via `currentColor`
- Small file size, fast rendering
- Easier to maintain than icon sprite sheets
