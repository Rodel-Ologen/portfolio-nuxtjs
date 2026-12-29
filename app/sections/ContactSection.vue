<script setup lang="ts">
const activeId = useState('activeId')
</script>

<template>
  <section class="flex flex-col items-center justify-center text-center space-y-8 py-8">
    <div class="space-y-4">
      <h2 class="text-5xl md:text-6xl font-bold tracking-tight text-[var(--color-text)]">Let's work together.</h2>
      <p class="text-xl text-[var(--color-text)]/70 max-w-2xl mx-auto">
        I'm currently available for new projects and collaborations. If you have an idea you'd like to bring to life, feel free to reach out.
      </p>
    </div>
    <div class="flex flex-wrap justify-center gap-6 pt-4">
      <a href="mailto:hello@example.com" class="inline-flex items-center justify-center px-8 py-4 rounded-2xl bg-[var(--color-violet)] text-white text-lg font-bold shadow-lg hover:opacity-90 transition-all transform hover:scale-[1.05]">
        Send an email
      </a>
      <div class="flex items-center gap-6">
        <a href="https://www.linkedin.com/in/rodel-ologen95/" target="_blank" rel="noopener" class="text-sm font-bold text-[var(--color-text)]/60 hover:text-[var(--color-violet)] transition-colors">LinkedIn</a>
        <a href="https://github.com/Rodel-Ologen" target="_blank" rel="noopener" class="text-sm font-bold text-[var(--color-text)]/60 hover:text-[var(--color-violet)] transition-colors">GitHub</a>
        <a href="/resume.pdf" target="_blank" rel="noopener" class="text-sm font-bold text-[var(--color-text)]/60 hover:text-[var(--color-violet)] transition-colors">Resume</a>
      </div>
    </div>
  </section>
</template>
