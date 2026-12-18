<template>
  <div class="min-h-screen bg-background pb-16 pt-24 text-foreground">
    <div class="container mx-auto max-w-4xl px-4">
      <div class="mb-6">
        <h1 class="text-[28px] font-bold tracking-tight md:text-[40px]">{{ t('contactPage.title') }}</h1>
        <p class="mt-2 max-w-2xl text-[17px] leading-relaxed text-muted-foreground">{{ t('contactPage.subtitle') }}</p>
      </div>

      <div class="theme-float rounded-[22px] bg-card p-5 md:rounded-[28px] md:p-10">
        <!-- 联系方式（后台配置优先，无配置占位） -->
        <h2 class="mb-4 text-[17px] font-bold">{{ t('contactPage.channelsTitle') }}</h2>
        <div class="mb-10 grid grid-cols-1 gap-2 sm:grid-cols-2">
          <a v-if="contact?.telegram" :href="contact.telegram" target="_blank" rel="noopener noreferrer"
            class="flex items-center justify-center gap-3 rounded-2xl bg-secondary px-6 py-4 text-foreground transition-colors hover:bg-foreground hover:text-background">
            <Send class="h-5 w-5" /><span class="font-semibold">Telegram</span>
          </a>
          <div v-else class="flex items-center justify-center gap-3 rounded-2xl bg-secondary/60 px-6 py-4 text-muted-foreground">
            <Send class="h-5 w-5" /><span class="font-semibold">Telegram · {{ t('contactPage.comingSoon') }}</span>
          </div>
          <a v-if="contact?.email" :href="`mailto:${contact.email}`"
            class="flex items-center justify-center gap-3 rounded-2xl bg-secondary px-6 py-4 text-foreground transition-colors hover:bg-foreground hover:text-background">
            <Mail class="h-5 w-5" /><span class="font-semibold">{{ contact.email }}</span>
          </a>
          <div v-else class="flex items-center justify-center gap-3 rounded-2xl bg-secondary/60 px-6 py-4 text-muted-foreground">
            <Mail class="h-5 w-5" /><span class="font-semibold">{{ t('footer.email') }} · {{ t('contactPage.comingSoon') }}</span>
          </div>
          <a v-if="contact?.whatsapp" :href="contact.whatsapp" target="_blank" rel="noopener noreferrer"
            class="flex items-center justify-center gap-3 rounded-2xl bg-secondary px-6 py-4 text-foreground transition-colors hover:bg-foreground hover:text-background">
            <MessageCircle class="h-5 w-5" /><span class="font-semibold">WhatsApp</span>
          </a>
          <a v-if="contact?.support_url" :href="contact.support_url" target="_blank" rel="noopener noreferrer"
            class="flex items-center justify-center gap-3 rounded-2xl bg-secondary px-6 py-4 text-foreground transition-colors hover:bg-foreground hover:text-background">
            <Headphones class="h-5 w-5" /><span class="font-semibold">{{ t('footer.supportUrl') }}</span>
          </a>
        </div>

        <!-- 质保与售后 -->
        <h2 class="mb-4 text-[17px] font-bold">{{ t('contactPage.warrantyTitle') }}</h2>
        <ul class="mb-10 space-y-2">
          <li v-for="item in warrantyItems" :key="item" class="flex items-start gap-3 rounded-2xl bg-secondary/60 p-4">
            <ShieldCheck class="mt-0.5 h-5 w-5 shrink-0" :stroke-width="2.5" />
            <span class="text-muted-foreground">{{ item }}</span>
          </li>
        </ul>

        <!-- 常见问题 -->
        <h2 class="mb-4 text-[17px] font-bold">{{ t('contactPage.faqTitle') }}</h2>
        <div class="space-y-2">
          <details v-for="faq in faqItems" :key="faq.q" class="rounded-2xl bg-secondary/60 p-4">
            <summary class="cursor-pointer font-semibold">{{ faq.q }}</summary>
            <p class="mt-2 leading-relaxed text-muted-foreground">{{ faq.a }}</p>
          </details>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted } from 'vue'
import { useI18n } from 'vue-i18n'
import { Send, Mail, MessageCircle, Headphones, ShieldCheck } from 'lucide-vue-next'
import { useAppStore } from '../stores/app'
import { usePageSeo } from '../composables/usePageSeo'

const { t } = useI18n()
const appStore = useAppStore()

usePageSeo({
  title: () => t('contactPage.title'),
  canonicalPath: () => '/contact',
})

const contact = computed(() => appStore.config?.contact || null)
const warrantyItems = computed(() => [t('contactPage.warranty1'), t('contactPage.warranty2'), t('contactPage.warranty3')])
const faqItems = computed(() => [1, 2, 3].map((i) => ({ q: t(`contactPage.faqQ${i}`), a: t(`contactPage.faqA${i}`) })))

onMounted(async () => {
  if (!appStore.config) {
    await appStore.loadConfig()
  }
})
</script>
