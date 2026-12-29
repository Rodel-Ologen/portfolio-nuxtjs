<script setup lang="ts">
const activeId = useState('activeId', () => 'home')

const navItems = [
  { id: 'home', label: 'Home' },
  { id: 'projects', label: 'Projects' },
  { id: 'about', label: 'About' },
  { id: 'contact', label: 'Contact' }
]
</script>

<template>
  <main class="flex-1 flex flex-col min-h-screen">
    <div class="flex-1 flex flex-col p-6 md:p-12 lg:p-16 max-w-7xl mx-auto w-full">
      <!-- Home Section -->
      <section v-if="activeId === 'home'" class="flex-1 flex flex-col lg:flex-row relative overflow-hidden">
        <div class="flex-1 space-y-6 z-10 pt-12 md:pt-16 max-w-xl">
          <div class="space-y-2">
            <span class="text-[10px] md:text-xs font-bold tracking-[0.2em] uppercase text-[var(--color-violet)]">Frontend Developer · Vue & TypeScript</span>
            <h1 class="text-3xl md:text-4xl lg:text-5xl font-extrabold tracking-tight leading-[1.1] text-[var(--color-text)]">
              Turning ideas and designs into <span class="text-[var(--color-violet)]/80">clean, interactive</span> web apps.
            </h1>
          </div>
          <p class="text-sm md:text-base text-[var(--color-text)]/70 leading-relaxed">
            Frontend Developer with 2 years of experience building responsive web applications using Vue.js, TypeScript, and JavaScript. I specialize in turning Figma designs into production code, integrating APIs, and delivering smooth, reliable user experiences.
          </p>
          <div class="flex flex-wrap gap-4 pt-2">
            <button @click="activeId = 'projects'" class="inline-flex items-center justify-center px-6 py-3 rounded-xl bg-[var(--color-violet)] text-white font-semibold shadow-sm hover:opacity-90 transition-all transform hover:scale-[1.02]">
              Explore my work <span class="ml-2">→</span>
            </button>
            <button @click="activeId = 'about'" class="inline-flex items-center justify-center px-6 py-3 rounded-xl border border-[var(--color-text)]/10 bg-[var(--color-surface)] text-[var(--color-text)] font-semibold hover:bg-[var(--color-text)]/5 transition-all">
              About me
            </button>
          </div>
        </div>

        <div class="absolute right-[-40px] bottom-[-64px] h-[90%] w-[55%] pointer-events-none hidden lg:block">
          <img src="/profile.webp" alt="Profile" class="h-full w-full object-contain object-right-bottom" />
        </div>
      </section>

      <!-- Selected Projects Section -->
      <section v-if="activeId === 'projects'" class="flex-1 space-y-8 py-8">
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

      <!-- About Section -->
      <section v-if="activeId === 'about'" class="flex-1 space-y-12 py-8">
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

      <!-- Contact Section -->
      <section v-if="activeId === 'contact'" class="flex-1 flex flex-col items-center justify-center text-center space-y-8 py-8">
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
    </div>

    <!-- Footer Component -->
    <Footer />
  </main>
</template>

