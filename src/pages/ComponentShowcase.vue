<script setup lang="ts">
import Breadcrumbs from '../components/ecommerce/Breadcrumbs/Breadcrumbs.vue'
defineProps<{
  activeComponent: string
}>()
const breadcrumbsExamples = [
  {
    title: 'Default',
    separator: 'slash',
    items: [
      { title: 'Home', href: '/' },
      { title: 'Catalog', href: '/' },
      { title: 'Sneakers' }
    ]
  },
  {
    title: 'Long path',
    separator: 'slash',
    items: [
      { title: 'Home', href: '/' },
      { title: 'Catalog', href: '/' },
      { title: 'Women', href: '/' },
      { title: 'Shoes', href: '/' },
      { title: 'Sneakers' }
    ]
  },
  {
    title: 'Icon separator',
    separator: 'icon',
    items: [
      { title: 'Home', href: '/' },
      { title: 'Catalog', href: '/' },
      { title: 'Sneakers' }
    ]
  }
]
</script>

<template>
  <div class="b-showcase">
    <div class="b-showcase__header">
      <h1 class="b-showcase__title">
        {{ activeComponent }}
      </h1>
      <p class="b-showcase__description">
        Frontend UI component showcase
      </p>
    </div>
    <div class="b-showcase-demo">
      <template v-if="activeComponent === 'Breadcrumbs'">
        <div
            v-for="example in breadcrumbsExamples"
            :key="example.title"
            class="b-showcase-demo__example"
        >
          <h3>{{ example.title }}</h3>
          <Breadcrumbs
              :items="example.items"
              :separator="example.separator"
          >
            <template
                v-if="example.separator === 'icon'"
                #separator
            >
              <svg width="6" height="10" viewBox="0 0 6 10" fill="none">
                <path
                    d="M1 1L5 5L1 9"
                    stroke="currentColor"
                    stroke-width="1.5"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                />
              </svg>
            </template>
          </Breadcrumbs>
        </div>
      </template>
    </div>
  </div>
</template>

<style scoped lang="scss">
.b-showcase {
  display: flex;
  flex-direction: column;
  gap: 32px;
  &__header {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  &__title {
    font-size: 32px;
    font-weight: 700;
  }
  &__description {
    color: #7b7b7b;
  }
}
.b-showcase-demo {
  border: 1px solid #e5e5e5;
  border-radius: 16px;
  padding: 32px;
  min-height: 500px;
}
</style>
