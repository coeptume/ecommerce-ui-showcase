<script setup lang="ts">
import UiButton from "../../ui/UiButton.vue";
import { computed, ref, nextTick } from 'vue'
interface BreadcrumbItem {
  title: string
  href?: string
}
const breadcrumbRefs = ref<HTMLElement[]>([])
const props=defineProps<{
  items: BreadcrumbItem[],
  collapsed?: boolean,
  activeTitle?: string,
  scroll?: boolean,
  showReset?: boolean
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
  if (activeIndex <= 2) {
    return props.items.slice(0, 3)
  }
  return [
    props.items[0],
    { title: '...' },
    props.items[activeIndex - 1],
    props.items[activeIndex]
  ]
})
const handleClick = async (title: string) => {
  if (title === '...') return
  activeTitle.value = title
  await nextTick()
  const activeIndex = visibleItems.value.findIndex(
      (item) => item.title === title
  )
  const activeElement = breadcrumbRefs.value[activeIndex]
  activeElement?.scrollIntoView({
    behavior: 'smooth',
    inline: 'center',
    block: 'nearest'
  })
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
            :ref="(el) => { if (el) breadcrumbRefs[index] = el as HTMLElement}"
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
    <UiButton
    v-if="props.showReset"
    @click="resetDemo"
    size="small"
    >
      reset path
    </UiButton>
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
    position: relative;
    display: flex;
    align-items: center;
    gap: 8px;
    flex-shrink: 0;
    text-decoration: none;
    color: #7b7b7b;
    transition: color 0.2s ease;
    &:focus-visible {
      outline: 2px solid #111111;
      outline-offset: 4px;
      border-radius: 4px;
    }
    &::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: -4px;
      width: 100%;
      height: 1px;
      background: currentColor;
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.2s ease;
    }
    &:hover {
      color: #111111;
      &::after {
        transform: scaleX(1);
      }
    }
    &--active {
      color: #111111;
      &::after {
        transform: scaleX(1);
      }
    }
    &--dots {
      pointer-events: none;
      color: #b5b5b5;
      &::after {
        display: none;
      }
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
}
</style>
