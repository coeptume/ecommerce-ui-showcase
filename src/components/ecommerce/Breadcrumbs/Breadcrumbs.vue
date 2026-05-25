<script setup lang="ts">
interface BreadcrumbItem {
  title: string
  href?: string
}
defineProps<{
  items: BreadcrumbItem[]
}>()
</script>

<template>
<nav class="b-breadcrumbs">
  <a
      v-for="(item, index) in items"
      :key="item.title"
      :href="item.href"
      class="b-breadcrumbs__item"
  >
    <span class="b-breadcrumbs__text">
        {{ item.title }}
    </span>
    <span
        v-if="index !== items.length - 1"
        class="b-breadcrumbs__separator"
    >
      <slot name="separator">
          /
      </slot>
    </span>
  </a>
</nav>
</template>

<style scoped lang="scss">
.b-breadcrumbs {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  &__item {
    display: flex;
    align-items: center;
    gap: 8px;
    text-decoration: none;
    color: #7b7b7b;
    transition: 0.2s;
    &:hover {
      color: #111111;
    }
  }
  &__text {
    font-size: 14px;
  }
  &__separator {
    color: #c5c5c5;
  }
}
</style>
