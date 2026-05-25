<script setup lang="ts">
import { componentsMenu } from '../../data/componentsMenu'
const activeComponent = defineModel<string>('activeComponent', {
  required: true
})
</script>

<template>
  <aside class="b-sidebar">
    <div class="b-sidebar__logo">
      UI Showcase
    </div>
    <div
        v-for="section in componentsMenu"
        :key="section.title"
        class="b-sidebar-section"
    >
      <div class="b-sidebar-section__title">
        {{ section.title }}
      </div>
      <div class="b-sidebar-section__items">
        <button
            v-for="item in section.items"
            :key="item"
            class="b-sidebar-section__item"
            :class="{
              'b-sidebar-section__item--active': activeComponent === item
            }"
            @click="activeComponent = item"
        >
          {{ item }}
        </button>
      </div>
    </div>
  </aside>
</template>

<style scoped lang="scss">
.b-sidebar {
  display: flex;
  flex-direction: column;
  gap: 32px;
  &__logo {
    font-size: 24px;
    font-weight: 700;
  }
}
.b-sidebar-section {
  display: flex;
  flex-direction: column;
  gap: 16px;
  &__title {
    font-size: 14px;
    font-weight: 700;
    color: #9b9b9b;
    text-transform: uppercase;
  }
  &__items {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  &__item {
    border: none;
    background: transparent;
    text-align: left;
    cursor: pointer;
    font-size: 15px;
  }
}
</style>
