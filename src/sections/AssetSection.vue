<template>
  <DemoBlock
    id="assets"
    title="资产展示与方向色主题"
    desc="资产组件使用方向色 CSS 变量：默认红涨绿跌，可通过根节点 .bh-theme-green-up 或覆盖 --bh-up-* / --bh-down-* 变量切换为绿涨红跌。"
  >
    <div class="mb-2 flex flex-wrap items-center gap-2 text-xs text-slate-400">
      <span>切换方向色主题：</span>
      <ByteButton size="small" :type="theme === 'red' ? 'primary' : 'info'" @click="theme = 'red'">
        红涨绿跌
      </ByteButton>
      <ByteButton size="small" :type="theme === 'green' ? 'primary' : 'info'" @click="theme = 'green'">
        绿涨红跌
      </ByteButton>
    </div>

    <div :class="theme === 'green' ? 'bh-theme-green-up' : 'bh-theme-red-up'" class="space-y-5">
      <div class="grid gap-5 md:grid-cols-2">
        <div class="rounded-lg border border-slate-100 p-4">
          <div class="mb-3 text-xs font-medium text-slate-400">AssetHeader</div>
          <AssetHeader :asset="asset" />
        </div>
        <div class="rounded-lg border border-slate-100 p-4">
          <div class="mb-3 flex items-center justify-between text-xs font-medium text-slate-400">
            <span>AssetProfileHeader</span>
            <ByteButton size="small" @click="side = side === 'bullish' ? 'bearish' : 'bullish'">
              切换方向
            </ByteButton>
          </div>
          <AssetProfileHeader :item="profile" :side="side" />
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-6 rounded-lg border border-slate-100 p-4">
        <div class="space-y-1">
          <div class="text-xs text-slate-400">AssetTradeSideTag</div>
          <div class="flex gap-3">
            <AssetTradeSideTag side="buy" />
            <AssetTradeSideTag side="sell" />
          </div>
        </div>
        <div class="space-y-1">
          <div class="text-xs text-slate-400">AssetInstantContrast</div>
          <AssetInstantContrast :item="instant" />
        </div>
        <div class="min-w-56 flex-1 space-y-1">
          <div class="text-xs text-slate-400">AssetTouchContrast</div>
          <AssetTouchContrast :contrast="contrast" />
        </div>
      </div>

      <div class="rounded-lg border border-slate-100 p-4">
        <div class="mb-2 text-xs font-medium text-slate-400">AssetScaleSelector（支持传入自定义 options）</div>
        <AssetScaleSelector :options="scaleOptions" @change="scale = $event" />
        <div class="mt-2 text-xs text-slate-400">当前周期：{{ scale }}</div>
      </div>
    </div>

    <template #code>
import { AssetProfileHeader, AssetTradeSideTag } from '@bytehonor/web-ui'

&lt;div class="bh-theme-green-up"&gt;
  &lt;AssetTradeSideTag side="buy" /&gt;
  &lt;AssetProfileHeader :item="item" side="bullish" /&gt;
&lt;/div&gt;
    </template>
  </DemoBlock>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import {
  AssetHeader,
  AssetInstantContrast,
  AssetProfileHeader,
  AssetScaleSelector,
  AssetTouchContrast,
  AssetTradeSideTag,
  ByteButton,
} from '@bytehonor/web-ui'
import DemoBlock from '@/components/DemoBlock.vue'

const theme = ref<'red' | 'green'>('red')
const side = ref<'bullish' | 'bearish'>('bullish')
const scale = ref('1d')
const scaleOptions = [
  { key: '4h', label: '4小时' },
  { key: '1d', label: '日线' },
  { key: '1w', label: '周线' },
]
const asset = {
  name: '贵州茅台',
  symbol: '600519',
  kind: 'share',
  weight_label: '上证50 · 2.98%',
  market_value: 21800,
}
const profile = {
  name: '贵州茅台',
  symbol: '600519',
  kind: 'share',
  weight_label: '上证50',
}
const instant = { price: '1688.50', gain: '+12.30', percent: '+0.73', type: 1 }
const contrast = {
  touch_at: new Date(2026, 11, 27, 16, 0, 0).getTime(),
  touch_price: 1680,
  mark_price: 1688.5,
  move: 1,
  change: 8.5,
  percent: 0.51,
  duration: '3分钟',
}
</script>
