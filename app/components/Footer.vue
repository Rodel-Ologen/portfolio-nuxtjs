<template>
  <footer class="w-full py-8 px-6 md:px-12 mt-auto border-t border-[var(--color-text)]/10 bg-[var(--color-canvas)]">
    <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center justify-between gap-8 md:gap-4">
      <!-- Brand/Role -->
      <div class="flex items-center gap-2 text-xs">
        <span class="font-bold text-[var(--color-text)]">Portfolio</span>
        <span class="text-[var(--color-text)]/30">•</span>
        <span class="text-[var(--color-text)]/60 font-medium">Frontend Developer</span>
      </div>

      <!-- Social Links -->
      <div class="flex items-center gap-8 text-[11px] font-bold tracking-tight text-[var(--color-text)]/60">
        <a href="https://github.com/Rodel-Ologen" target="_blank" rel="noopener" class="hover:text-[var(--color-violet)] transition-colors">GitHub</a>
        <a href="https://www.linkedin.com/in/rodel-ologen95/" target="_blank" rel="noopener" class="hover:text-[var(--color-violet)] transition-colors">LinkedIn</a>
        <a href="/resume.pdf" target="_blank" rel="noopener" class="hover:text-[var(--color-violet)] transition-colors flex items-center gap-1">Resume</a>
      </div>

      <!-- CTA -->
      <a href="#contact" class="flex items-center gap-2 text-[11px] font-bold text-[var(--color-violet)] group">
        <span class="tracking-tight">Get in touch</span>
        <span class="group-hover:translate-x-1 transition-transform">→</span>
      </a>
    </div>
  </footer>
</template>
