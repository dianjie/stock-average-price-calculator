<template>
  <div class="bg-card rounded-xl border p-4">
    <h3 class="mb-3 text-sm font-medium">持仓图</h3>
    <div class="w-full overflow-auto">
      <div v-if="data.length > 0" class="min-h-125 resize overflow-auto">
        <VChart ref="chartRef" class="min-h-125" :option="option" autoresize @click="onClick" />
      </div>
      <div v-else class="text-muted-foreground flex items-center justify-center text-sm">
        暂无交易数据
      </div>
    </div>
    <TransactionDayDialog
      :open="dialogOpen"
      :date="selectedDate"
      :transactions="selectedTransactions"
      @update:open="dialogOpen = $event"
    />
  </div>
</template>

<script setup lang="ts">
import { watch, computed, ref } from 'vue'
import VChart from 'vue-echarts'
import type { ECElementEvent } from 'echarts/core'
import type { CalendarDay } from '@/composables/review/useReviewDashboard'
import type { Transaction } from '@/utils/stockStats'
import TransactionDayDialog from './TransactionDayDialog.vue'

const props = defineProps<{
  data: CalendarDay[]
  transactions: Transaction[]
}>()

const dialogOpen = ref(false)
const selectedDate = ref('')
const selectedTransactions = ref<Transaction[]>([])

const JUMP_RATIO = 1 // 相对上一有效均价跳变 >100% 视为飙升失真点；波动大的杠杆/商品ETF可调到 2~3

const chartData = computed(() => {
  const dataMap = new Map<string, CalendarDay>()
  const barData: [string, number, string][] = []
  // 失真点不塞 null，沿用上一有效均价，保证 step 线连续
  const lineData: [string, number | null][] = []
  const dates: string[] = []
  const spikeDates = new Set<string>()
  // 失真日底色标记区间：[起始日期, 结束日期]
  const spikeMarks: [string, string][] = []

  let maxQty = 1
  const prices: number[] = []
  let prevValidAvg: number | null = null
  let lastDrawnAvg: number | null = null
  let spikeStart: string | null = null

  props.data.forEach((d) => {
    dataMap.set(d.date, d)
    dates.push(d.date)
    maxQty = Math.max(maxQty, d.quantity)
    if (d.buyPrice > 0) prices.push(d.buyPrice)
    if (d.sellPrice > 0) prices.push(d.sellPrice)

    const avg = d.avgCost
    const jump = prevValidAvg && prevValidAvg > 0 ? Math.abs(avg - prevValidAvg) / prevValidAvg : 0
    const invalid = avg <= 0 || jump > JUMP_RATIO

    if (invalid) {
      if (!spikeStart) spikeStart = d.date
      spikeDates.add(d.date)
      lineData.push([d.date, lastDrawnAvg])
    } else {
      if (spikeStart) {
        spikeMarks.push([spikeStart, d.date])
        spikeStart = null
      }
      const safe = Number(avg.toFixed(4))
      lineData.push([d.date, safe])
      prices.push(safe)
      prevValidAvg = avg
      lastDrawnAvg = safe
    }

    barData.push([d.date, d.quantity, d.action || ''])
  })

  // 收尾时仍处于失真段，闭合到最后一天
  if (spikeStart && dates.length) {
    spikeMarks.push([spikeStart, dates[dates.length - 1]])
  }

  const minPrice = prices.length ? Math.min(...prices) : 0
  const maxPriceVal = prices.length ? Math.max(...prices) : 1
  let pad = (maxPriceVal - minPrice) * 0.15
  if (!pad || pad < 1e-6) pad = maxPriceVal * 0.01 || 0.01

  return {
    dataMap,
    barData,
    lineData,
    dates,
    spikeDates,
    spikeMarks,
    maxQty: maxQty * 1.2,
    adjustedMinPrice: Math.max(0, minPrice - pad),
    adjustedMaxPrice: maxPriceVal + pad,
  }
})

const option = computed(() => {
  const {
    dataMap,
    barData,
    lineData,
    dates,
    spikeDates,
    spikeMarks,
    maxQty,
    adjustedMinPrice,
    adjustedMaxPrice,
  } = chartData.value

  // 数据点多时隐藏折线圆点，避免和标签挤在一起
  const showLineSymbol = dates.length <= 40

  return {
    tooltip: {
      trigger: 'axis',
      formatter: (params: { seriesName: string; data: [string, number] }[]) => {
        const date = params[0]?.data?.[0]
        const pt = dataMap.get(date)
        if (!pt) return date
        const lines = [`<strong>${date}</strong>`]
        lines.push(`持仓量: ${pt.quantity}`)
        if (pt.buyQty > 0) {
          lines.push(`买入均价: ${pt.buyPrice.toFixed(4)}`)
          lines.push(`买入数量: ${pt.buyQty}`)
          lines.push(`买入次数: ${pt.buyCount}`)
        }
        if (pt.sellQty > 0) {
          lines.push(`卖出均价: ${pt.sellPrice.toFixed(4)}`)
          lines.push(`卖出数量: ${pt.sellQty}`)
          lines.push(`卖出次数: ${pt.sellCount}`)
        }
        if (spikeDates.has(date)) {
          lines.push(`持仓均价: —（持仓 ${pt.quantity} 时成本失真，已忽略）`)
        } else {
          lines.push(`持仓均价: ${pt.avgCost.toFixed(4)}`)
        }
        return lines.join('<br/>')
      },
    },
    legend: { data: ['持仓量', '持仓均价'], top: 0 },
    grid: { left: 70, right: 80, top: 52, bottom: 80 },
    xAxis: {
      type: 'category',
      data: dates,
      axisLabel: { rotate: 45, fontSize: 10, hideOverlap: true },
      triggerEvent: true,
    },
    yAxis: [
      {
        type: 'value',
        name: '持仓量',
        min: 0,
        max: maxQty,
        axisLabel: { formatter: (value: number) => Number(value.toFixed(4)) },
      },
      {
        type: 'value',
        name: '均价',
        min: adjustedMinPrice,
        max: adjustedMaxPrice,
        splitNumber: 8,
        splitLine: { show: true, lineStyle: { type: 'dashed', opacity: 0.25 } },
        axisLabel: { formatter: (value: number) => value.toFixed(4) },
      },
    ],
    dataZoom: [
      { type: 'inside', xAxisIndex: 0, filterMode: 'none' },
      { type: 'slider', xAxisIndex: 0, bottom: 10, height: 20, filterMode: 'none' },
    ],
    series: [
      {
        name: '持仓量',
        type: 'bar',
        data: barData,
        itemStyle: {
          color: (p: { data: [string, number, string] }) => {
            const action = p.data[2]
            if (action === '买入') return '#fecaca'
            if (action === '卖出') return '#bbf7d0'
            return '#fde68a'
          },
          borderRadius: [2, 2, 0, 0],
        },
        barMaxWidth: 60,
        barMinWidth: 8,
        z: 1,
        // 标签改为放在柱子中间
        label: {
          show: true,
          position: 'inside',
          inside: 'center',
          formatter: (p: { data: [string, number, string] }) => {
            const v = p.data[1]
            return v === 0 ? '' : String(v)
          },
          fontSize: 10,
          color: '#374151',
          fontWeight: 500,
        },
        labelLayout: { hideOverlap: true },
        emphasis: { focus: 'series' },
        // 成本失真日浅红底色标记
        markArea: {
          silent: true,
          label: {
            show: true,
            position: 'insideTop',
            formatter: '成本失真',
            color: '#b91c1c',
            fontSize: 10,
          },
          itemStyle: { color: 'rgba(239,68,68,0.10)' },
          data: spikeMarks.map(([start, end]) => [{ xAxis: start }, { xAxis: end }]),
        },
      },
      {
        name: '持仓均价',
        type: 'line',
        yAxisIndex: 1,
        step: 'end',
        data: lineData,
        connectNulls: true,
        lineStyle: { color: '#3b82f6', width: 2 },
        itemStyle: { color: '#3b82f6' },
        symbol: 'circle',
        symbolSize: showLineSymbol ? 6 : 0,
        showSymbol: showLineSymbol,
        z: 3,
        // 标签改为放在右侧并倾斜，避免和柱子/折线点重叠
        label: {
          show: true,
          position: 'right',
          rotate: 35,
          distance: 6,
          offset: [6, -4],
          formatter: (p: { data: [string, number | null] }) => {
            const date = p.data[0]
            if (spikeDates.has(date)) return '失真'
            const v = p.data[1]
            return v === null ? '' : v.toFixed(4)
          },
          fontSize: 10,
          color: '#3b82f6',
          fontWeight: 500,
          backgroundColor: 'rgba(255,255,255,0.72)',
          padding: [1, 2],
          borderRadius: 2,
        },
        labelLayout: { hideOverlap: true },
        emphasis: { focus: 'series' },
        areaStyle: {
          color: {
            type: 'linear',
            x: 0,
            y: 0,
            x2: 0,
            y2: 1,
            colorStops: [
              { offset: 0, color: 'rgba(59,130,246,0.15)' },
              { offset: 1, color: 'rgba(59,130,246,0)' },
            ],
          },
        },
      },
    ],
  }
})

function onClick(params: ECElementEvent) {
  let date: string | undefined

  if (params.componentType === 'series' && params.data) {
    date = (params.data as string[])[0]
  } else if (params.componentType === 'xAxis') {
    date = params.value as string
  }

  if (date) {
    selectedDate.value = date
    selectedTransactions.value = props.transactions.filter((tx) => tx.date === date)
    if (selectedTransactions.value.length > 0) {
      dialogOpen.value = true
    }
  }
}

const chartRef = ref<InstanceType<typeof VChart>>()

watch(
  () => props.data,
  () => {
    chartRef.value?.dispatchAction({
      type: 'dataZoom',
      batch: [{ xAxisIndex: 0, start: 0, end: 100 }],
    })
  },
)
</script>
