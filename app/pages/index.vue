<script setup lang="ts">
import HomeHero from '~/sections/HomeHero.vue'
import ProjectsSection from '~/sections/ProjectsSection.vue'
import AboutSection from '~/sections/AboutSection.vue'
import ContactSection from '~/sections/ContactSection.vue'

const activeId = useState('activeId')
</script>

<template>
  <div class="flex-1 min-h-0 flex flex-col max-w-7xl mx-auto w-full px-6 md:px-12 lg:px-16 pt-6 md:pt-10 lg:pt-12 pb-0">
    <HomeHero v-if="activeId === 'home'" />

    <div v-else class="flex-1 min-h-0 overflow-y-auto pr-2">
      <ProjectsSection v-if="activeId === 'projects'" />
      <AboutSection v-if="activeId === 'about'" />
      <ContactSection v-if="activeId === 'contact'" />
    </div>
  </div>
</template>
