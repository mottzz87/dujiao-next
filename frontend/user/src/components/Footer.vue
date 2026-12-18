<template>
  <footer class="border-t bg-card/90 text-muted-foreground">
    <div class="container mx-auto flex flex-wrap items-center justify-between gap-x-6 gap-y-2 px-4 py-5 text-[13px]">
      <span class="text-base font-bold tracking-[0.08em] text-foreground">{{ brandSiteName }}<span class="text-primary">.</span></span>
      <nav class="flex items-center gap-5">
        <router-link to="/privacy" class="transition-colors hover:text-foreground">{{ t('footer.privacy') || 'Privacy Policy' }}</router-link>
        <router-link to="/terms" class="transition-colors hover:text-foreground">{{ t('footer.terms') || 'Terms of Service' }}</router-link>
        <a v-if="contactHref" :href="contactHref" target="_blank" rel="noopener noreferrer" class="transition-colors hover:text-foreground">{{ t('footer.contact') }}</a>
        <router-link v-else to="/about" class="transition-colors hover:text-foreground">{{ t('footer.contact') }}</router-link>
        <template v-if="footerLinks.length">
          <a v-for="link in footerLinks" :key="link.name" :href="link.url || '#'" :target="link.url ? '_blank' : undefined" rel="noopener noreferrer" class="transition-colors hover:text-foreground">{{ link.name }}</a>
        </template>
        <a v-else href="#" class="transition-colors hover:text-foreground">友情链接</a>
      </nav>
      <span>&copy; {{ currentYear }} {{ brandSiteName }}. {{ t('footer.rights') }}</span>
    </div>
  </footer>
</template>


<script setup lang="ts">
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'
import { useFooterConfig } from '../composables/useFooterConfig'

const { t } = useI18n()
const { config, currentYear, brandSiteName, footerLinks } = useFooterConfig()
const contactHref = computed(() => {
  const c = config.value?.contact
  if (!c) return ''
  return c.telegram || c.whatsapp || (c.email ? `mailto:${c.email}` : '') || c.support_url || ''
})
</script>
