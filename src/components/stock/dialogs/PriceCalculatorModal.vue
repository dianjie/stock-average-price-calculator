//src\components\stock\dialogs\PriceCalculatorModal.vue
<template>
  <Dialog :open="visible" @update:open="$emit('close')">
    <DialogContent class="flex max-h-[85vh] flex-col overflow-hidden sm:max-w-md">
      <!-- 标题栏 -->
      <DialogHeader class="shrink-0">
        <DialogTitle class="flex items-center gap-2">
          <TrendingUp class="h-5 w-5 text-blue-500" />
          涨跌幅 / 盈亏计算器
        </DialogTitle>
        <DialogDescription> 计算涨跌幅、涨跌停价，或模拟一笔买卖的盈亏 </DialogDescription>
      </DialogHeader>

      <!-- 可滚动主体 -->
      <div class="-mr-2 flex-1 space-y-4 overflow-y-auto pr-2">
        <!-- 类型切换 Tabs（默认跟随 stock.type，可手动切换试算） -->
        <Tabs :model-value="calcType" class="w-full" @update:model-value="onTypeChange">
          <TabsList class="grid w-full grid-cols-3">
            <TabsTrigger value="ETF">ETF</TabsTrigger>
            <TabsTrigger value="A股">个股</TabsTrigger>
            <TabsTrigger value="积存金">积存金</TabsTrigger>
          </TabsList>

          <!-- 个股涨跌幅限制选择 -->
          <div v-if="calcType === 'A股'" class="mt-4 flex items-center gap-3">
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
            v-if="calcType === 'ETF'"
            class="text-muted-foreground mt-3 flex items-center gap-1.5 text-xs"
          >
            <Info class="h-3.5 w-3.5" />
            ETF 默认涨跌幅限制为 10%，免印花税
          </div>

          <!-- 积存金提示 -->
          <div
            v-if="calcType === '积存金'"
            class="text-muted-foreground mt-3 flex items-center gap-1.5 text-xs"
          >
            <Info class="h-3.5 w-3.5" />
            积存金无涨跌停限制，卖出按积存金卖出费率计费
          </div>
        </Tabs>

        <!-- 计算模式切换 -->
        <div class="flex items-center gap-3">
          <Label class="text-sm whitespace-nowrap">计算模式</Label>
          <Select v-model="mode">
            <SelectTrigger class="flex-1">
              <SelectValue placeholder="选择计算模式" />
            </SelectTrigger>
            <SelectContent>
              <SelectItem value="compare">两价对比</SelectItem>
              <SelectItem value="trade">模拟买卖盈亏</SelectItem>
              <SelectItem v-if="calcType !== '积存金'" value="limit">涨停/跌停计算</SelectItem>
            </SelectContent>
          </Select>
        </div>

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

        <!-- ====== 模式 A2：模拟买卖盈亏 ====== -->
        <div v-if="mode === 'trade'" class="space-y-4">
          <div class="space-y-2">
            <div class="flex items-center justify-between">
              <Label for="buyPrice">买入价</Label>
              <button
                v-if="hasBreakEven"
                type="button"
                class="text-primary text-xs hover:underline"
                @click="buyPrice = String(stats!.breakEvenPrice)"
              >
                填入成本价 {{ formatPrice(stats!.breakEvenPrice) }}
              </button>
            </div>
            <div class="relative">
              <Input
                id="buyPrice"
                v-model="buyPrice"
                type="number"
                step="0.001"
                min="0"
                placeholder="请输入买入价"
                :class="buyPriceError && 'border-destructive ring-destructive/20'"
              />
              <span class="text-muted-foreground absolute top-1/2 right-3 -translate-y-1/2 text-sm"
                >元</span
              >
            </div>
            <p v-if="buyPriceError" class="text-destructive text-xs">{{ buyPriceError }}</p>
          </div>

          <div class="space-y-2">
            <Label for="sellPrice">卖出价</Label>
            <div class="relative">
              <Input
                id="sellPrice"
                v-model="sellPrice"
                type="number"
                step="0.001"
                min="0"
                placeholder="请输入卖出价"
                :class="sellPriceError && 'border-destructive ring-destructive/20'"
              />
              <span class="text-muted-foreground absolute top-1/2 right-3 -translate-y-1/2 text-sm"
                >元</span
              >
            </div>
            <p v-if="sellPriceError" class="text-destructive text-xs">{{ sellPriceError }}</p>
          </div>

          <div class="space-y-2">
            <div class="flex items-center justify-between">
              <Label for="qty">持有数量（股 / 份 / 克）</Label>
              <button
                v-if="hasQty"
                type="button"
                class="text-primary text-xs hover:underline"
                @click="qty = String(stats!.currentQuantity)"
              >
                填入持仓 {{ stats!.currentQuantity }}
              </button>
            </div>
            <Input
              id="qty"
              v-model="qty"
              type="number"
              step="1"
              min="0"
              placeholder="请输入数量"
              :class="qtyError && 'border-destructive ring-destructive/20'"
            />
            <p v-if="qtyError" class="text-destructive text-xs">{{ qtyError }}</p>
          </div>

          <!-- 费用：复用 feeCalculator，只读展示 -->
          <div class="space-y-2">
            <div class="flex items-center justify-between">
              <Label class="inline-flex items-center gap-1">
                费用
                <TooltipProvider :delay-duration="200">
                  <Tooltip>
                    <TooltipTrigger class="inline-flex cursor-help">
                      <Info class="text-muted-foreground size-3" />
                    </TooltipTrigger>
                    <TooltipContent class="max-w-64">
                      按「设置 - 费用设置」中的费率自动计算，买入 / 卖出分别计费后合计。ETF
                      免印花税，积存金仅卖出收卖出费。
                    </TooltipContent>
                  </Tooltip>
                </TooltipProvider>
              </Label>
              <button
                type="button"
                class="text-primary text-xs hover:underline"
                @click="showFeeDetail = !showFeeDetail"
              >
                {{ showFeeDetail ? '收起明细' : '查看明细' }}
              </button>
            </div>

            <div v-if="showFeeDetail" class="bg-muted/50 space-y-1 rounded-md p-2.5 text-xs">
              <div class="flex justify-between">
                <span class="text-muted-foreground">标的类型</span>
                <span class="tabular-nums">
                  {{ calcType
                  }}{{ calcType === 'A股' ? (isShanghai ? '（沪市）' : '（非沪市）') : '' }}
                </span>
              </div>
              <template v-if="calcType === 'A股'">
                <div class="flex justify-between">
                  <span class="text-muted-foreground">佣金率</span>
                  <span class="tabular-nums">
                    {{ (activeFeeSettings.commission * 100).toFixed(4) }}%（最低
                    {{ activeFeeSettings.minCommission }} 元）
                  </span>
                </div>
                <div class="flex justify-between">
                  <span class="text-muted-foreground">印花税（仅卖出）</span>
                  <span class="tabular-nums"
                    >{{ (activeFeeSettings.stampTax * 100).toFixed(4) }}%</span
                  >
                </div>
                <div class="flex justify-between">
                  <span class="text-muted-foreground"
                    >过户费{{ isShanghai ? '（沪市）' : '（非沪市免）' }}</span
                  >
                  <span class="tabular-nums"
                    >{{ (activeFeeSettings.transferFee * 100).toFixed(4) }}%</span
                  >
                </div>
              </template>
              <template v-else-if="calcType === 'ETF'">
                <div class="flex justify-between">
                  <span class="text-muted-foreground">佣金率</span>
                  <span class="tabular-nums"
                    >{{ (activeFeeSettings.etfCommission * 100).toFixed(4) }}%</span
                  >
                </div>
                <div class="flex justify-between">
                  <span class="text-muted-foreground">印花税 / 过户费</span>
                  <span class="tabular-nums">免收</span>
                </div>
              </template>
              <template v-else>
                <div class="flex justify-between">
                  <span class="text-muted-foreground">积存金卖出费</span>
                  <span class="tabular-nums"
                    >{{ (activeFeeSettings.goldSellFeeRate * 100).toFixed(4) }}%</span
                  >
                </div>
              </template>
              <p class="text-muted-foreground mt-1 text-[11px]">
                如需修改费率，请前往「设置 - 费用设置」
              </p>
            </div>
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
                  <TrendingUp v-if="(diff ?? 0) > 0" class="h-6 w-6 text-red-500" />
                  <TrendingDown v-else-if="(diff ?? 0) < 0" class="h-6 w-6 text-green-500" />
                  <Minus v-else class="text-muted-foreground h-6 w-6" />
                  <span class="text-2xl font-bold" :class="resultTextClass">{{ diffText }}</span>
                </div>
                <div class="text-4xl font-black tracking-tight" :class="resultTextClass">
                  {{ percentText }}
                </div>
                <p class="text-muted-foreground text-sm"> {{ price1 }} 元 → {{ price2 }} 元 </p>
              </div>

              <div v-if="hasBreakEven" class="mt-4 grid grid-cols-2 gap-3 border-t pt-3">
                <div class="bg-muted/50 rounded-lg p-2.5 text-center">
                  <div class="text-muted-foreground mb-0.5 text-xs">成本价</div>
                  <div class="text-sm font-semibold tabular-nums">
                    {{ formatPrice(stats?.breakEvenPrice) }}
                  </div>
                </div>
                <div class="bg-muted/50 rounded-lg p-2.5 text-center">
                  <div class="text-muted-foreground mb-0.5 text-xs">相对成本盈亏</div>
                  <div class="text-sm font-bold tabular-nums" :class="pnlVsCostTextClass">
                    {{ pnlVsCostText }}
                  </div>
                </div>
                <div class="bg-muted/50 rounded-lg p-2.5 text-center">
                  <div class="text-muted-foreground mb-0.5 text-xs">每份盈亏</div>
                  <div class="text-sm font-semibold tabular-nums" :class="pnlVsCostTextClass">
                    {{ pnlPerUnitText }}
                  </div>
                </div>
                <div class="bg-muted/50 rounded-lg p-2.5 text-center">
                  <div class="text-muted-foreground mb-0.5 text-xs">涨跌幅</div>
                  <div class="text-sm font-semibold tabular-nums" :class="resultTextClass">
                    {{ percentText }}
                  </div>
                </div>
              </div>
            </template>

            <!-- 模式 A2 结果：模拟买卖盈亏 -->
            <template v-if="mode === 'trade'">
              <div class="space-y-3">
                <div class="text-center">
                  <div class="text-muted-foreground mb-1 inline-flex items-center gap-1 text-xs">
                    本次买卖净盈亏
                    <TooltipProvider :delay-duration="200">
                      <Tooltip>
                        <TooltipTrigger class="inline-flex cursor-help">
                          <Info class="size-3" />
                        </TooltipTrigger>
                        <TooltipContent class="max-w-56">
                          已扣除买入与卖出双边费用后的净盈亏
                        </TooltipContent>
                      </Tooltip>
                    </TooltipProvider>
                  </div>
                  <div
                    class="text-4xl font-black tracking-tight tabular-nums"
                    :class="tradePnlClass"
                  >
                    {{ tradePnlText }}
                  </div>
                  <div class="mt-1 text-sm font-semibold tabular-nums" :class="tradePnlClass">
                    {{ tradePnlPercentText }}
                  </div>
                </div>

                <div class="grid grid-cols-2 gap-3 border-t pt-3">
                  <div class="bg-muted/50 rounded-lg p-2.5 text-center">
                    <div class="text-muted-foreground mb-0.5 text-xs">买入投入</div>
                    <div class="text-sm font-semibold tabular-nums">{{ tradeBuyAmountText }}</div>
                  </div>
                  <div class="bg-muted/50 rounded-lg p-2.5 text-center">
                    <div class="text-muted-foreground mb-0.5 text-xs">卖出收入</div>
                    <div class="text-sm font-semibold tabular-nums">{{ tradeSellAmountText }}</div>
                  </div>
                  <div class="bg-muted/50 rounded-lg p-2.5 text-center">
                    <div class="text-muted-foreground mb-0.5 text-xs">每份盈亏</div>
                    <div class="text-sm font-semibold tabular-nums" :class="tradePnlClass">
                      {{ tradePerUnitText }}
                    </div>
                  </div>
                  <div class="bg-muted/50 rounded-lg p-2.5 text-center">
                    <div class="text-muted-foreground mb-0.5 text-xs">费用合计</div>
                    <div class="text-sm font-semibold tabular-nums">{{ tradeFeeText }}</div>
                  </div>
                </div>

                <!-- 费用拆分（买卖双边，来自 feeCalculator） -->
                <div
                  class="text-muted-foreground space-y-0.5 border-t pt-2 text-center text-[11px]"
                >
                  <div>买入费用 {{ buyFeeText }} ｜ 卖出费用 {{ sellFeeText }}</div>
                </div>

                <p v-if="hasBreakEven" class="text-muted-foreground text-center text-xs">
                  成本价 {{ formatPrice(stats!.breakEvenPrice) }} 元；按成本价持有
                  {{ qty || 0 }} 份的投入约 {{ tradeCostBasisText }} 元
                </p>
              </div>
            </template>

            <!-- 模式 B 结果 -->
            <template v-if="mode === 'limit'">
              <div class="grid grid-cols-2 gap-3">
                <div
                  class="rounded-lg border border-red-200 bg-red-50 p-3 text-center dark:border-red-800 dark:bg-red-950/30"
                >
                  <div class="mb-1 text-xs font-medium text-red-500">🔺 涨停价</div>
                  <div class="text-2xl font-bold text-red-600 dark:text-red-400">
                    {{ upLimitPrice }}
                  </div>
                  <div class="mt-1 text-xs text-red-400">+{{ upLimitDiff }} 元</div>
                  <div
                    v-if="hasBreakEven"
                    class="mt-1 text-xs"
                    :class="pnlTextClassFor(upLimitNumeric)"
                  >
                    成本 {{ pnlPercentTextFor(upLimitNumeric) }}
                  </div>
                </div>
                <div
                  class="rounded-lg border border-green-200 bg-green-50 p-3 text-center dark:border-green-800 dark:bg-green-950/30"
                >
                  <div class="mb-1 text-xs font-medium text-green-500">🔻 跌停价</div>
                  <div class="text-2xl font-bold text-green-600 dark:text-green-400">
                    {{ downLimitPrice }}
                  </div>
                  <div class="mt-1 text-xs text-green-400">-{{ downLimitDiff }} 元</div>
                  <div
                    v-if="hasBreakEven"
                    class="mt-1 text-xs"
                    :class="pnlTextClassFor(downLimitNumeric)"
                  >
                    成本 {{ pnlPercentTextFor(downLimitNumeric) }}
                  </div>
                </div>
              </div>
              <p class="text-muted-foreground mt-3 text-center text-xs">
                基于 {{ basePrice }} 元，涨跌幅限制 {{ (limitRate * 100).toFixed(0) }}%
              </p>
            </template>
          </CardContent>
        </Card>
      </div>

      <!-- 底部操作栏 -->
      <DialogFooter class="shrink-0 gap-2 border-t pt-3">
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
import { ref, computed, watchEffect } from 'vue'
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
import { Tooltip, TooltipContent, TooltipProvider, TooltipTrigger } from '@/components/ui/tooltip'
import { TrendingUp, TrendingDown, ArrowDown, Minus, Info, RotateCcw } from 'lucide-vue-next'
import type { StockStats, StockItem } from '@/utils/stockStats'
import type { FeeSettings } from '@/config/feeSettings'
import { calculateTransactionFee, getMarketType, resolveFeeSettings } from '@/utils/feeCalculator'

// ─── Props & Emits ───
const props = defineProps({
  visible: { type: Boolean, default: false },
  // 持仓统计：breakEvenPrice 作为成本价，currentQuantity 作为默认数量
  stockStats: { type: Object as () => StockStats, default: undefined },
  // 费用设置（全局）
  feeSettings: {
    type: Object as () => FeeSettings,
    default: () => ({
      commission: 0.00025,
      minCommission: 5,
      stampTax: 0.0005,
      transferFee: 0.00001,
      etfCommission: 0.0001,
      goldSellFeeRate: 0,
    }),
  },
  // 当前标的：决定类型（A股/ETF/积存金）、代码（判断是否沪市）、自定义费率
  stock: { type: Object as () => StockItem, default: undefined },
})
defineEmits(['close'])

// ─── 常量 ───
const limitOptions = [
  { label: '主板 10%', value: 0.1 },
  { label: '创业板 / 科创板 20%', value: 0.2 },
  { label: '北交所 30%', value: 0.3 },
]

// ─── 状态 ───
const calcType = ref<StockItem['type']>('ETF')
const mode = ref<'compare' | 'trade' | 'limit'>('compare')
const limitRate = ref(0.1)
const price1 = ref('')
const price2 = ref('')
const basePrice = ref('')
// 模拟买卖
const buyPrice = ref('')
const sellPrice = ref('')
const qty = ref('')
const showFeeDetail = ref(false)

// ─── 标的类型 / 沪市判断 ───
// 类型：以 Tabs 手动切换为准（打开时由 watchEffect 同步为 stock.type）
const stockType = computed<StockItem['type']>(() => calcType.value)

// 沪市判断：
// - 真实标的本身就是 A股 时，用它的 code 判断（600/601/603/605 等为沪市）
// - 手动从别的类型切到「A股」试算时，没有对应代码，默认按「非沪市」（不收过户费）
const realCode = computed(() => props.stock?.code ?? '')
const realIsAShare = computed(() => props.stock?.type === 'A股')
const isShanghai = computed(() =>
  realIsAShare.value ? getMarketType(realCode.value).startsWith('沪市') : false,
)

// 供 feeCalculator 使用的市场类型字符串
const marketTypeStr = computed(() => (isShanghai.value ? '沪市主板' : '深市主板'))

// 生效费率：优先标的自定义费率，否则用全局
const activeFeeSettings = computed(() =>
  resolveFeeSettings(props.feeSettings, props.stock?.customFeeSettings),
)

// 同步 Tabs 展示与真实标的类型
watchEffect(() => {
  if (props.stock?.type) calcType.value = props.stock.type
})

// Tabs 切换：切到积存金时若停在「涨跌停」模式，退回两价对比
function onTypeChange(v: string | number) {
  calcType.value = v as StockItem['type']
  if (v === '积存金' && mode.value === 'limit') mode.value = 'compare'
}

// ─── 校验 ───
const price1Error = computed(() => validPositive(price1.value))
const price2Error = computed(() => validPositive(price2.value))
const basePriceError = computed(() => validPositive(basePrice.value))
const buyPriceError = computed(() => validPositive(buyPrice.value))
const sellPriceError = computed(() => validPositive(sellPrice.value))
const qtyError = computed(() => {
  if (qty.value === '' || qty.value === null) return ''
  const v = parseFloat(qty.value)
  if (isNaN(v) || v < 0) return '请输入大于等于 0 的数量'
  return ''
})

function validPositive(v: string | number | null) {
  if (v === '' || v === null) return ''
  const n = parseFloat(String(v))
  if (isNaN(n) || n <= 0) return '请输入大于 0 的有效数值'
  return ''
}

// ─── 计算逻辑（模式 A：两价对比） ───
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
  const d = diff.value ?? 0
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

// ─── 计算逻辑（模式 B：涨跌停） ───
function roundToCent(val: number) {
  return Math.round(val * 100) / 100
}

const upLimitNumeric = computed(() => {
  const p = parseFloat(basePrice.value)
  if (isNaN(p) || p <= 0) return null
  return roundToCent(p * (1 + Number(limitRate.value)))
})

const downLimitNumeric = computed(() => {
  const p = parseFloat(basePrice.value)
  if (isNaN(p) || p <= 0) return null
  return roundToCent(p * (1 - Number(limitRate.value)))
})

const upLimitPrice = computed(() =>
  upLimitNumeric.value === null ? '--' : upLimitNumeric.value.toFixed(2),
)
const downLimitPrice = computed(() =>
  downLimitNumeric.value === null ? '--' : downLimitNumeric.value.toFixed(2),
)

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

// ─── 成本价 / 持仓 ───
const stats = computed(() => props.stockStats)
const hasBreakEven = computed(() => {
  const be = stats.value?.breakEvenPrice
  return typeof be === 'number' && !isNaN(be) && be > 0
})
const hasQty = computed(() => {
  const q = stats.value?.currentQuantity
  return typeof q === 'number' && !isNaN(q) && q > 0
})

function formatPrice(v: number | undefined, fix = 3): string {
  if (v === undefined || v === null || isNaN(v)) return '0.000'
  return Number(v).toFixed(fix)
}

const pnlPerUnit = computed<number | null>(() => {
  if (!hasBreakEven.value) return null
  const p2 = parseFloat(price2.value)
  if (isNaN(p2) || p2 <= 0) return null
  return round2(p2 - stats.value!.breakEvenPrice)
})

const pnlPerUnitText = computed(() => {
  const v = pnlPerUnit.value
  if (v === null) return '--'
  return `${v >= 0 ? '+' : ''}${v.toFixed(3)} 元`
})

const pnlVsCostPercent = computed<number | null>(() => {
  if (!hasBreakEven.value) return null
  const v = pnlPerUnit.value
  if (v === null) return null
  return round2((v / stats.value!.breakEvenPrice) * 100)
})

const pnlVsCostText = computed(() => {
  const p = pnlVsCostPercent.value
  if (p === null) return '--'
  return `${p >= 0 ? '+' : ''}${p.toFixed(2)}%`
})

const pnlVsCostTextClass = computed(() => {
  const v = pnlPerUnit.value
  if (v === null) return ''
  return v >= 0 ? 'text-red-600 dark:text-red-400' : 'text-green-600 dark:text-green-400'
})

// ─── 模拟买卖盈亏（费用复用 feeCalculator） ───
const tradeQty = computed(() => {
  const v = parseFloat(qty.value)
  if (isNaN(v) || v < 0) return null
  return v
})

const tradeBuyAmount = computed(() => {
  const p = parseFloat(buyPrice.value)
  const q = tradeQty.value
  if (isNaN(p) || p <= 0 || q === null) return null
  return round2(p * q)
})

const tradeSellAmount = computed(() => {
  const p = parseFloat(sellPrice.value)
  const q = tradeQty.value
  if (isNaN(p) || p <= 0 || q === null) return null
  return round2(p * q)
})

// 单边费用：直接交给 feeCalculator，口径与项目其他位置一致
function feeOf(type: '买入' | '卖出', price: number, q: number) {
  return calculateTransactionFee(
    type,
    price,
    q,
    stockType.value,
    marketTypeStr.value,
    activeFeeSettings.value,
  )
}

const buyFee = computed(() => {
  const p = parseFloat(buyPrice.value)
  const q = tradeQty.value
  if (isNaN(p) || p <= 0 || q === null) return 0
  return round2(feeOf('买入', p, q))
})

const sellFee = computed(() => {
  const p = parseFloat(sellPrice.value)
  const q = tradeQty.value
  if (isNaN(p) || p <= 0 || q === null) return 0
  return round2(feeOf('卖出', p, q))
})

// 费用合计 = 买入费用 + 卖出费用
const tradeFee = computed(() => round2(buyFee.value + sellFee.value))

// 本次买卖净盈亏 = 卖出收入 - 买入投入 - 双边费用
const tradePnl = computed(() => {
  const buy = tradeBuyAmount.value
  const sell = tradeSellAmount.value
  if (buy === null || sell === null) return null
  return round2(sell - buy - tradeFee.value)
})

const tradePnlPercent = computed(() => {
  const pnl = tradePnl.value
  const buy = tradeBuyAmount.value
  if (pnl === null || buy === null || buy <= 0) return null
  return round2((pnl / buy) * 100)
})

const tradePerUnit = computed(() => {
  const pnl = tradePnl.value
  const q = tradeQty.value
  if (pnl === null || q === null || q <= 0) return null
  return round2(pnl / q)
})

const tradeBuyAmountText = computed(() =>
  tradeBuyAmount.value === null ? '--' : `${tradeBuyAmount.value.toFixed(2)} 元`,
)
const tradeSellAmountText = computed(() =>
  tradeSellAmount.value === null ? '--' : `${tradeSellAmount.value.toFixed(2)} 元`,
)
const tradeFeeText = computed(() => `${tradeFee.value.toFixed(2)} 元`)
const buyFeeText = computed(() => `${buyFee.value.toFixed(2)} 元`)
const sellFeeText = computed(() => `${sellFee.value.toFixed(2)} 元`)
const tradePnlText = computed(() => {
  const v = tradePnl.value
  if (v === null) return '--'
  return `${v >= 0 ? '+' : ''}${v.toFixed(2)} 元`
})
const tradePnlPercentText = computed(() => {
  const p = tradePnlPercent.value
  if (p === null) return ''
  return `收益率 ${p >= 0 ? '+' : ''}${p.toFixed(2)}%`
})
const tradePerUnitText = computed(() => {
  const v = tradePerUnit.value
  if (v === null) return '--'
  return `${v >= 0 ? '+' : ''}${v.toFixed(3)} 元`
})
const tradeCostBasisText = computed(() => {
  if (!hasBreakEven.value) return '--'
  const q = tradeQty.value ?? 0
  return round2(stats.value!.breakEvenPrice * q).toFixed(2)
})

const tradePnlClass = computed(() => {
  const v = tradePnl.value
  if (v === null) return ''
  return v >= 0 ? 'text-red-600 dark:text-red-400' : 'text-green-600 dark:text-green-400'
})

function pnlPercentTextFor(price: number | null): string {
  if (price === null || !hasBreakEven.value) return ''
  const be = stats.value!.breakEvenPrice
  const pct = round2(((price - be) / be) * 100)
  return `${pct >= 0 ? '+' : ''}${pct.toFixed(2)}%`
}

function pnlTextClassFor(price: number | null): string {
  if (price === null || !hasBreakEven.value) return ''
  const be = stats.value!.breakEvenPrice
  return price >= be ? 'text-red-600 dark:text-red-400' : 'text-green-600 dark:text-green-400'
}

// ─── 结果区状态 ───
const showResult = computed(() => {
  if (mode.value === 'compare') {
    return diff.value !== null && !price1Error.value && !price2Error.value
  }
  if (mode.value === 'trade') {
    return (
      tradeBuyAmount.value !== null &&
      tradeSellAmount.value !== null &&
      !buyPriceError.value &&
      !sellPriceError.value &&
      !qtyError.value
    )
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
  if (mode.value === 'trade') {
    const v = tradePnl.value ?? 0
    if (v > 0) return 'bg-red-50/50 dark:bg-red-950/20 border-red-200 dark:border-red-800'
    if (v < 0) return 'bg-green-50/50 dark:bg-green-950/20 border-green-200 dark:border-green-800'
    return ''
  }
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
  buyPrice.value = ''
  sellPrice.value = ''
  qty.value = ''
  showFeeDetail.value = false
  limitRate.value = 0.1
  // 类型回到真实标的类型，模式回到两价对比
  if (props.stock?.type) calcType.value = props.stock.type
  mode.value = 'compare'
}
</script>
