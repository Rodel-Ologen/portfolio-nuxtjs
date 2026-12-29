<script setup lang="ts">
const activeId = useState('activeId')
</script>

<template>
  <section class="flex-1 min-h-0 relative flex flex-col lg:flex-row items-center overflow-hidden">
    <div class="py-6 lg:py-0 max-w-xl z-10">
      <div class="space-y-2">
        <span class="text-[10px] md:text-xs font-bold tracking-[0.2em] uppercase text-[var(--color-violet)]">Frontend Developer · Vue & TypeScript</span>
        <h1 class="text-3xl md:text-4xl lg:text-5xl font-extrabold tracking-tight leading-[1.1] text-[var(--color-text)]">
          Turning ideas and designs into <span class="text-[var(--color-violet)]/80">clean, interactive</span> web apps.
        </h1>
      </div>
      <p class="text-sm md:text-base text-[var(--color-text)]/70 leading-relaxed mt-6">
        Frontend Developer with 2 years of experience building responsive web applications using Vue.js, TypeScript, and JavaScript. I specialize in turning Figma designs into production code, integrating APIs, and delivering smooth, reliable user experiences.
      </p>
      <div class="flex flex-wrap gap-4 pt-6">
        <button @click="activeId = 'projects'" class="inline-flex items-center justify-center px-6 py-3 rounded-xl bg-[var(--color-violet)] text-white font-semibold shadow-sm hover:opacity-90 transition-all transform hover:scale-[1.02]">
          Explore my work <span class="ml-2">→</span>
        </button>
        <button @click="activeId = 'about'" class="inline-flex items-center justify-center px-6 py-3 rounded-xl border border-[var(--color-text)]/10 bg-[var(--color-surface)] text-[var(--color-text)] font-semibold hover:bg-[var(--color-text)]/5 transition-all">
          About me
        </button>
      </div>
    </div>

    <div class="hidden lg:block lg:absolute lg:bottom-0 lg:right-0 lg:h-[92%] lg:max-h-full lg:w-auto pointer-events-none select-none">
      <img src="/profile.webp" alt="Profile" class="h-full w-auto object-contain object-bottom" />
    </div>
  </section>
</template>
