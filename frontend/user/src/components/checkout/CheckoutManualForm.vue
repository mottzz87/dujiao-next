<template>
  <div
    v-if="manualFormProducts.length"
    class="rounded-2xl border bg-card text-card-foreground p-6"
  >
    <h2 class="mb-2 text-lg font-bold text-foreground">{{ t('checkout.manualFormTitle') }}</h2>
    <p class="mb-4 text-xs text-muted-foreground">{{ t('checkout.manualFormTip') }}</p>
    <div class="space-y-5">
      <div
        v-for="manualItem in manualFormProducts"
        :key="manualItem.itemKey"
        class="rounded-2xl bg-secondary/60 p-4"
      >
        <h3 class="mb-3 text-sm font-semibold text-foreground">{{ manualItemTitle(manualItem) }}</h3>
        <div class="grid grid-cols-1 gap-x-4 gap-y-5 md:grid-cols-2">
          <div v-for="field in manualItem.fields" :key="`${manualItem.itemKey}-${field.key}`" class="space-y-1.5">
            <label class="block text-[13px] font-medium text-muted-foreground">
              {{ getManualFieldLabel(field) }}
              <span v-if="field.required" class="ml-1 text-destructive">*</span>
            </label>

            <Textarea
              v-if="field.type === 'textarea'"
              :model-value="getFieldValue(manualItem.itemKey, field.key)"
              @update:model-value="updateFieldValue(manualItem.itemKey, field.key, $event)"
              rows="3"
              class="bg-card"
              :placeholder="getManualFieldPlaceholder(field)"
            />

            <Select
              v-else-if="field.type === 'select'"
              :model-value="getFieldValue(manualItem.itemKey, field.key)"
              @update:model-value="updateFieldValue(manualItem.itemKey, field.key, $event)"
            >
              <SelectTrigger class="h-10 w-full bg-card">
                <SelectValue :placeholder="t('checkout.manualFormSelectPlaceholder')" />
              </SelectTrigger>
              <SelectContent>
                <SelectItem v-for="option in field.options" :key="option" :value="option">{{ option }}</SelectItem>
              </SelectContent>
            </Select>

            <div v-else-if="field.type === 'radio'" class="flex flex-wrap gap-2">
              <label v-for="option in field.options" :key="option" class="inline-flex h-9 cursor-pointer items-center gap-2 rounded-full bg-card px-3.5 text-sm text-foreground">
                <input
                  :checked="getFieldValue(manualItem.itemKey, field.key) === option"
                  @change="updateFieldValue(manualItem.itemKey, field.key, option)"
                  type="radio"
                  :name="`manual-radio-${manualItem.itemKey}-${field.key}`"
                  :value="option"
                  class="h-4 w-4 shrink-0 appearance-none rounded-full border border-input bg-card transition-[border-width] checked:border-[5px] checked:border-foreground focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary [.vault-tokens_&]:checked:border-primary"
                />
                <span>{{ option }}</span>
              </label>
            </div>

            <div v-else-if="field.type === 'checkbox'" class="flex flex-wrap gap-2">
              <label v-for="option in field.options" :key="option" class="inline-flex h-9 cursor-pointer items-center gap-2 rounded-full bg-card px-3.5 text-sm text-foreground">
                <Checkbox
                  :model-value="isCheckboxChecked(manualItem.itemKey, field.key, option)"
                  @update:model-value="toggleCheckboxValue(manualItem.itemKey, field.key, option, $event === true)"
                />
                <span>{{ option }}</span>
              </label>
            </div>

            <template v-else-if="isDateField(field)">
              <Input
                :model-value="getFieldValue(manualItem.itemKey, field.key)"
                @update:model-value="updateFieldValue(manualItem.itemKey, field.key, $event)"
                @keydown.prevent
                @click="openDatePicker"
                type="date"
                :min="earliestDateString"
                class="h-10 cursor-pointer bg-card"
              />
              <p v-if="getManualFieldPlaceholder(field)" class="text-xs font-semibold text-primary">
                {{ getManualFieldPlaceholder(field) }}
              </p>
            </template>

            <Input
              v-else
              :model-value="getFieldValue(manualItem.itemKey, field.key)"
              @update:model-value="updateFieldValue(manualItem.itemKey, field.key, $event)"
              :type="field.type === 'number' ? 'number' : field.type === 'email' ? 'email' : field.type === 'phone' ? 'tel' : 'text'"
              :placeholder="getManualFieldPlaceholder(field)"
              class="h-10 bg-card"
            />

            <p
              v-if="submitAttempted && manualFieldError(manualItem.itemKey, field.key)"
              class="text-xs text-destructive"
            >
              {{ manualFieldError(manualItem.itemKey, field.key) }}
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { watch } from 'vue'
import { useI18n } from 'vue-i18n'
import { useLocalized } from '../../composables/useProduct'
import { Input } from '@/components/ui/input'
import { Checkbox } from '@/components/ui/checkbox'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'
import { Textarea } from '@/components/ui/textarea'

interface ManualFormField {
  key: string
  type: string
  required: boolean
  label?: Record<string, string>
  placeholder?: Record<string, string>
  regex?: string
  min?: number
  max?: number
  max_len?: number
  options: string[]
}

interface ManualFormProduct {
  itemKey: string
  productId: number
  title: any
  fields: ManualFormField[]
  skuCount: number
}

const props = defineProps<{
  manualFormProducts: ManualFormProduct[]
  modelValue: Record<string, Record<string, any>>
  submitAttempted: boolean
  getManualFieldLabel: (field: ManualFormField) => string
  getManualFieldPlaceholder: (field: ManualFormField) => string
  manualFieldError: (itemKey: string, fieldKey: string) => string
}>()

const emit = defineEmits<{
  (e: 'update:modelValue', value: Record<string, Record<string, any>>): void
}>()

const { t } = useI18n()
const { getLocalizedText } = useLocalized()

const manualItemTitle = (manualItem: ManualFormProduct) => {
  const productTitle = getLocalizedText(manualItem.title)
  if (manualItem.skuCount <= 1) return productTitle
  return `${productTitle} (${t('checkout.manualFormAppliesToSkuCount', { count: manualItem.skuCount })})`
}

// 系统表单无 date 类型：日期字段（key 含 date 或标签含「日期」）在前端渲染原生日期选择器，只选日期不选时间
const isDateField = (field: ManualFormField) => {
  if (field.type !== 'text') return false
  if (/(^|_)date(_|$)/.test(field.key)) return true
  return Object.values(field.label || {}).some((text) => String(text).includes('日期'))
}

// 预约按北京时间 22:00–23:00 处理：最早可选日期以 Asia/Shanghai 为准（不随买家时区漂移），
// 北京时间 23:00 后当天时段已过，默认与 min 一起跳到次日
const earliestDateString = (() => {
  const parts = new Intl.DateTimeFormat('en-CA', {
    timeZone: 'Asia/Shanghai',
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    hourCycle: 'h23',
  }).formatToParts(new Date())
  const get = (type: string) => Number(parts.find((part) => part.type === type)?.value)
  const date = new Date(Date.UTC(get('year'), get('month') - 1, get('day')))
  if (get('hour') >= 23) date.setUTCDate(date.getUTCDate() + 1)
  return date.toISOString().slice(0, 10)
})()

// 日期只能点选：点击整框打开日历，键盘输入已在模板 @keydown.prevent 拦截
const openDatePicker = (event: MouseEvent) => {
  const input = event.currentTarget as HTMLInputElement | null
  try {
    input?.showPicker?.()
  } catch {
    // 部分浏览器不支持 showPicker，点击原生控件本身仍可打开日历
  }
}

const getFieldValue = (itemKey: string, fieldKey: string) => {
  return props.modelValue[itemKey]?.[fieldKey] ?? ''
}

const updateFieldValue = (itemKey: string, fieldKey: string, value: any) => {
  const updated = { ...props.modelValue }
  if (!updated[itemKey]) {
    updated[itemKey] = {}
  }
  updated[itemKey] = { ...updated[itemKey], [fieldKey]: value }
  emit('update:modelValue', updated)
}

// 日期字段默认最早可选日期（北京时间 23:00 前为当天，之后为次日）
watch(
  () => props.manualFormProducts,
  (items) => {
    const updated = { ...props.modelValue }
    let changed = false
    for (const item of items) {
      for (const field of item.fields) {
        if (isDateField(field) && !updated[item.itemKey]?.[field.key]) {
          updated[item.itemKey] = { ...updated[item.itemKey], [field.key]: earliestDateString }
          changed = true
        }
      }
    }
    if (changed) emit('update:modelValue', updated)
  },
  { immediate: true },
)

const isCheckboxChecked = (itemKey: string, fieldKey: string, option: string) => {
  const value = props.modelValue[itemKey]?.[fieldKey]
  return Array.isArray(value) && value.includes(option)
}

const toggleCheckboxValue = (itemKey: string, fieldKey: string, option: string, checked: boolean) => {
  const current = props.modelValue[itemKey]?.[fieldKey]
  const list = Array.isArray(current) ? [...current] : []
  if (checked) {
    if (!list.includes(option)) list.push(option)
  } else {
    const idx = list.indexOf(option)
    if (idx !== -1) list.splice(idx, 1)
  }
  updateFieldValue(itemKey, fieldKey, list)
}
</script>
