<script setup lang="ts">
defineProps<{
  title: string
  description: string
}>()
</script>

<template>
  <div class="rounded-2xl border border-neutral-200 bg-white p-6 shadow-sm transition hover:shadow-md">
    <h3 class="font-semibold text-neutral-900">{{ title }}</h3>
    <p class="mt-2 text-sm leading-relaxed text-neutral-600">{{ description }}</p>
  </div>
</template>
