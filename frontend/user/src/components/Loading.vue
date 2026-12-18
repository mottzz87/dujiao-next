<template>
  <transition name="fade">
    <div v-if="loading" class="pointer-events-none fixed inset-x-0 top-20 z-50 flex justify-center" aria-hidden="true">
      <div class="h-[26px] w-[26px] animate-spin rounded-full border-2 border-border border-t-[#B64F3D]"></div>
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
