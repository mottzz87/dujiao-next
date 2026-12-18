<template>
  <footer class="border-t bg-card/90 text-muted-foreground">
    <div class="container mx-auto px-4 py-8 text-[13px]">
      <!-- 第一行：品牌 + 定位 -->
      <div class="flex flex-wrap items-baseline gap-x-4 gap-y-1">
        <span class="text-lg font-bold tracking-[0.08em] text-foreground">{{ brandSiteName }}<span class="text-primary">.</span></span>
        <p class="text-muted-foreground">{{ brandDescription || t('footer.tagline') }}</p>
      </div>

      <!-- 第二行：站内链接组 -->
      <nav class="mt-5 flex flex-wrap items-center gap-x-6 gap-y-2" aria-label="Footer">
        <router-link to="/privacy" class="transition-colors hover:text-primary">{{ t('footer.privacy') }}</router-link>
        <router-link to="/terms" class="transition-colors hover:text-primary">{{ t('footer.terms') }}</router-link>
        <a v-if="contactHref" :href="contactHref" target="_blank" rel="noopener noreferrer" class="transition-colors hover:text-primary">{{ t('footer.contact') }}</a>
        <router-link v-else to="/about" class="transition-colors hover:text-primary">{{ t('footer.contact') }}</router-link>
      </nav>

      <!-- 第三行：友情链接（后台 footer_links 可配，无配置时占位） -->
      <div class="mt-4 flex flex-wrap items-center gap-x-5 gap-y-2 border-t border-border/60 pt-4">
        <span class="text-xs tracking-[0.14em] text-muted-foreground/80">{{ t('footer.friendLinks') }}</span>
        <template v-if="footerLinks.length">
          <a
            v-for="link in footerLinks"
            :key="link.name"
            :href="link.url || '#'"
            :target="link.url ? '_blank' : undefined"
            rel="noopener noreferrer"
            class="transition-colors hover:text-primary"
          >{{ link.name }}</a>
        </template>
        <template v-else>
          <a v-for="name in placeholderLinks" :key="name" href="#" class="transition-colors hover:text-primary">{{ name }}</a>
        </template>
      </div>

      <!-- 底行：版权 -->
      <div class="mt-5 border-t border-border/60 pt-4 text-xs text-muted-foreground/80">
        &copy; {{ currentYear }} {{ brandSiteName }}. {{ t('footer.rights') }}
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'
import { useFooterConfig } from '../composables/useFooterConfig'

const { t } = useI18n()
const { config, currentYear, brandSiteName, brandDescription, footerLinks } = useFooterConfig()
const contactHref = computed(() => {
  const c = config.value?.contact
  if (!c) return ''
  return c.telegram || c.whatsapp || (c.email ? `mailto:${c.email}` : '') || c.support_url || ''
})
// 后台未配友情链接时的占位入口，配好 footer_links 后自动替换
const placeholderLinks = ['YOHAKU', 'JLPT 真题', 'Muse 创作台', 'Telegram 频道']
</script>
