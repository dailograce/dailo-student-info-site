<script setup lang="ts">
useHead({ title: 'Home | Student Information Website' })

const info = [
  { title: 'Student Records', description: 'View the name, ID, course, and year level of each student.' },
  { title: 'Easy to Read', description: 'Every student is shown in a clean card with the same layout.' },
  { title: 'Third Year Students', description: 'This page currently lists three 3rd year students.' }
]
</script>

<template>
  <div class="space-y-12">
    <section class="rounded-3xl border border-neutral-200 bg-white p-10 text-center shadow-sm md:p-16">
      <h1 class="text-4xl font-extrabold tracking-tight text-neutral-900 md:text-5xl">Student Information Website</h1>
      <p class="mx-auto mt-4 max-w-2xl text-neutral-600">
        A simple website that displays student information.
      </p>
      <div class="mt-8 flex justify-center">
        <AppButton label="View Students" color="black" to="/students" />
      </div>
    </section>

    <section class="grid gap-6 sm:grid-cols-3">
      <InfoCard v-for="item in info" :key="item.title" :title="item.title" :description="item.description" />
    </section>
  </div>
</template>
