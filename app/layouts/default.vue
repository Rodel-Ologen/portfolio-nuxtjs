<script setup lang="ts">
const activeId = useState('activeId', () => 'home')
</script>

<template>
  <div class="min-h-dvh lg:h-dvh flex flex-col lg:flex-row bg-[var(--color-canvas)] text-[var(--color-text)] overflow-hidden">
    <Sidebar v-model="activeId" class="shrink-0" />
    <div class="flex-1 min-h-0 flex flex-col">
      <slot />
      <Footer class="shrink-0" />
    </div>
  </div>
</template>
