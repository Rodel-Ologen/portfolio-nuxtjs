<script setup lang="ts">
const activeId = useState('activeId')
</script>

<template>
  <section class="space-y-8 py-8">
    <h2 class="text-3xl font-bold tracking-tight text-[var(--color-text)]">Selected projects</h2>
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
      <!-- Project 1 -->
      <div class="group bg-[var(--color-surface)] rounded-2xl border border-[var(--color-text)]/10 shadow-sm overflow-hidden flex flex-col transition-all hover:border-[var(--color-violet)]/30 hover:shadow-md">
        <div class="aspect-video bg-[var(--color-canvas)] border-b border-[var(--color-text)]/5 flex items-center justify-center p-6">
          <div class="w-full h-full rounded-lg border-2 border-dashed border-[var(--color-text)]/10 flex items-center justify-center">
            <span class="text-[10px] font-mono text-[var(--color-text)]/30 uppercase tracking-widest">Project Preview</span>
          </div>
        </div>
        <div class="p-6 space-y-3 flex-1 flex flex-col">
          <span class="text-[10px] font-bold tracking-widest uppercase text-[var(--color-teal)]">SaaS Dashboard</span>
          <h3 class="text-xl font-bold text-[var(--color-text)]">Analytics Platform</h3>
          <p class="text-sm text-[var(--color-text)]/70 flex-1">Real-time data visualization platform with complex charts and performance metrics.</p>
          <a href="#" class="inline-flex items-center text-sm font-bold text-[var(--color-violet)] group-hover:translate-x-1 transition-transform">
            View project <span class="ml-1.5">→</span>
          </a>
        </div>
      </div>
      <!-- Project 2 -->
      <div class="group bg-[var(--color-surface)] rounded-2xl border border-[var(--color-text)]/10 shadow-sm overflow-hidden flex flex-col transition-all hover:border-[var(--color-violet)]/30 hover:shadow-md">
        <div class="aspect-video bg-[var(--color-canvas)] border-b border-[var(--color-text)]/5 flex items-center justify-center p-6">
          <div class="w-full h-full rounded-lg border-2 border-dashed border-[var(--color-text)]/10 flex items-center justify-center">
            <span class="text-[10px] font-mono text-[var(--color-text)]/30 uppercase tracking-widest">Project Preview</span>
          </div>
        </div>
        <div class="p-6 space-y-3 flex-1 flex flex-col">
          <span class="text-[10px] font-bold tracking-widest uppercase text-[var(--color-teal)]">E-Commerce</span>
          <h3 class="text-xl font-bold text-[var(--color-text)]">E-Commerce Store</h3>
          <p class="text-sm text-[var(--color-text)]/70 flex-1">A storefront with a simple checkout, optimized for high conversion and speed.</p>
          <a href="#" class="inline-flex items-center text-sm font-bold text-[var(--color-violet)] group-hover:translate-x-1 transition-transform">
            View project <span class="ml-1.5">→</span>
          </a>
        </div>
      </div>
      <!-- Project 3 -->
      <div class="group bg-[var(--color-surface)] rounded-2xl border border-[var(--color-text)]/10 shadow-sm overflow-hidden flex flex-col transition-all hover:border-[var(--color-violet)]/30 hover:shadow-md">
        <div class="aspect-video bg-[var(--color-canvas)] border-b border-[var(--color-text)]/5 flex items-center justify-center p-6">
          <div class="w-full h-full rounded-lg border-2 border-dashed border-[var(--color-text)]/10 flex items-center justify-center">
            <span class="text-[10px] font-mono text-[var(--color-text)]/30 uppercase tracking-widest">Project Preview</span>
          </div>
        </div>
        <div class="p-6 space-y-3 flex-1 flex flex-col">
          <span class="text-[10px] font-bold tracking-widest uppercase text-[var(--color-teal)]">3D Experience</span>
          <h3 class="text-xl font-bold text-[var(--color-text)]">Interactive Portfolio</h3>
          <h4 class="text-sm text-[var(--color-text)]/70 flex-1">A 3D world with animation and parallax, exploring the boundaries of the web.</h4>
          <a href="#" class="inline-flex items-center text-sm font-bold text-[var(--color-violet)] group-hover:translate-x-1 transition-transform">
            View project <span class="ml-1.5">→</span>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>
