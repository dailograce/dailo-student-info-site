<template>
  <div class="flex min-h-screen flex-col bg-neutral-50 text-neutral-800">
    <AppHeader />
    <main class="mx-auto w-full max-w-5xl flex-1 px-6 py-12">
      <slot />
    </main>
    <AppFooter />
  </div>
</template>
