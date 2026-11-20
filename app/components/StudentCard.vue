<script setup lang="ts">
const props = defineProps<{
  name: string
  studentId: string
  course: string
  yearLevel: string
  email?: string
}>()

const initials = computed(() =>
  props.name
    .split(' ')
    .filter(Boolean)
    .map((word) => word[0])
    .slice(0, 2)
    .join('')
    .toUpperCase()
)
</script>

<template>
  <article class="flex flex-col items-center rounded-2xl border border-neutral-200 bg-white p-6 text-center shadow-sm transition hover:shadow-md">
    <div
      class="flex h-24 w-24 items-center justify-center rounded-full bg-neutral-900 text-2xl font-bold text-white ring-4 ring-neutral-200"
    >
      {{ initials }}
    </div>

    <h3 class="mt-4 text-lg font-semibold text-neutral-900">{{ name }}</h3>

    <dl class="mt-4 w-full space-y-2 border-t border-neutral-100 pt-4 text-left text-sm">
      <div class="flex justify-between gap-4">
        <dt class="text-neutral-500">ID</dt>
        <dd class="font-medium text-neutral-900">{{ studentId }}</dd>
      </div>
      <div class="flex justify-between gap-4">
        <dt class="text-neutral-500">Course</dt>
        <dd class="text-right font-medium text-neutral-900">{{ course }}</dd>
      </div>
      <div class="flex justify-between gap-4">
        <dt class="text-neutral-500">Year Level</dt>
        <dd class="font-medium text-neutral-900">{{ yearLevel }}</dd>
      </div>
      <div v-if="email" class="flex justify-between gap-4">
        <dt class="text-neutral-500">Email</dt>
        <dd class="break-all text-right font-medium text-neutral-900">{{ email }}</dd>
      </div>
    </dl>
  </article>
</template>
