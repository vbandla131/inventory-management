# Skill: Redesign Top-Nav Vue 3 App to Modern SaaS Sidebar Layout

## Overview

This guide provides a step-by-step process for converting a Vue 3 application with a horizontal top-navigation bar into a modern SaaS-style interface with a vertical collapsible left sidebar.

**Time estimate:** 2–3 hours (depending on app complexity)  
**Complexity:** Medium  
**Requirements:** Vue 3, Composition API, Vue Router

---

## Pre-requisites

Before starting, ensure your app has:
- Vue 3 with Composition API
- Vue Router for navigation
- A list of navigation items (routes)
- Global CSS in the root component (App.vue or equivalent)
- No reliance on top-nav height for layout calculations

---

## Step 1: Audit Current Structure

### 1a. Identify Current Layout
```bash
# In App.vue or equivalent root component:
- <header> containing navigation links, logo, profile menu, filters
- <FilterBar /> or similar filter component
- <main> or <router-view> for page content
```

### 1b. List Navigation Items
Extract all `<router-link>` entries with:
- Route path (e.g., `/`, `/inventory`)
- Label text (from `t()` or hardcoded)
- Any existing icons or descriptions

Example:
```js
const NAV_ITEMS = [
  { path: '/', label: 'Overview' },
  { path: '/inventory', label: 'Inventory' },
  // ... etc
]
```

### 1c. Identify Components to Integrate into Sidebar
- Logo/branding component
- Language/locale switcher
- User profile menu
- Filters (optional — can stay at top or move to sidebar)

---

## Step 2: Create Sidebar Component

### 2a. File: `client/src/components/AppSidebar.vue`

**Template structure:**
```vue
<template>
  <aside class="app-sidebar" :class="{ collapsed }">
    <!-- HEADER: Logo + Collapse -->
    <div class="sidebar-header">
      <div class="sidebar-logo-icon">{{ initials }}</div>
      <span class="sidebar-logo-text">{{ appName }}</span>
      <button @click="toggleCollapse" class="collapse-btn">
        <!-- Chevron SVG -->
      </button>
    </div>

    <!-- NAV: Router Links -->
    <nav class="sidebar-nav">
      <router-link 
        v-for="item in NAV_ITEMS" 
        :key="item.path"
        :to="item.path"
        :title="collapsed ? item.label : ''"
      >
        <span class="nav-icon" v-html="getIcon(item.icon)"></span>
        <span class="nav-label">{{ item.label }}</span>
      </router-link>
    </nav>

    <!-- FOOTER: User + Language Switcher -->
    <div class="sidebar-footer">
      <LanguageSwitcher />
      <ProfileMenu 
        @show-profile-details="emit('show-profile-details')"
        @show-tasks="emit('show-tasks')"
      />
    </div>
  </aside>
</template>
```

**Script setup:**
```js
const TABLET_BREAKPOINT = 1024
const MOBILE_BREAKPOINT = 640

// Responsive window width tracking
const windowWidth = ref(window.innerWidth)
const shouldAutoCollapse = computed(() => windowWidth.value < TABLET_BREAKPOINT)

// Collapsed state with user preference override
const userManuallyToggled = ref(false)
const collapsed = ref(() => {
  const stored = localStorage.getItem('sidebar-collapsed')
  if (stored !== null) {
    userManuallyToggled.value = true
    return stored === 'true'
  }
  return shouldAutoCollapse.value
})()

const toggleCollapse = () => {
  collapsed.value = !collapsed.value
  userManuallyToggled.value = true
}

// Window resize listener
const handleResize = () => {
  windowWidth.value = window.innerWidth
  if (!userManuallyToggled.value) {
    collapsed.value = shouldAutoCollapse.value
  }
}

onMounted(() => window.addEventListener('resize', handleResize))
onUnmounted(() => window.removeEventListener('resize', handleResize))

// Persist to localStorage
watch(collapsed, (val) => {
  localStorage.setItem('sidebar-collapsed', String(val))
})
```

**Styles (key points):**
- Sidebar width: 240px → 60px (collapsed)
- Smooth 0.2s width transition
- Icons always visible (20×20px)
- Labels hidden when collapsed
- Footer sticky at bottom

---

## Step 3: Modify App.vue (Root Component)

### 3a. Update Template Structure

**Before:**
```vue
<div class="app">
  <header class="top-nav"><!-- nav content --></header>
  <FilterBar />
  <main class="main-content">
    <router-view />
  </main>
</div>
```

**After:**
```vue
<div class="app">
  <AppSidebar 
    @show-profile-details="showProfileDetails = true"
    @show-tasks="showTasks = true"
  />
  <div class="content-area">
    <FilterBar />
    <main class="main-content">
      <router-view />
    </main>
  </div>
</div>
```

### 3b. Remove Old Imports
```js
// Remove:
import ProfileMenu from './components/ProfileMenu.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

// Add:
import AppSidebar from './components/AppSidebar.vue'
```

### 3c. Update Components List
```js
components: {
  AppSidebar,      // NEW
  FilterBar,
  ProfileDetailsModal,
  TasksModal
  // Remove: ProfileMenu, LanguageSwitcher
}
```

### 3d. Update Global CSS

**Add CSS custom properties:**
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

**Update .app layout:**
```css
.app {
  display: flex;
  flex-direction: row;  /* WAS: column */
  min-height: 100vh;
}
```

**Add .content-area:**
```css
.content-area {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  background: #f8fafc;
  overflow: hidden;
}
```

**Remove old nav CSS:**
- Delete: `.top-nav`, `.nav-container`, `.nav-tabs`, `.logo`, `.subtitle`

---

## Step 4: Update FilterBar (or Filter Component)

If FilterBar is sticky below the old header, update its positioning:

### 4a. Update Sticky Position
```css
/* In FilterBar.vue <style scoped> */
.filters-bar {
  position: sticky;
  top: 0;  /* WAS: 70px (height of old header) */
  z-index: 90;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
}
```

---

## Step 5: Fix Profile/Language Switcher Dropdowns

If your profile menu or language switcher has dropdown menus, ensure they open correctly in the sidebar context.

### 5a. Update Dropdown Positioning
```css
/* In ProfileMenu.vue or LanguageSwitcher.vue <style scoped> */
.dropdown-menu {
  position: absolute;
  bottom: calc(100% + 0.5rem);  /* Opens upward from footer */
  right: 0;
  /* ... rest of styles ... */
}
```

---

## Step 6: Ensure No View Components Need Changes

✅ **Good news:** All existing page views should work unchanged because:
- They rely on global classes (`.page-header`, `.card`, `.stat-card`, etc.)
- These classes are preserved in the new layout
- The content area still has the same max-width and padding

---

## Step 7: Test Responsive Behavior

### Desktop (≥1024px)
- Sidebar shows 240px expanded by default
- Navigation labels visible
- User can manually collapse

### Tablet (640px–1023px)
- Sidebar auto-collapses to 60px
- Icon-only mode enabled
- User can manually expand

### Mobile (<640px)
- Sidebar remains 60px
- Touch-friendly icon targets
- Full vertical space for content

### Manual Toggles
- Click chevron to toggle at any breakpoint
- Preference persists via localStorage

---

## Step 8: (Optional) Add Responsive Breakpoints via CSS

If you want additional breakpoint-specific adjustments:

```css
@media (max-width: 1024px) {
  .app-sidebar {
    width: 60px;
  }
}

@media (max-width: 640px) {
  .main-content {
    padding: 1rem;  /* Tighter padding on mobile */
  }
}
```

---

## Icon Implementation Guide

### Option A: Inline SVGs (Recommended)
Use inline SVG strings in the sidebar component:

```js
const getIcon = (name) => {
  const icons = {
    grid: '<svg viewBox="0 0 24 24" ... />',
    box: '<svg viewBox="0 0 24 24" ... />',
    // ... more icons
  }
  return icons[name] || ''
}

// Use in template:
<span class="nav-icon" v-html="getIcon(item.icon)"></span>
```

**Advantages:**
- No HTTP requests
- Automatic color inheritance via `currentColor`
- Small file size
- Easy to maintain

### Option B: Icon Library (Alternative)
Use a library like `feather-icons` or `lucide-vue-next`:

```js
import { IconName } from 'lucide-vue-next'

// Use in template:
<IconName class="nav-icon" />
```

**Advantages:**
- Thousands of icons available
- Consistent design
- Easy to swap icons

---

## Customization Points

### 1. Sidebar Width
```css
:root {
  --sidebar-width: 280px;  /* Wider sidebar */
  --sidebar-collapsed-width: 70px;  /* Wider icon-only */
}
```

### 2. Color Scheme
```css
:root {
  --color-primary: #3b82f6;  /* Different blue */
  --color-surface: #f5f5f5;  /* Off-white */
}
```

### 3. Collapse Breakpoint
In AppSidebar.vue:
```js
const TABLET_BREAKPOINT = 1280  /* Collapse later */
const MOBILE_BREAKPOINT = 768   /* Different mobile threshold */
```

### 4. Filters Location
- **Current:** Horizontal strip at top of content area
- **Alternative 1:** Move inside sidebar (vertical stack)
- **Alternative 2:** Move to a dedicated filter panel in content

---

## Troubleshooting

### Issue: Sidebar overlaps content
**Solution:** Check `.app` is `flex-direction: row` and `.content-area` has `flex: 1; min-width: 0`

### Issue: Content area is too narrow
**Solution:** Ensure `.main-content` doesn't have `max-width: 1600px; margin: auto` — let the parent `.content-area` handle width

### Issue: Dropdown menus appear off-screen
**Solution:** Use `bottom: calc(100% + 0.5rem)` for dropdowns in the footer area

### Issue: Responsive collapse not working
**Solution:** Verify `onMounted`/`onUnmounted` hooks are attached and window resize listener is active

### Issue: Filters don't appear
**Solution:** Check `<FilterBar />` is inside `.content-area`, not in the old header

---

## Checklist

- [ ] Created AppSidebar.vue with correct structure
- [ ] Updated App.vue template to use AppSidebar
- [ ] Updated App.vue imports and components list
- [ ] Added CSS custom properties to `:root`
- [ ] Changed `.app` to `flex-direction: row`
- [ ] Added `.content-area` styles
- [ ] Removed old `.top-nav`, `.logo`, `.nav-tabs` CSS
- [ ] Updated FilterBar sticky position to `top: 0`
- [ ] Fixed dropdown menu positioning (upward/sideways)
- [ ] Tested at desktop (≥1024px)
- [ ] Tested at tablet (640px–1023px) — auto-collapse
- [ ] Tested at mobile (<640px)
- [ ] Verified manual toggle works at all sizes
- [ ] Verified localStorage persistence
- [ ] Tested all navigation links work
- [ ] Verified profile menu opens correctly in sidebar

---

## Performance Considerations

- **Window resize listener:** Adds minimal overhead (debounced automatically by browser)
- **localStorage sync:** Single read on mount, single write per toggle
- **CSS transitions:** GPU-accelerated (will-change not needed for 0.2s transition)
- **Icon rendering:** Inline SVGs are fast; no asset loading

---

## Accessibility Notes

- Sidebar collapse button has `title` attribute for screen readers
- Navigation links have `:title` with full label when collapsed
- Active state uses both color AND left border (not color alone)
- Focus states match primary color for visibility
- Dropdown menus use semantic `<button>` elements

---

## Next Steps After Implementation

1. **Design System Documentation:** Create `docs/design-system.md` with color palette, spacing, typography, and component patterns
2. **Dark Mode:** Extend `:root` custom properties to include dark theme variants and implement `prefers-color-scheme` media query
3. **Mobile Menu:** Consider adding a slide-out menu or tab bar for very small screens
4. **Animations:** Add micro-interactions (hover states, transitions) for polish
5. **Accessibility Audit:** Run WCAG compliance check and fix any contrast/focus issues

---

## File Manifest

After following this skill, you should have modified or created:

```
client/src/
├── App.vue                    (MODIFIED: layout restructure)
├── components/
│   ├── AppSidebar.vue        (NEW: sidebar component)
│   ├── FilterBar.vue         (MODIFIED: sticky positioning)
│   ├── ProfileMenu.vue       (MODIFIED: dropdown position)
│   └── LanguageSwitcher.vue  (No changes — moved into sidebar)
└── views/
    └── *.vue                 (NO CHANGES: all views work as-is)

docs/
├── SKILL_REDESIGN_SAAS_UI.md (NEW: this guide)
└── design-system.md          (NEW: design tokens & patterns)
```

---

## Related Resources

- [Inventory Management App Architecture](./architecture.html) — Full system overview
- Design System — CSS tokens, color palette, typography, spacing
- Vue 3 Composition API — Official Vue docs
- Responsive Web Design Patterns — MDN

---

## Questions?

If this skill doesn't cover your use case:
- Need a different nav layout? → Adapt the grid/flex structure in `.content-area`
- Want persistent filters? → Move `FilterBar` into sidebar and stack vertically
- Need dark mode? → Extend `:root` custom properties with dark theme variants
