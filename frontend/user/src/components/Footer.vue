<template>
  <footer class="border-t bg-card/90 text-muted-foreground">
    <div class="container mx-auto grid grid-cols-1 items-center gap-4 px-4 py-6 text-[13px] md:grid-cols-3">
      <!-- 左：友情链接 -->
      <div class="flex flex-wrap items-center justify-center gap-x-5 gap-y-2 md:justify-start">
        <span class="text-xs tracking-[0.14em] text-muted-foreground/80">{{ t('footer.friendLinks') }}</span>
        <!-- 后台配了 footer_links 才显示链接，未配时只保留标题、不挂占位站 -->
        <a
          v-for="link in footerLinks"
          :key="link.name"
          :href="link.url || '#'"
          :target="link.url ? '_blank' : undefined"
          rel="noopener noreferrer"
          class="transition-colors hover:text-primary"
        >{{ link.name }}</a>
      </div>

      <!-- 中：版权 -->
      <div class="text-center text-xs text-muted-foreground/80">
        <p class="mb-1.5 text-[10px] font-medium uppercase tracking-[0.32em] text-muted-foreground/70">{{ t('footer.brandMeaning') }}</p>
        &copy; {{ currentYear }} {{ brandSiteName }}. {{ t('footer.rights') }}
      </div>

      <!-- 右：站内链接 -->
      <nav class="flex flex-wrap items-center justify-center gap-x-6 gap-y-2 md:justify-end" aria-label="Footer">
        <router-link to="/privacy" class="transition-colors hover:text-primary">{{ t('footer.privacy') }}</router-link>
        <router-link to="/terms" class="transition-colors hover:text-primary">{{ t('footer.terms') }}</router-link>
        <router-link to="/contact" class="transition-colors hover:text-primary">{{ t('footer.contact') }}</router-link>
      </nav>
    </div>
  </footer>
</template>

<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import { useFooterConfig } from '../composables/useFooterConfig'

const { t } = useI18n()
const { currentYear, brandSiteName, footerLinks } = useFooterConfig()
</script>
