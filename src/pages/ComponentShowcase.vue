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
    title: 'Mobile scroll',
    description:'Mobile horizontal scrolling',
    separator: 'icon',
    scroll: true,
    items: [
      { title: 'Home', href: '/' },
      { title: 'Catalog', href: '/' },
      { title: 'Women', href: '/' },
      { title: 'Shoes', href: '/' },
      { title: 'Sneakers', href: '/' },
      { title: 'Nike' },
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
  },
  {
    title: 'Collapsed path',
    description: 'Automatically collapses long breadcrumb paths',
    separator: 'icon',
    collapsed: true,
    showReset: true,
    items: [
      { title: 'Home', href: '/' },
      { title: 'Catalog', href: '/' },
      { title: 'Women', href: '/' },
      { title: 'Shoes', href: '/' },
      { title: 'Sneakers', href: '/' },
      { title: 'Nike' }
    ]
  },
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
          <div
          class="b-showcase-demo__description"
          >
            {{example.description}}
          </div>
          <div
              :class="{'b-mobile-preview': example.scroll}"
          >
            <Breadcrumbs
                :items="example.items"
                :collapsed="example.collapsed"
                :scroll="example.scroll"
                :show-reset="example.showReset"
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
            <div
                v-if="example.scroll"
                class="b-mobile-preview__fade"
            />
          </div>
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
  display: flex;
  flex-direction: column;
  gap: 20px;
  border: 1px solid #e5e5e5;
  border-radius: 16px;
  padding: 32px;
  min-height: 500px;
  &__example {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  &__description {
    color: #595555;
    font-size: 15px;
  }
}
.b-mobile-preview {
  position: relative;
  width: 320px;
  overflow: hidden;
  background: #ffffff;
  &__fade {
    position: absolute;
    top: 0;
    right: 0;
    width: 40px;
    height: 100%;
    pointer-events: none;
    background: linear-gradient(
            to right,
            rgba(255, 255, 255, 0),
            #ffffff
    );
  }
}
</style>
