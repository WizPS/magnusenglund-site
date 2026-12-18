<!-- ProseA.vue -->
<template>
  <NuxtLink
    :href="href"
    :target="isExternal ? '_blank' : target"
    :rel="isExternal ? 'noopener noreferrer' : undefined"
  >
    <slot />
  </NuxtLink>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  href: { type: String, default: '' },
  target: { type: String, default: undefined }
})

const isExternal = computed(() => /^(https?:)?\/\//i.test(props.href))
</script>

<style scoped>
</style>
