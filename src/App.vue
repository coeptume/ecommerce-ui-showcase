<script setup lang="ts">
import { ref } from 'vue'
import MainLayout from './layouts/MainLayout.vue'
import ComponentShowcase from './pages/ComponentShowcase.vue'
const activeComponent = ref('Breadcrumbs')
</script>
<template>
  <MainLayout
      v-model:active-component="activeComponent"
  >
    <ComponentShowcase
        :active-component="activeComponent"
    />
  </MainLayout>
</template>

<style scoped>

</style>
