<script setup lang="ts">
const props = withDefaults(defineProps<{
  size?: "small" | "medium"
}>(), {
  size: "medium"
})
</script>

<template>
<button
    class="b-button"
    type="button"
    :class="`b-button--${props.size}`"
>
  <slot>
    текст по умолчанию
  </slot>
</button>
</template>

<style scoped lang="scss">
.b-button{
  border: none;
  border-radius: 8px;
  background: #111111;
  color: white;
  cursor: pointer;
  transition: 0.2s;
  &:hover {
    opacity: 0.8;
  }
  &--medium{
    font-size: 15px;
    padding: 6px 12px;
  }
  &--small{
    font-size: 10px;
    padding: 4px 10px;
  }
}

</style>
