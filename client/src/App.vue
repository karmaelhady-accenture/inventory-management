<template>
  <div class="app" :class="{ 'sidebar-collapsed': isCollapsed }">
    <!-- Slim top bar: only visible below 900px, hosts the drawer toggle -->
    <div class="mobile-bar">
      <button
        class="menu-button"
        type="button"
        :aria-label="t('nav.openMenu')"
        :aria-expanded="isSidebarOpen ? 'true' : 'false'"
        aria-controls="app-sidebar"
        ref="menuButtonRef"
        @click="isSidebarOpen = true"
      >
        <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true">
          <path d="M4 6h16M4 12h16M4 18h16" />
        </svg>
      </button>
      <span class="mobile-title">{{ t('nav.companyName') }}</span>
    </div>

    <div
      v-if="isSidebarOpen"
      class="sidebar-backdrop"
      @click="isSidebarOpen = false"
    ></div>

    <!-- Dialog semantics only while the drawer is a modal (below 900px, open);
         on desktop it stays a plain landmark -->
    <aside
      id="app-sidebar"
      class="sidebar"
      :class="{ open: isSidebarOpen }"
      :role="isDrawerModal ? 'dialog' : null"
      :aria-modal="isDrawerModal ? 'true' : null"
      :aria-label="isDrawerModal ? t('nav.mainNavigation') : null"
    >
      <div class="sidebar-brand">
        <div class="logo">
          <h1>{{ t('nav.companyName') }}</h1>
          <span class="subtitle">{{ t('nav.subtitle') }}</span>
        </div>
        <button
          class="sidebar-close"
          type="button"
          :aria-label="t('nav.closeMenu')"
          ref="closeButtonRef"
          @click="isSidebarOpen = false"
        >
          <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true">
            <path d="M6 6l12 12M18 6L6 18" />
          </svg>
        </button>
        <button
          class="sidebar-toggle"
          type="button"
          :aria-label="isCollapsed ? t('nav.expandSidebar') : t('nav.collapseSidebar')"
          :aria-expanded="isCollapsed ? 'false' : 'true'"
          @click="isCollapsed = !isCollapsed"
        >
          <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path v-if="!isCollapsed" d="M15 6l-6 6 6 6" />
            <path v-else d="M9 6l6 6-6 6" />
          </svg>
        </button>
      </div>

      <nav class="sidebar-nav" :aria-label="t('nav.mainNavigation')">
        <router-link to="/" :title="isCollapsed ? t('nav.overview') : null" :class="{ active: $route.path === '/' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="3" width="7" height="9" rx="1"/><rect x="14" y="3" width="7" height="5" rx="1"/><rect x="14" y="12" width="7" height="9" rx="1"/><rect x="3" y="16" width="7" height="5" rx="1"/></svg>
          <span>{{ t('nav.overview') }}</span>
        </router-link>
        <router-link to="/inventory" :title="isCollapsed ? t('nav.inventory') : null" :class="{ active: $route.path === '/inventory' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 8l-9-5-9 5 9 5 9-5z"/><path d="M3 8v8l9 5 9-5V8"/><path d="M12 13v8"/></svg>
          <span>{{ t('nav.inventory') }}</span>
        </router-link>
        <router-link to="/orders" :title="isCollapsed ? t('nav.orders') : null" :class="{ active: $route.path === '/orders' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9 4h6a1 1 0 011 1v1H8V5a1 1 0 011-1z"/><path d="M8 6H6a1 1 0 00-1 1v13a1 1 0 001 1h12a1 1 0 001-1V7a1 1 0 00-1-1h-2"/><path d="M9 12h6M9 16h4"/></svg>
          <span>{{ t('nav.orders') }}</span>
        </router-link>
        <router-link to="/spending" :title="isCollapsed ? t('nav.finance') : null" :class="{ active: $route.path === '/spending' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M14.5 9.5c-.5-.9-1.4-1.3-2.5-1.3-1.4 0-2.5.7-2.5 1.8 0 2.4 5 1.2 5 3.7 0 1.1-1.1 1.8-2.5 1.8-1.1 0-2.1-.5-2.5-1.4M12 6.5v1.7M12 15.8v1.7"/></svg>
          <span>{{ t('nav.finance') }}</span>
        </router-link>
        <router-link to="/demand" :title="isCollapsed ? t('nav.demandForecast') : null" :class="{ active: $route.path === '/demand' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 17l6-6 4 4 8-8"/><path d="M15 7h6v6"/></svg>
          <span>{{ t('nav.demandForecast') }}</span>
        </router-link>
        <router-link to="/reports" :title="isCollapsed ? t('nav.reports') : null" :class="{ active: $route.path === '/reports' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M14 3H7a2 2 0 00-2 2v14a2 2 0 002 2h10a2 2 0 002-2V8l-5-5z"/><path d="M14 3v5h5M9 13h6M9 17h6"/></svg>
          <span>{{ t('nav.reports') }}</span>
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <LanguageSwitcher />
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <div class="content-column">
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, onBeforeUnmount, computed, watch, nextTick } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])

    // Off-canvas drawer state (only meaningful below 900px; CSS ignores it above)
    const isSidebarOpen = ref(false)
    const route = useRoute()
    // Close the drawer after navigating so it never covers the new page
    watch(() => route.path, () => { isSidebarOpen.value = false })

    // Tracks the drawer breakpoint (matches the CSS max-width: 899px)
    const mobileQuery = typeof window !== 'undefined' && window.matchMedia
      ? window.matchMedia('(max-width: 899px)')
      : null
    const isMobile = ref(mobileQuery ? mobileQuery.matches : false)
    const syncMobile = (e) => { isMobile.value = e.matches }
    if (mobileQuery) mobileQuery.addEventListener('change', syncMobile)

    // Drawer acts as a modal dialog only below 900px while open
    const isDrawerModal = computed(() => isMobile.value && isSidebarOpen.value)

    const menuButtonRef = ref(null)
    const closeButtonRef = ref(null)

    // Move focus into the drawer on open and back to the menu button on close.
    // nextTick: wait for the DOM update (drawer becomes visible immediately on open).
    watch(isSidebarOpen, async (open) => {
      if (!isMobile.value) return
      await nextTick()
      const target = open ? closeButtonRef.value : menuButtonRef.value
      if (target) target.focus()
    })

    // Escape closes the drawer; skip when a modal is open on top so one
    // keypress doesn't close both
    const onKeydown = (e) => {
      if (e.key === 'Escape' && isDrawerModal.value && !showProfileDetails.value && !showTasks.value) {
        isSidebarOpen.value = false
      }
    }
    onMounted(() => window.addEventListener('keydown', onKeydown))

    // Icons-only rail. Defaults to collapsed on smaller desktop widths (<1200px)
    // and re-syncs when the viewport crosses that breakpoint; the toggle button
    // overrides it until the next crossing. Below 900px the drawer ignores it.
    const compactQuery = typeof window !== 'undefined' && window.matchMedia
      ? window.matchMedia('(max-width: 1199px)')
      : null
    const isCollapsed = ref(compactQuery ? compactQuery.matches : false)
    const syncCollapsed = (e) => { isCollapsed.value = e.matches }
    if (compactQuery) compactQuery.addEventListener('change', syncCollapsed)
    onBeforeUnmount(() => {
      if (compactQuery) compactQuery.removeEventListener('change', syncCollapsed)
      if (mobileQuery) mobileQuery.removeEventListener('change', syncMobile)
      window.removeEventListener('keydown', onKeydown)
    })

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    onMounted(loadTasks)

    return {
      t,
      showProfileDetails,
      showTasks,
      isSidebarOpen,
      isCollapsed,
      isDrawerModal,
      menuButtonRef,
      closeButtonRef,
      tasks,
      addTask,
      deleteTask,
      toggleTask
    }
  }
}
</script>

<style>
/* Design tokens: values mirror the previous slate palette */
:root {
  --color-text: #1e293b;
  --color-text-strong: #0f172a;
  --color-text-muted: #64748b;
  --color-text-subtle: #475569;
  --color-text-body: #334155;
  --color-border: #e2e8f0;
  --color-border-strong: #cbd5e1;
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-hover: #f1f5f9;
  --color-row-border: #f1f5f9;
  --color-accent: #2563eb;
  --color-accent-dark: #1e40af;
  --color-accent-soft: #eff6ff;

  --color-success: #059669;
  --color-success-bg: #d1fae5;
  --color-success-text: #065f46;
  --color-warning: #ea580c;
  --color-warning-bg: #fed7aa;
  --color-warning-text: #92400e;
  --color-danger: #dc2626;
  --color-danger-bg: #fecaca;
  --color-danger-text: #991b1b;
  --color-danger-soft: #fef2f2;
  --color-info-bg: #dbeafe;
  --color-info-text: #1e40af;
  --color-stable-bg: #e0e7ff;
  --color-stable-text: #3730a3;

  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;

  --radius-sm: 6px;
  --radius-md: 10px;

  --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.05);
  --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.06);
  --shadow-popover: 0 10px 25px rgba(15, 23, 42, 0.1);

  --sidebar-width: 240px;
  --mobile-bar-height: 56px;
  --content-max-width: 1440px;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: var(--color-bg);
  color: var(--color-text);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.app {
  min-height: 100vh;
}

/* Sidebar: fixed on the left. z-index 100 sits below modals (1000/2000) */
.sidebar {
  position: fixed;
  top: 0;
  left: 0;
  bottom: 0;
  width: var(--sidebar-width);
  display: flex;
  flex-direction: column;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  z-index: 100;
}

.sidebar-brand {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  padding: var(--space-6) var(--space-4) var(--space-4);
}

.logo {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.logo h1 {
  font-size: 1.125rem;
  font-weight: 700;
  color: var(--color-text-strong);
  letter-spacing: -0.025em;
}

.subtitle {
  font-size: 0.75rem;
  color: var(--color-text-muted);
  font-weight: 400;
}

.sidebar-close {
  display: none;
  background: none;
  border: none;
  color: var(--color-text-muted);
  cursor: pointer;
  padding: var(--space-1);
  border-radius: var(--radius-sm);
}

.sidebar-nav {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  padding: var(--space-2) var(--space-3);
  overflow-y: auto;
}

.sidebar-nav a {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: 10px var(--space-3);
  color: var(--color-text-muted);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.938rem;
  border-radius: var(--radius-sm);
  transition: background 0.15s ease, color 0.15s ease;
}

.sidebar-nav a:hover {
  color: var(--color-text-strong);
  background: var(--color-hover);
}

/* Active = filled background + accent text (no underline) */
.sidebar-nav a.active,
.sidebar-nav a[aria-current='page'] {
  color: var(--color-accent);
  background: var(--color-accent-soft);
}

.nav-icon {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
}

.sidebar-footer {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  padding: var(--space-3);
  border-top: 1px solid var(--color-border);
}

/* Content column offsets the fixed sidebar */
.content-column {
  margin-left: var(--sidebar-width);
  min-width: 0;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main-content {
  flex: 1;
  width: 100%;
  max-width: var(--content-max-width);
  padding: var(--space-6) var(--space-8);
}

.sidebar-toggle {
  display: inline-flex;
  background: none;
  border: none;
  color: var(--color-text-muted);
  cursor: pointer;
  padding: var(--space-1);
  border-radius: var(--radius-sm);
}

.sidebar-toggle:hover {
  background: var(--color-hover);
  color: var(--color-text-strong);
}

.sidebar {
  transition: width 0.2s ease;
}

.content-column {
  transition: margin-left 0.2s ease;
}

/* Icons-only mode (desktop only; the drawer below 900px is always full width).
   Text is visually hidden rather than display:none so links keep accessible names. */
@media (min-width: 900px) {
  .app.sidebar-collapsed {
    --sidebar-width: 72px;
  }

  .sidebar-collapsed .sidebar-brand {
    flex-direction: column;
    align-items: center;
    gap: var(--space-2);
    padding: var(--space-4) var(--space-2);
  }

  .sidebar-collapsed .logo {
    display: none;
  }

  .sidebar-collapsed .sidebar-nav {
    padding: var(--space-2);
  }

  .sidebar-collapsed .sidebar-nav a {
    justify-content: center;
    padding: 10px 0;
  }

  .sidebar-collapsed .sidebar-nav a span {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0 0 0 0);
    white-space: nowrap;
  }

  .sidebar-collapsed .sidebar-footer {
    padding: var(--space-2);
    align-items: center;
  }

  /* Footer triggers shrink to icon/avatar only */
  .sidebar-collapsed .language-label,
  .sidebar-collapsed .profile-name,
  .sidebar-collapsed .sidebar-footer .chevron {
    display: none;
  }

  .sidebar-collapsed .sidebar-footer .language-button,
  .sidebar-collapsed .sidebar-footer .profile-button {
    justify-content: center;
    padding: var(--space-2);
    width: auto;
  }
}

@media (max-width: 899px) {
  .sidebar-toggle {
    display: none;
  }
}

/* Mobile bar + backdrop are hidden on desktop */
.mobile-bar,
.sidebar-backdrop {
  display: none;
}

@media (max-width: 899px) {
  /* Sidebar becomes an off-canvas drawer */
  .sidebar {
    transform: translateX(-100%);
    /* Hidden while closed so it is skipped by keyboard and screen readers.
       On close the visibility change waits for the slide-out to finish. */
    visibility: hidden;
    transition: transform 0.2s ease, visibility 0s linear 0.2s;
    z-index: 200;
  }

  .sidebar.open {
    visibility: visible;
    /* No delay when opening so the slide-in is visible */
    transition: transform 0.2s ease, visibility 0s;
    transform: translateX(0);
    box-shadow: var(--shadow-popover);
  }

  .sidebar-close {
    display: inline-flex;
  }

  .sidebar-backdrop {
    display: block;
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.4);
    z-index: 150;
  }

  .mobile-bar {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    position: sticky;
    top: 0;
    height: var(--mobile-bar-height);
    padding: 0 var(--space-4);
    background: var(--color-surface);
    border-bottom: 1px solid var(--color-border);
    z-index: 95;
  }

  .menu-button {
    display: inline-flex;
    padding: var(--space-2);
    background: none;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-sm);
    color: var(--color-text-subtle);
    cursor: pointer;
  }

  .mobile-title {
    font-weight: 700;
    color: var(--color-text-strong);
  }

  .content-column {
    margin-left: 0;
    min-height: calc(100vh - var(--mobile-bar-height));
  }

  .main-content {
    padding: var(--space-4);
  }
}

.page-header {
  margin-bottom: var(--space-6);
}

.page-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--color-text-strong);
  margin-bottom: 6px;
  letter-spacing: -0.025em;
}

.page-header p {
  color: var(--color-text-muted);
  font-size: 0.938rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: var(--space-4);
  margin-bottom: var(--space-6);
}

.stat-card {
  background: var(--color-surface);
  padding: var(--space-6);
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
  transition: all 0.2s ease;
}

.stat-card:hover {
  border-color: var(--color-border-strong);
  box-shadow: var(--shadow-md);
}

.stat-label {
  color: var(--color-text-muted);
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 10px;
}

.stat-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: var(--color-text-strong);
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value {
  color: var(--color-warning);
}

.stat-card.success .stat-value {
  color: var(--color-success);
}

.stat-card.danger .stat-value {
  color: var(--color-danger);
}

.stat-card.info .stat-value {
  color: var(--color-accent);
}

.card {
  background: var(--color-surface);
  border-radius: var(--radius-md);
  padding: var(--space-6);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
  margin-bottom: var(--space-6);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--space-4);
  padding-bottom: 14px;
  border-bottom: 1px solid var(--color-border);
}

.card-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: var(--color-text-strong);
  letter-spacing: -0.025em;
}

.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: var(--color-bg);
  border-top: 1px solid var(--color-border);
  border-bottom: 1px solid var(--color-border);
}

th {
  text-align: left;
  padding: var(--space-2) var(--space-3);
  font-weight: 600;
  color: var(--color-text-subtle);
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: var(--space-2) var(--space-3);
  border-top: 1px solid var(--color-row-border);
  color: var(--color-text-body);
  font-size: 0.875rem;
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: var(--color-bg);
}

.badge {
  display: inline-block;
  padding: 5px var(--space-3);
  border-radius: var(--radius-sm);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success,
.badge.increasing {
  background: var(--color-success-bg);
  color: var(--color-success-text);
}

.badge.warning,
.badge.medium {
  background: var(--color-warning-bg);
  color: var(--color-warning-text);
}

.badge.danger,
.badge.decreasing,
.badge.high {
  background: var(--color-danger-bg);
  color: var(--color-danger-text);
}

.badge.info,
.badge.low {
  background: var(--color-info-bg);
  color: var(--color-info-text);
}

.badge.stable {
  background: var(--color-stable-bg);
  color: var(--color-stable-text);
}

.loading {
  text-align: center;
  padding: 3rem;
  color: var(--color-text-muted);
  font-size: 0.938rem;
}

.error {
  background: var(--color-danger-soft);
  border: 1px solid var(--color-danger-bg);
  color: var(--color-danger-text);
  padding: var(--space-4);
  border-radius: 8px;
  margin: var(--space-4) 0;
  font-size: 0.938rem;
}
</style>
