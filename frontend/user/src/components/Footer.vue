<template>
  <footer class="border-t bg-card/90 text-muted-foreground">
    <div class="container mx-auto flex flex-wrap items-center justify-between gap-x-6 gap-y-2 px-4 py-5 text-[13px]">
      <span class="text-base font-bold tracking-[0.08em] text-foreground">{{ brandSiteName }}<span class="text-primary">.</span></span>
      <nav class="flex items-center gap-5">
        <router-link to="/privacy" class="transition-colors hover:text-foreground">{{ t('footer.privacy') || 'Privacy Policy' }}</router-link>
        <router-link to="/terms" class="transition-colors hover:text-foreground">{{ t('footer.terms') || 'Terms of Service' }}</router-link>
      </nav>
      <span>&copy; {{ currentYear }} {{ brandSiteName }}. {{ t('footer.rights') }}</span>
    </div>
  </footer>
</template>


<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import { useFooterConfig } from '../composables/useFooterConfig'

const { t } = useI18n()
const { currentYear, brandSiteName } = useFooterConfig()
</script>
