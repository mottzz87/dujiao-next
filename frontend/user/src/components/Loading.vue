<template>
  <transition name="fade">
    <div
      v-if="loading"
      class="pointer-events-none fixed inset-0 z-40 flex items-center justify-center bg-[#F2EEE5]/55 backdrop-blur-[6px] dark:bg-[#252522]/55"
      aria-hidden="true"
    >
      <div class="h-[30px] w-[30px] animate-spin rounded-full border-2 border-border border-t-[#B64F3D]"></div>
    </div>
  </transition>
</template>

<script setup lang="ts">
defineProps<{
  loading: boolean
}>()
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
