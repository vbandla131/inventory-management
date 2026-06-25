<template>
  <aside class="app-sidebar" :class="{ collapsed }">
    <!-- HEADER: Logo + Collapse Button -->
    <div class="sidebar-header">
      <div class="sidebar-logo-icon">VD</div>
      <span class="sidebar-logo-text">Catalyst</span>
      <button
        class="collapse-btn"
        @click="toggleCollapse"
        :title="collapsed ? 'Expand' : 'Collapse'"
      >
        <span class="collapse-icon" :class="{ 'is-collapsed': collapsed }" v-html="chevronSvg"></span>
      </button>
    </div>

    <!-- NAV: 7 Router Links with Icons -->
    <nav class="sidebar-nav">
      <router-link
        v-for="item in NAV_ITEMS"
        :key="item.path"
        :to="item.path"
        :class="{ active: isActive(item.path) }"
        :title="collapsed ? (item.labelKey ? t(item.labelKey) : item.label) : ''"
      >
        <span class="nav-icon" v-html="getIcon(item.icon)"></span>
        <span class="nav-label">{{ item.labelKey ? t(item.labelKey) : item.label }}</span>
      </router-link>
    </nav>

    <!-- FOOTER: Language Switcher + Profile Menu -->
    <div class="sidebar-footer">
      <LanguageSwitcher />
      <ProfileMenu
        @show-profile-details="emit('show-profile-details')"
        @show-tasks="emit('show-tasks')"
      />
    </div>
  </aside>
</template>

<script>
import { ref, watch, onMounted, onUnmounted, computed } from 'vue'
import { useRoute } from 'vue-router'
import { useI18n } from '../composables/useI18n'
import LanguageSwitcher from './LanguageSwitcher.vue'
import ProfileMenu from './ProfileMenu.vue'

const NAV_ITEMS = [
  { path: '/', labelKey: 'nav.overview', icon: 'grid' },
  { path: '/inventory', labelKey: 'nav.inventory', icon: 'box' },
  { path: '/orders', labelKey: 'nav.orders', icon: 'clipboard' },
  { path: '/spending', labelKey: 'nav.finance', icon: 'dollar' },
  { path: '/demand', labelKey: 'nav.demandForecast', icon: 'trending' },
  { path: '/reports', labelKey: null, label: 'Reports', icon: 'chart' },
  { path: '/restocking', labelKey: 'nav.restocking', icon: 'refresh' },
]

export default {
  name: 'AppSidebar',
  components: {
    LanguageSwitcher,
    ProfileMenu
  },
  setup(props, { emit }) {
    const { t } = useI18n()
    const route = useRoute()

    const isActive = (path) => {
      if (path === '/') {
        return route.path === '/'
      }
      return route.path === path
    }

    // Responsive breakpoints
    const TABLET_BREAKPOINT = 1024
    const MOBILE_BREAKPOINT = 640

    // Track window width for responsive behavior
    const windowWidth = ref(typeof window !== 'undefined' ? window.innerWidth : 1200)

    // Determine if sidebar should auto-collapse based on screen width
    const shouldAutoCollapse = computed(() => {
      return windowWidth.value < TABLET_BREAKPOINT
    })

    // Track if user has manually toggled collapse (to override auto-collapse)
    const userManuallyToggled = ref(false)

    // Initialize collapsed state from localStorage or auto-collapse based on window width
    const collapsed = ref((() => {
      const stored = localStorage.getItem('sidebar-collapsed')
      if (stored !== null) {
        userManuallyToggled.value = true
        return stored === 'true'
      }
      // Auto-collapse on smaller screens if no user preference
      return shouldAutoCollapse.value
    })())

    const toggleCollapse = () => {
      collapsed.value = !collapsed.value
      userManuallyToggled.value = true
    }

    // Handle window resize for responsive behavior
    const handleResize = () => {
      windowWidth.value = window.innerWidth
      // Auto-collapse on smaller screens if user hasn't manually toggled
      if (!userManuallyToggled.value) {
        collapsed.value = shouldAutoCollapse.value
      }
    }

    // Sync collapsed state to localStorage
    watch(collapsed, (val) => {
      localStorage.setItem('sidebar-collapsed', String(val))
    })

    // Attach/detach window resize listener
    onMounted(() => {
      window.addEventListener('resize', handleResize)
    })

    onUnmounted(() => {
      window.removeEventListener('resize', handleResize)
    })

    // Inline SVG icon helper
    const getIcon = (name) => {
      const icons = {
        grid: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg>',
        box: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M21 8L12 3 3 8v8l9 5 9-5V8z"/><polyline points="3.27 6.96 12 12.01 20.73 6.96"/><line x1="12" y1="22.08" x2="12" y2="12"/></svg>',
        clipboard: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"/><rect x="8" y="2" width="8" height="4" rx="1"/><line x1="9" y1="12" x2="15" y2="12"/><line x1="9" y1="16" x2="13" y2="16"/></svg>',
        dollar: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M14.5 9a2.5 2.5 0 0 0-5 0c0 3 5 3 5 6a2.5 2.5 0 0 1-5 0"/><line x1="12" y1="6.5" x2="12" y2="7.5"/><line x1="12" y1="16.5" x2="12" y2="17.5"/></svg>',
        trending: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 7 13.5 15.5 8.5 10.5 2 17"/><polyline points="16 7 22 7 22 13"/></svg>',
        chart: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="12" width="4" height="9" rx="0.5"/><rect x="10" y="7" width="4" height="14" rx="0.5"/><rect x="17" y="3" width="4" height="18" rx="0.5"/></svg>',
        refresh: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M1 4v6h6"/><path d="M23 20v-6h-6"/><path d="M20.49 9A9 9 0 0 0 5.64 5.64L1 10M23 14l-4.64 4.36A9 9 0 0 1 3.51 15"/></svg>',
      }
      return icons[name] || ''
    }

    const chevronSvg = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" width="16" height="16"><polyline points="15 18 9 12 15 6"/></svg>'

    return {
      t,
      route,
      NAV_ITEMS,
      isActive,
      collapsed,
      toggleCollapse,
      windowWidth,
      shouldAutoCollapse,
      getIcon,
      chevronSvg,
      emit
    }
  }
}
</script>

<style scoped>
.app-sidebar {
  width: 240px;
  display: flex;
  flex-direction: column;
  position: sticky;
  top: 0;
  height: 100vh;
  background: #ffffff;
  border-right: 1px solid #e2e8f0;
  z-index: 100;
  transition: width 0.2s ease;
  flex-shrink: 0;
  overflow: hidden;
}

.app-sidebar.collapsed {
  width: 60px;
}

/* HEADER */
.sidebar-header {
  display: flex;
  flex-direction: row;
  align-items: center;
  height: 64px;
  border-bottom: 1px solid #e2e8f0;
  padding: 0 1rem;
  gap: 0.75rem;
  flex-shrink: 0;
}

.sidebar-logo-icon {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: linear-gradient(135deg, #2563eb 0%, #1e40af 100%);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.688rem;
  font-weight: 700;
  letter-spacing: 0.025em;
  flex-shrink: 0;
}

.sidebar-logo-text {
  flex: 1;
  font-size: 0.938rem;
  font-weight: 700;
  color: #0f172a;
  white-space: nowrap;
  overflow: hidden;
  transition: opacity 0.15s ease;
}

.app-sidebar.collapsed .sidebar-logo-text {
  display: none;
}

.collapse-btn {
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  color: #64748b;
  flex-shrink: 0;
  transition: background 0.15s ease, color 0.15s ease;
  padding: 0;
}

.collapse-btn:hover {
  background: #f1f5f9;
  color: #0f172a;
}

.collapse-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.2s ease;
}

.collapse-icon.is-collapsed {
  transform: rotate(180deg);
}

/* NAV */
.sidebar-nav {
  flex: 1;
  overflow-y: auto;
  padding: 0.5rem 0;
}

.sidebar-nav a {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 0.75rem;
  padding: 0.625rem 1rem;
  margin: 2px 0.5rem;
  border-radius: 6px;
  color: #64748b;
  font-size: 0.938rem;
  font-weight: 500;
  border-left: 3px solid transparent;
  cursor: pointer;
  text-decoration: none;
  transition: all 0.15s ease;
  white-space: nowrap;
}

.sidebar-nav a:hover {
  color: #0f172a;
  background: #f1f5f9;
}

.sidebar-nav a.active,
.sidebar-nav a.router-link-exact-active {
  color: #2563eb;
  background: #eff6ff;
  border-left-color: #2563eb;
  font-weight: 600;
}

.nav-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  width: 20px;
  height: 20px;
}

.nav-icon :deep(svg) {
  width: 20px;
  height: 20px;
}

.nav-label {
  flex: 1;
  white-space: nowrap;
  overflow: hidden;
}

/* Collapsed nav */
.app-sidebar.collapsed .sidebar-nav a {
  justify-content: center;
  padding: 0.625rem;
  border-left-color: transparent;
  margin: 2px 0.5rem;
  gap: 0;
}

.app-sidebar.collapsed .sidebar-nav a.active,
.app-sidebar.collapsed .sidebar-nav a.router-link-exact-active {
  border-left-color: transparent;
  background: #eff6ff;
}

.app-sidebar.collapsed .nav-label {
  display: none;
}

/* FOOTER */
.sidebar-footer {
  border-top: 1px solid #e2e8f0;
  padding: 0.75rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  flex-shrink: 0;
}

/* Override LanguageSwitcher in sidebar context */
.sidebar-footer :deep(.language-button) {
  width: 100%;
  justify-content: flex-start;
  background: transparent;
  border: none;
  padding: 0.5rem 0.625rem;
  border-radius: 6px;
  font-size: 0.875rem;
}

.sidebar-footer :deep(.language-button):hover {
  background: #f1f5f9;
  border-color: transparent;
}

/* Override ProfileMenu in sidebar context */
.sidebar-footer :deep(.profile-button) {
  width: 100%;
  justify-content: flex-start;
  background: transparent;
  border: none;
  padding: 0.5rem 0.625rem;
  border-radius: 6px;
}

.sidebar-footer :deep(.profile-button):hover {
  background: #f1f5f9;
  border-color: transparent;
}

/* Collapsed footer: icon-only mode */
.app-sidebar.collapsed .sidebar-footer {
  align-items: center;
  padding: 0.75rem 0.5rem;
}

.app-sidebar.collapsed .sidebar-footer :deep(.language-label),
.app-sidebar.collapsed .sidebar-footer :deep(.chevron) {
  display: none;
}

.app-sidebar.collapsed .sidebar-footer :deep(.language-button) {
  justify-content: center;
  padding: 0.5rem;
  width: 40px;
}

.app-sidebar.collapsed .sidebar-footer :deep(.profile-name),
.app-sidebar.collapsed .sidebar-footer :deep(.profile-button .chevron) {
  display: none;
}

.app-sidebar.collapsed .sidebar-footer :deep(.profile-button) {
  justify-content: center;
  padding: 0.5rem;
  width: 40px;
}

/* Dropdown menus should open upward from the footer area */
.sidebar-footer :deep(.dropdown-menu) {
  bottom: calc(100% + 0.5rem);
  top: auto;
  left: 0;
  right: auto;
}
</style>
