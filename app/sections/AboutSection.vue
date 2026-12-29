<script setup lang="ts">
const activeId = useState('activeId')
</script>

<template>
  <section class="space-y-12 py-8">
    <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
      <div class="space-y-6">
        <h2 class="text-4xl font-bold tracking-tight text-[var(--color-text)]">About me</h2>
        <p class="text-lg text-[var(--color-text)]/70 leading-relaxed">
          I turn ideas into thoughtful, interactive experiences for the web. My focus is on writing clean, maintainable code that scales.
        </p>
        <p class="text-lg text-[var(--color-text)]/70 leading-relaxed">
          With 2 years of experience in frontend development, I specialize in building complex applications using modern technologies like Nuxt, Vue, and Tailwind CSS.
        </p>
      </div>
      <div class="space-y-6">
        <h2 class="text-4xl font-bold tracking-tight text-[var(--color-text)]">Tech stack</h2>
        <div class="flex flex-wrap gap-3">
          <span v-for="tool in ['Nuxt', 'Vue', 'TypeScript', 'Tailwind CSS', 'GSAP', 'Figma', 'Node.js', 'PostgreSQL']" :key="tool" class="px-4 py-2 bg-[var(--color-surface)] border border-[var(--color-text)]/10 rounded-xl text-sm font-semibold shadow-sm">
            {{ tool }}
          </span>
        </div>
      </div>
    </div>
  </section>
</template>
