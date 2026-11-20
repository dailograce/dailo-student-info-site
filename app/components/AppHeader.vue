<script setup lang="ts">
const links = [
  { label: 'Home', to: '/' },
  { label: 'Students', to: '/students' }
]
</script>

<template>
  <header class="sticky top-0 z-10 border-b border-neutral-200 bg-white/90 backdrop-blur">
    <nav class="mx-auto flex max-w-5xl items-center justify-between px-6 py-4">
      <NuxtLink to="/" class="text-lg font-bold tracking-tight text-neutral-900">
        Student<span class="text-neutral-500">Info</span>
      </NuxtLink>
      <ul class="flex items-center gap-1 sm:gap-2">
        <li v-for="link in links" :key="link.to">
          <NuxtLink
            :to="link.to"
            class="rounded-full px-4 py-2 text-sm font-medium text-neutral-600 transition hover:bg-neutral-100 hover:text-black"
            active-class="!bg-neutral-900 !text-white"
          >
            {{ link.label }}
          </NuxtLink>
        </li>
      </ul>
    </nav>
  </header>
</template>
