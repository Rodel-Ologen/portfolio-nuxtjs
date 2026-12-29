<script setup lang="ts">
import { Home, Briefcase, User, Mail, FileText } from 'lucide-vue-next'

const currentTheme = ref<'light' | 'dark'>('light')
const isMobileMenuOpen = ref(false)

function toggleTheme(theme: 'light' | 'dark') {
  currentTheme.value = theme
  if (import.meta.client) {
    document.documentElement.setAttribute('data-theme', theme)
    localStorage.setItem('theme', theme)
  }
}

onMounted(() => {
  if (import.meta.client) {
    const savedTheme = localStorage.getItem('theme') as 'light' | 'dark' | null
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches

    const theme = savedTheme || (prefersDark ? 'dark' : 'light')
    currentTheme.value = theme
    document.documentElement.setAttribute('data-theme', theme)
  }
})

const navItems = [
  { id: 'home', label: 'Home', icon: Home },
  { id: 'projects', label: 'Projects', icon: Briefcase },
  { id: 'about', label: 'About', icon: User },
  { id: 'contact', label: 'Contact', icon: Mail }
]

const activeId = defineModel<string>('modelValue', { default: 'home' })
</script>

<template>
  <!-- Mobile Header -->
  <header class="lg:hidden sticky top-0 z-50 w-full flex items-center justify-between p-4 bg-[var(--color-canvas)] border-b border-[var(--color-text)]/10">
    <div class="flex items-center gap-2">
      <div class="w-8 h-8 rounded-lg bg-[var(--color-violet)] flex items-center justify-center text-white font-bold">P</div>
      <span class="font-bold tracking-tight text-[var(--color-text)]">Portfolio</span>
    </div>

    <button @click="isMobileMenuOpen = !isMobileMenuOpen" class="p-2 text-[var(--color-text)]">
      <div v-if="!isMobileMenuOpen" class="space-y-1.5">
        <div class="w-6 h-0.5 bg-current"></div>
        <div class="w-6 h-0.5 bg-current"></div>
        <div class="w-6 h-0.5 bg-current"></div>
      </div>
      <div v-else class="relative w-6 h-6">
        <div class="absolute top-1/2 left-0 w-6 h-0.5 bg-current rotate-45"></div>
        <div class="absolute top-1/2 left-0 w-6 h-0.5 bg-current -rotate-45"></div>
      </div>
    </button>
  </header>

  <!-- Mobile Overlay Menu -->
  <Transition
    enter-active-class="transition duration-300 ease-out"
    enter-from-class="opacity-0 translate-y-4"
    enter-to-class="opacity-100 translate-y-0"
    leave-active-class="transition duration-200 ease-in"
    leave-from-class="opacity-100 translate-y-0"
    leave-to-class="opacity-0 translate-y-4"
  >
    <div v-if="isMobileMenuOpen" class="lg:hidden fixed inset-0 z-40 bg-[var(--color-canvas)] flex flex-col p-8 pt-24 space-y-8">
      <nav class="space-y-2">
        <button
          v-for="item in navItems"
          :key="item.id"
          @click="isMobileMenuOpen = false; activeId = item.id"
          :class="[
            'w-full flex items-center gap-4 px-4 py-3 rounded-xl text-lg font-bold transition-all',
            activeId === item.id ? 'text-[var(--color-violet)] bg-[var(--color-violet)]/10' : 'text-[var(--color-text)]'
          ]"
        >
          <component :is="item.icon" class="w-5 h-5" />
          <span>{{ item.label }}</span>
        </button>
      </nav>

      <div class="pt-8 border-t border-[var(--color-text)]/10 space-y-4">
        <a
          href="/resume.pdf"
          target="_blank"
          rel="noopener"
          class="flex items-center gap-3 p-3 bg-[var(--color-violet)]/10 rounded-xl font-bold text-[var(--color-text)]"
        >
          <FileText class="w-5 h-5 text-[var(--color-violet)]" />
          <span>Resume</span>
        </a>

        <span class="text-[10px] font-bold tracking-widest uppercase text-[var(--color-text)]/50">Appearance</span>
        <div class="grid grid-cols-2 p-1 bg-[var(--color-text)]/5 rounded-xl border border-[var(--color-text)]/10">
          <button @click="toggleTheme('light')" :class="['py-3 text-sm font-medium rounded-lg transition-all', currentTheme === 'light' ? 'bg-[var(--color-surface)] text-[var(--color-text)] shadow-sm' : 'text-[var(--color-text)]/60']">Light</button>
          <button @click="toggleTheme('dark')" :class="['py-3 text-sm font-medium rounded-lg transition-all', currentTheme === 'dark' ? 'bg-[var(--color-surface)] text-[var(--color-text)] shadow-sm' : 'text-[var(--color-text)]/60']">Dark</button>
        </div>
      </div>
    </div>
  </Transition>

  <!-- Desktop Sidebar -->
  <aside class="hidden lg:flex w-72 h-screen sticky top-0 flex-col justify-between p-8 border-r border-[var(--color-text)]/10 bg-[var(--color-canvas)] select-none">
    <div class="space-y-12">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-[var(--color-violet)] flex items-center justify-center text-white text-xl font-bold">P</div>
        <div>
          <span class="text-[10px] font-bold tracking-[0.2em] uppercase text-[var(--color-text)]/40 leading-none">Sidebar</span>
          <h2 class="text-xl font-bold tracking-tight text-[var(--color-text)]">Portfolio</h2>
        </div>
      </div>

      <nav class="space-y-2">
        <button
          v-for="item in navItems"
          :key="item.id"
          @click="activeId = item.id"
          :class="[
            'w-full flex items-center gap-4 px-4 py-3 rounded-xl text-sm font-semibold transition-all group',
            activeId === item.id
              ? 'bg-[var(--color-violet)] text-white shadow-md'
              : 'text-[var(--color-text)]/60 hover:text-[var(--color-text)] hover:bg-[var(--color-text)]/5'
          ]"
        >
          <component :is="item.icon" :class="['w-4 h-4 transition-opacity', activeId === item.id ? 'opacity-100' : 'opacity-60 group-hover:opacity-100']" />
          <span>{{ item.label }}</span>
        </button>
      </nav>
    </div>

      <div class="space-y-4">
        <a
          href="/resume.pdf"
          target="_blank"
          rel="noopener"
          class="flex items-center gap-3 p-3 bg-[var(--color-violet)]/5 border border-[var(--color-violet)]/10 rounded-2xl hover:bg-[var(--color-violet)]/10 transition-colors group"
        >
          <div class="w-8 h-8 rounded-xl bg-[var(--color-violet)]/10 text-[var(--color-violet)] flex items-center justify-center group-hover:bg-[var(--color-violet)] group-hover:text-white transition-colors">
            <FileText class="w-4 h-4" />
          </div>
          <div>
            <p class="text-[10px] text-[var(--color-violet)] font-bold uppercase tracking-widest leading-none">Resume</p>
            <p class="text-xs text-[var(--color-text)]/80 font-semibold mt-0.5">View / Download</p>
          </div>
        </a>

        <div class="space-y-3 pt-6 border-t border-[var(--color-text)]/10">
        <span class="text-[10px] font-bold tracking-widest uppercase text-[var(--color-text)]/50">Appearance</span>
        <div class="grid grid-cols-2 p-1 bg-[var(--color-text)]/5 rounded-xl border border-[var(--color-text)]/10">
          <button
            @click="toggleTheme('light')"
            :class="[
              'py-2 text-xs font-medium rounded-lg transition-all',
              currentTheme === 'light' ? 'bg-[var(--color-surface)] text-[var(--color-text)] shadow-sm font-bold' : 'text-[var(--color-text)]/60 hover:text-[var(--color-text)]'
            ]"
          >
            Light
          </button>
          <button
            @click="toggleTheme('dark')"
            :class="[
              'py-2 text-xs font-medium rounded-lg transition-all',
              currentTheme === 'dark' ? 'bg-[var(--color-surface)] text-[var(--color-text)] shadow-sm font-bold' : 'text-[var(--color-text)]/60 hover:text-[var(--color-text)]'
            ]"
          >
            Dark
          </button>
        </div>
      </div>
    </div>
  </aside>
</template>
