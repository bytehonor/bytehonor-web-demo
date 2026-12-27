<template>
  <DemoBlock
    id="layout"
    title="布局与折叠"
    desc="LayoutCollapse 使用 Element Plus 的 ElCollapseTransition 实现高度过渡，其余布局组件均为纯样式封装。"
  >
    <div class="grid gap-6 md:grid-cols-2">
      <div class="space-y-2">
        <div class="flex items-center gap-2">
          <ByteButton size="small" @click="showCollapse = !showCollapse">
            {{ showCollapse ? '收起折叠' : '展开折叠' }}
          </ByteButton>
        </div>
        <LayoutCollapse :show="showCollapse">
          <div class="rounded-sm bg-sky-50 p-4 text-sm text-slate-600">
            LayoutCollapse 根据 show 属性展示或收起内容。
          </div>
        </LayoutCollapse>
      </div>

      <div class="space-y-2">
        <div class="flex items-center gap-2">
          <ByteButton size="small" @click="showZoom = !showZoom">
            {{ showZoom ? '收起缩放面板' : '展开缩放面板' }}
          </ByteButton>
        </div>
        <LayoutZoomTop :show="showZoom">
          <div class="rounded-sm bg-slate-50 p-4 text-sm text-slate-600">
            LayoutZoomTop 从顶部中心缩放展开。
          </div>
        </LayoutZoomTop>
      </div>
    </div>

    <template #code>
import { LayoutCollapse, LayoutZoomTop } from '@bytehonor/web-ui'

&lt;LayoutCollapse :show="visible"&gt;
  &lt;div&gt;内容&lt;/div&gt;
&lt;/LayoutCollapse&gt;
    </template>
  </DemoBlock>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { ByteButton, LayoutCollapse, LayoutZoomTop } from '@bytehonor/web-ui'
import DemoBlock from '@/components/DemoBlock.vue'

const showCollapse = ref(false)
const showZoom = ref(true)
</script>
