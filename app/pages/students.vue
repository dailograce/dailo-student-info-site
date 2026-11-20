<script setup lang="ts">
useHead({ title: 'Students | Student Information Website' })

const students = [
  {
    name: 'Grace Dailo',
    studentId: '241-02811',
    course: 'BSIT',
    yearLevel: '3rd Year',
    email: 'gracedailo2006@gmail.com'
  },
  {
    name: 'Angel Allawan',
    studentId: '241-1402',
    course: 'BS Agroforestry',
    yearLevel: '3rd Year',
    email: 'angelallawan@gmail.com'
  },
  {
    name: 'Chloie Radaza',
    studentId: '241-0923',
    course: 'BS Psychology',
    yearLevel: '3rd Year',
    email: 'chloieradaza@gmail.com'
  }
]
</script>

<template>
  <div>
    <h1 class="text-3xl font-bold text-neutral-900">Students</h1>

    <div class="mt-8 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
      <StudentCard
        v-for="student in students"
        :key="student.studentId"
        :name="student.name"
        :student-id="student.studentId"
        :course="student.course"
        :year-level="student.yearLevel"
        :email="student.email"
      />
    </div>

    <div class="mt-10 flex justify-center">
      <AppButton label="Back to Home" color="gray" to="/" />
    </div>
  </div>
</template>
