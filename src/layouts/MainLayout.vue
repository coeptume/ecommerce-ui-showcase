<script setup lang="ts">
import AppSidebar from '../components/ui/AppSidebar.vue'
const activeComponent = defineModel<string>('activeComponent', {
  required: true
})
</script>

<template>
  <div class="l-main">
    <aside class="l-main__sidebar">
      <AppSidebar
          v-model:active-component="activeComponent"
      />
    </aside>
    <main class="l-main__content">
      <slot />
    </main>
  </div>
</template>

<style scoped lang="scss">
.l-main {
  display: grid;
  grid-template-columns: 260px 1fr;
  min-height: 100vh;
  &__sidebar {
    border-right: 1px solid #e5e5e5;
    padding: 24px;
  }
  &__content {
    padding: 32px;
  }
}
</style>
