<script setup lang="ts">
type ButtonColor = 'black' | 'gray' | 'outline' | 'blue' | 'green' | 'red'

const props = withDefaults(
  defineProps<{
    label: string
    color?: ButtonColor
    to?: string // if provided, the button renders as a link
  }>(),
  { color: 'black' }
)

const emit = defineEmits<{ (e: 'click'): void }>()

// Full class names so Tailwind can detect them
const colors: Record<ButtonColor, string> = {
  black: 'bg-neutral-900 text-white hover:bg-black',
  gray: 'bg-neutral-200 text-neutral-900 hover:bg-neutral-300',
  outline: 'border border-neutral-300 bg-white text-neutral-800 hover:border-black hover:text-black',
  blue: 'bg-blue-600 text-white hover:bg-blue-700',
  green: 'bg-green-600 text-white hover:bg-green-700',
  red: 'bg-red-600 text-white hover:bg-red-700'
}

const classes = computed(
  () => `inline-flex items-center justify-center rounded-full px-6 py-3 text-sm font-semibold shadow-sm transition ${colors[props.color]}`
)
</script>

<template>
  <NuxtLink v-if="to" :to="to" :class="classes">{{ label }}</NuxtLink>
  <button v-else type="button" :class="classes" @click="emit('click')">{{ label }}</button>
</template>
