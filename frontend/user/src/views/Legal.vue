<template>
  <div class="min-h-screen bg-background text-foreground flex flex-col">

    <!-- Navbar is global -->

    <div class="container mx-auto max-w-3xl flex-1 px-4 pb-16 pt-24">
      <div v-if="loading" class="space-y-5" aria-hidden="true">
        <div class="theme-skeleton h-10 w-1/3 rounded"></div>
        <div class="theme-float space-y-3 rounded-[22px] bg-card p-5 md:p-10" aria-hidden="true"><div class="theme-skeleton h-8 w-1/3 rounded"></div><div class="theme-skeleton h-4 rounded" style="width:100%"></div><div class="theme-skeleton h-4 rounded" style="width:92%"></div><div class="theme-skeleton h-4 rounded" style="width:96%"></div><div class="theme-skeleton h-4 rounded" style="width:70%"></div></div>
      </div>

      <div v-else class="page-in theme-float rounded-[22px] bg-card p-5 md:rounded-[28px] md:p-10">
        <h1 class="mb-8 border-b pb-6 text-[28px] font-bold leading-tight tracking-tight md:text-[40px]">
          {{ title }}
        </h1>

        <div
          class="prose prose-gray max-w-none dark:prose-invert md:prose-lg prose-headings:font-bold prose-headings:tracking-tight prose-a:no-underline transition-colors theme-prose"
          v-html="content"></div>

        <div v-if="!content" class="text-center text-muted-foreground py-20 flex flex-col items-center">
          <FileText class="w-12 h-12 mb-4 text-muted-foreground" :stroke-width="1.5" />
          <p class="text-lg font-medium">{{ t('common.noContent') }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import { FileText } from 'lucide-vue-next'
import { useLegal } from '../composables/useLegal'

const { t } = useI18n()

const props = defineProps<{
  type: 'terms' | 'privacy'
}>()

const { loading, title, content } = useLegal(() => props.type)
</script>

<style scoped>
/* Tailwind Typography (prose) handles formatting */
</style>
