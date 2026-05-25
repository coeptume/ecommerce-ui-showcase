<script setup lang="ts">
import { computed, ref } from 'vue'
interface BreadcrumbItem {
  title: string
  href?: string
}
const props=defineProps<{
  items: BreadcrumbItem[],
  collapsed?: boolean,
  activeTitle?: string
  scroll?: boolean
}>()
const initialTitle = props.items[props.items.length - 1].title
const activeTitle = ref(
    props.activeTitle || initialTitle
)
const visibleItems = computed(() => {
  if (!props.collapsed || props.items.length <= 4) {
    return props.items
  }

  const activeIndex = props.items.findIndex(
      (item) => item.title === activeTitle.value
  )

  if (activeIndex === -1) {
    return props.items
  }

  // active near start
  if (activeIndex <= 2) {
    return props.items.slice(0, 3)
  }

  // active near end
  return [
    props.items[0],
    { title: '...' },
    props.items[activeIndex - 1],
    props.items[activeIndex]
  ]
})
const handleClick = (title: string) => {
  if (title === '...') return
  activeTitle.value = title
}
const resetDemo = () => {
  activeTitle.value = initialTitle
}
</script>

<template>
  <div class="b-breadcrumbs-wrapper">
    <nav
        class="b-breadcrumbs"
        :class="{'b-breadcrumbs--scroll': props.scroll}"
    >
      <template
          v-for="(item, index) in visibleItems"
          :key="`${item.title}-${index}`"
      >
        <a
            :href="item.href"
            class="b-breadcrumbs__item"
            :class="{
                  'b-breadcrumbs__item--active': item.title === activeTitle,
                  'b-breadcrumbs__item--dots': item.title === '...'
                }"
            @click.prevent="handleClick(item.title)"
        >
          <span class="b-breadcrumbs__text">
              {{ item.title }}
          </span>
        </a>
        <span
            v-if="index !== visibleItems.length - 1"
            class="b-breadcrumbs__separator"
        >
            <slot name="separator">
                /
            </slot>
        </span>
      </template>
    </nav>
    <button
        v-if="collapsed"
        class="b-breadcrumbs__reset"
        @click="resetDemo"
    >
      Reset demo
    </button>
  </div>
</template>

<style scoped lang="scss">
.b-breadcrumbs-wrapper {
  display: flex;
  align-items: center;
  gap: 20px;
}
.b-breadcrumbs {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  &--scroll {
    flex-wrap: nowrap;
    overflow-x: auto;
    scrollbar-width: none;
    &::-webkit-scrollbar {
      display: none;
    }
  }
  &__item {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-shrink: 0;
    text-decoration: none;
    color: #7b7b7b;
    transition: 0.2s;
    &:hover {
      color: #111111;
    }
    &--active {
      color: #111111;
      text-decoration: underline;
      text-underline-offset: 4px;
    }
    &--dots {
      pointer-events: none;
      color: #b5b5b5;
    }
  }
  &__text {
    font-size: 20px;
  }
  &__separator {
    display: flex;
    align-items: center;
    color: #c5c5c5;
  }
  &__reset {
    font-size: 10px;
    border: none;
    border-radius: 8px;
    background: #111111;
    color: white;
    padding: 4px 10px;
    cursor: pointer;
    transition: 0.2s;
    &:hover {
      opacity: 0.8;
    }
  }
}
</style>
