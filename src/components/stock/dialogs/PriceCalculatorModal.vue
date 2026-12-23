<template>
  <Dialog :open="visible" @update:open="$emit('close')">
    <DialogContent class="sm:max-w-md">
      <!-- 标题栏 -->
      <DialogHeader>
        <DialogTitle class="flex items-center gap-2">
          <TrendingUp class="h-5 w-5 text-blue-500" />
          涨跌幅计算器
        </DialogTitle>
        <DialogDescription> 快速计算两价涨跌幅或涨停/跌停价格 </DialogDescription>
      </DialogHeader>

      <!-- 类型切换 Tabs -->
      <Tabs v-model="calcType" class="w-full">
        <TabsList class="grid w-full grid-cols-2">
          <TabsTrigger value="etf">ETF</TabsTrigger>
          <TabsTrigger value="stock">个股</TabsTrigger>
        </TabsList>

        <!-- 个股涨跌幅限制选择 -->
        <div v-if="calcType === 'stock'" class="mt-4 flex items-center gap-3">
          <Label class="text-sm whitespace-nowrap">涨跌幅限制</Label>
          <Select v-model="limitRate">
            <SelectTrigger class="flex-1">
              <SelectValue placeholder="选择涨跌幅限制" />
            </SelectTrigger>
            <SelectContent>
              <SelectItem v-for="opt in limitOptions" :key="opt.value" :value="opt.value">
                {{ opt.label }}
              </SelectItem>
            </SelectContent>
          </Select>
        </div>

        <!-- ETF 提示 -->
        <div
          v-if="calcType === 'etf'"
          class="text-muted-foreground mt-3 flex items-center gap-1.5 text-xs"
        >
          <Info class="h-3.5 w-3.5" />
          ETF 默认涨跌幅限制为 10%
        </div>
      </Tabs>

      <!-- 计算模式切换 -->
      <div class="mt-4 flex items-center gap-3">
        <Label class="text-sm whitespace-nowrap">计算模式</Label>
        <Select v-model="mode">
          <SelectTrigger class="flex-1">
            <SelectValue placeholder="选择计算模式" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="compare">两价对比</SelectItem>
            <SelectItem value="limit">涨停/跌停计算</SelectItem>
          </SelectContent>
        </Select>
      </div>

      <!-- 分隔线 -->
      <Separator class="my-2" />

      <!-- ====== 模式 A：两价对比 ====== -->
      <div v-if="mode === 'compare'" class="space-y-4">
        <div class="space-y-2">
          <Label for="price1">基准价格（原价）</Label>
          <div class="relative">
            <Input
              id="price1"
              v-model="price1"
              type="number"
              step="0.001"
              min="0"
              placeholder="请输入原价"
              :class="price1Error && 'border-destructive ring-destructive/20'"
            />
            <span class="text-muted-foreground absolute top-1/2 right-3 -translate-y-1/2 text-sm"
              >元</span
            >
          </div>
          <p v-if="price1Error" class="text-destructive text-xs">{{ price1Error }}</p>
        </div>

        <div class="flex justify-center">
          <ArrowDown class="text-muted-foreground/50 h-5 w-5" />
        </div>

        <div class="space-y-2">
          <Label for="price2">对比价格（现价）</Label>
          <div class="relative">
            <Input
              id="price2"
              v-model="price2"
              type="number"
              step="0.001"
              min="0"
              placeholder="请输入现价"
              :class="price2Error && 'border-destructive ring-destructive/20'"
            />
            <span class="text-muted-foreground absolute top-1/2 right-3 -translate-y-1/2 text-sm"
              >元</span
            >
          </div>
          <p v-if="price2Error" class="text-destructive text-xs">{{ price2Error }}</p>
        </div>
      </div>

      <!-- ====== 模式 B：涨停/跌停计算 ====== -->
      <div v-if="mode === 'limit'" class="space-y-4">
        <div class="space-y-2">
          <Label for="basePrice">当前价格（昨收价）</Label>
          <div class="relative">
            <Input
              id="basePrice"
              v-model="basePrice"
              type="number"
              step="0.001"
              min="0"
              placeholder="请输入昨收价格"
              :class="basePriceError && 'border-destructive ring-destructive/20'"
            />
            <span class="text-muted-foreground absolute top-1/2 right-3 -translate-y-1/2 text-sm"
              >元</span
            >
          </div>
          <p v-if="basePriceError" class="text-destructive text-xs">{{ basePriceError }}</p>
        </div>
      </div>

      <!-- ====== 结果展示区 ====== -->
      <Card v-if="showResult" class="border shadow-none" :class="resultCardClass">
        <CardContent class="pt-4">
          <!-- 模式 A 结果 -->
          <template v-if="mode === 'compare'">
            <div class="space-y-2 text-center">
              <div class="flex items-center justify-center gap-2">
                <TrendingUp v-if="diff > 0" class="h-6 w-6 text-red-500" />
                <TrendingDown v-else-if="diff < 0" class="h-6 w-6 text-green-500" />
                <Minus v-else class="text-muted-foreground h-6 w-6" />
                <span class="text-2xl font-bold" :class="resultTextClass">{{ diffText }}</span>
              </div>
              <div class="text-4xl font-black tracking-tight" :class="resultTextClass">
                {{ percentText }}
              </div>
              <p class="text-muted-foreground text-sm"> {{ price1 }} 元 → {{ price2 }} 元 </p>
            </div>
          </template>

          <!-- 模式 B 结果 -->
          <template v-if="mode === 'limit'">
            <div class="grid grid-cols-2 gap-3">
              <!-- 涨停 -->
              <div
                class="rounded-lg border border-red-200 bg-red-50 p-3 text-center dark:border-red-800 dark:bg-red-950/30"
              >
                <div class="mb-1 text-xs font-medium text-red-500">🔺 涨停价</div>
                <div class="text-2xl font-bold text-red-600 dark:text-red-400">{{
                  upLimitPrice
                }}</div>
                <div class="mt-1 text-xs text-red-400">+{{ upLimitDiff }} 元</div>
              </div>
              <!-- 跌停 -->
              <div
                class="rounded-lg border border-green-200 bg-green-50 p-3 text-center dark:border-green-800 dark:bg-green-950/30"
              >
                <div class="mb-1 text-xs font-medium text-green-500">🔻 跌停价</div>
                <div class="text-2xl font-bold text-green-600 dark:text-green-400">{{
                  downLimitPrice
                }}</div>
                <div class="mt-1 text-xs text-green-400">-{{ downLimitDiff }} 元</div>
              </div>
            </div>
            <p class="text-muted-foreground mt-3 text-center text-xs">
              基于 {{ basePrice }} 元，涨跌幅限制 {{ (limitRate * 100).toFixed(0) }}%
            </p>
          </template>
        </CardContent>
      </Card>

      <!-- 底部操作栏 -->
      <DialogFooter class="gap-2">
        <Button variant="outline" @click="resetAll">
          <RotateCcw class="mr-1 h-4 w-4" />
          重置
        </Button>
        <Button @click="$emit('close')"> 关闭 </Button>
      </DialogFooter>
    </DialogContent>
  </Dialog>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
  DialogDescription,
  DialogFooter,
} from '@/components/ui/dialog'
import { Tabs, TabsList, TabsTrigger } from '@/components/ui/tabs'
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from '@/components/ui/select'
import { Separator } from '@/components/ui/separator'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { Card, CardContent } from '@/components/ui/card'
import { TrendingUp, TrendingDown, ArrowDown, Minus, Info, RotateCcw } from 'lucide-vue-next'

// ─── Props & Emits ───
defineProps({
  visible: { type: Boolean, default: false },
})
defineEmits(['close'])

// ─── 常量 ───
const limitOptions = [
  { label: '主板 10%', value: 0.1 },
  { label: '创业板 / 科创板 20%', value: 0.2 },
  { label: '北交所 30%', value: 0.3 },
]

// ─── 状态 ───
const calcType = ref('etf')
const mode = ref('compare')
const limitRate = ref(0.1)
const price1 = ref('')
const price2 = ref('')
const basePrice = ref('')

// ─── 校验 ───
const price1Error = computed(() => {
  if (price1.value === '' || price1.value === null) return ''
  const v = parseFloat(price1.value)
  if (isNaN(v) || v <= 0) return '请输入大于 0 的有效价格'
  return ''
})

const price2Error = computed(() => {
  if (price2.value === '' || price2.value === null) return ''
  const v = parseFloat(price2.value)
  if (isNaN(v) || v <= 0) return '请输入大于 0 的有效价格'
  return ''
})

const basePriceError = computed(() => {
  if (basePrice.value === '' || basePrice.value === null) return ''
  const v = parseFloat(basePrice.value)
  if (isNaN(v) || v <= 0) return '请输入大于 0 的有效价格'
  return ''
})

// ─── 计算逻辑（模式 A） ───
const diff = computed(() => {
  const p1 = parseFloat(price1.value)
  const p2 = parseFloat(price2.value)
  if (isNaN(p1) || isNaN(p2) || p1 <= 0) return null
  return round2(p2 - p1)
})

const percent = computed(() => {
  const p1 = parseFloat(price1.value)
  const p2 = parseFloat(price2.value)
  if (isNaN(p1) || isNaN(p2) || p1 <= 0) return null
  return round2(((p2 - p1) / p1) * 100)
})

const diffText = computed(() => {
  if (diff.value === null) return ''
  const d = diff.value
  if (d > 0) return `+${d.toFixed(3)} 元`
  if (d < 0) return `${d.toFixed(3)} 元`
  return '0.000 元'
})

const percentText = computed(() => {
  if (percent.value === null) return ''
  const p = percent.value
  if (p > 0) return `+${p.toFixed(2)}%`
  if (p < 0) return `${p.toFixed(2)}%`
  return '0.00%'
})

// ─── 计算逻辑（模式 B） ───
function roundToCent(val: number) {
  return Math.round(val * 100) / 100
}

const upLimitPrice = computed(() => {
  const p = parseFloat(basePrice.value)
  if (isNaN(p) || p <= 0) return '--'
  return roundToCent(p * (1 + Number(limitRate.value))).toFixed(2)
})

const downLimitPrice = computed(() => {
  const p = parseFloat(basePrice.value)
  if (isNaN(p) || p <= 0) return '--'
  return roundToCent(p * (1 - Number(limitRate.value))).toFixed(2)
})

const upLimitDiff = computed(() => {
  const p = parseFloat(basePrice.value)
  if (isNaN(p) || p <= 0) return '--'
  return roundToCent(p * Number(limitRate.value)).toFixed(2)
})

const downLimitDiff = computed(() => {
  const p = parseFloat(basePrice.value)
  if (isNaN(p) || p <= 0) return '--'
  return roundToCent(p * Number(limitRate.value)).toFixed(2)
})

// ─── 结果区状态 ───
const showResult = computed(() => {
  if (mode.value === 'compare') {
    return diff.value !== null && !price1Error.value && !price2Error.value
  }
  if (mode.value === 'limit') {
    const p = parseFloat(basePrice.value)
    return !isNaN(p) && p > 0 && !basePriceError.value
  }
  return false
})

const isUp = computed(() => (diff.value ?? 0) > 0)
const isDown = computed(() => (diff.value ?? 0) < 0)

const resultCardClass = computed(() => {
  if (mode.value === 'limit')
    return 'bg-blue-50/50 dark:bg-blue-950/20 border-blue-200 dark:border-blue-800'
  if (isUp.value) return 'bg-red-50/50 dark:bg-red-950/20 border-red-200 dark:border-red-800'
  if (isDown.value)
    return 'bg-green-50/50 dark:bg-green-950/20 border-green-200 dark:border-green-800'
  return ''
})

const resultTextClass = computed(() => {
  if (isUp.value) return 'text-red-600 dark:text-red-400'
  if (isDown.value) return 'text-green-600 dark:text-green-400'
  return 'text-muted-foreground'
})

// ─── 工具 ───
function round2(val: number) {
  return Math.round(val * 10000) / 10000
}

function resetAll() {
  price1.value = ''
  price2.value = ''
  basePrice.value = ''
  calcType.value = 'etf'
  mode.value = 'compare'
  limitRate.value = 0.1
}
</script>
