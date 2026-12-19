<script setup lang="ts">
import { onBeforeUnmount, onMounted } from 'vue'
import { useI18n } from 'vue-i18n'
import { AlertTriangle, X } from 'lucide-vue-next'
import { Button } from '@/components/ui/button'

defineProps<{
  loginEmail: string
  registerEmail: string
}>()

const emit = defineEmits<{
  confirm: []
  cancel: []
}>()

const { t } = useI18n()

const onKeydown = (e: KeyboardEvent) => {
  if (e.key === 'Escape') emit('cancel')
}

onMounted(() => document.addEventListener('keydown', onKeydown))
onBeforeUnmount(() => document.removeEventListener('keydown', onKeydown))
</script>

<template>
  <Teleport to="body">
    <div
      class="fixed inset-0 z-[120] flex items-center justify-center p-4 sm:p-6"
      @click.self="emit('cancel')"
    >
      <div class="fixed inset-0 bg-black/55 backdrop-blur-md" aria-hidden="true" />
      <div
        role="alertdialog"
        aria-modal="true"
        aria-labelledby="email-mismatch-title"
        class="bg-card text-card-foreground relative z-10 w-full max-w-md overflow-hidden rounded-3xl border"
        style="box-shadow: var(--ui-shadow-card)"
      >
        <div class="flex items-center gap-4 px-6 pb-4 pt-6">
          <div class="bg-warning-soft text-warning ring-warning/20 flex size-12 shrink-0 items-center justify-center rounded-2xl ring-1 ring-inset">
            <AlertTriangle class="size-6" :stroke-width="2" />
          </div>
          <h3 id="email-mismatch-title" class="min-w-0 flex-1 text-lg font-semibold leading-snug text-foreground">
            {{ t('checkout.emailMismatchTitle') }}
          </h3>
          <button
            type="button"
            class="flex size-8 shrink-0 items-center justify-center rounded-full text-muted-foreground transition-colors hover:bg-secondary hover:text-foreground"
            :aria-label="t('checkout.emailMismatchCancel')"
            @click="emit('cancel')"
          >
            <X class="size-4" :stroke-width="2" />
          </button>
        </div>

        <div class="px-6 pb-2">
          <p class="text-sm leading-relaxed text-muted-foreground">{{ t('checkout.emailMismatchBody') }}</p>
          <div class="mt-4 space-y-2 rounded-2xl bg-secondary px-4 py-3 text-sm">
            <div class="flex flex-wrap gap-x-2">
              <span class="text-muted-foreground">{{ t('checkout.emailMismatchLoginEmail') }}：</span>
              <span class="break-all font-medium text-foreground">{{ loginEmail }}</span>
            </div>
            <div class="flex flex-wrap gap-x-2">
              <span class="text-muted-foreground">{{ t('checkout.emailMismatchRegisterEmail') }}：</span>
              <span class="break-all font-medium text-foreground">{{ registerEmail }}</span>
            </div>
          </div>
        </div>

        <div class="flex flex-col-reverse gap-3 px-6 pb-6 pt-4 sm:flex-row sm:justify-end">
          <Button variant="outline" class="w-full rounded-xl sm:w-auto" @click="emit('cancel')">
            {{ t('checkout.emailMismatchCancel') }}
          </Button>
          <Button class="w-full rounded-xl sm:w-auto" @click="emit('confirm')">
            {{ t('checkout.emailMismatchConfirm') }}
          </Button>
        </div>
      </div>
    </div>
  </Teleport>
</template>
