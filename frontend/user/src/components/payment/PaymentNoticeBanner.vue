<template>
  <div
    v-if="announcement"
    class="mb-4 rounded-2xl border border-warning/40 bg-warning/10 p-4 text-sm text-warning"
    role="note"
  >
    <div class="font-semibold">{{ title }}</div>
    <p class="mt-1 whitespace-pre-line leading-relaxed">{{ content }}</p>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useAppStore } from '../../stores/app'
import { useLocalized } from '../../composables/useProduct'
import type { HomeAnnouncement } from '../../composables/useAnnouncement'

// 付款须知原为首页公告弹窗，现只在付款页内嵌展示（皮肤层，不改后台配置与业务逻辑）
const appStore = useAppStore()
const { getLocalizedText } = useLocalized()

const announcement = computed(() => {
  const raw = appStore.config?.announcement as HomeAnnouncement | undefined
  if (!raw || !raw.content) return null
  return raw
})
const title = computed(() => getLocalizedText(announcement.value?.title))
const content = computed(() => getLocalizedText(announcement.value?.content))
</script>
