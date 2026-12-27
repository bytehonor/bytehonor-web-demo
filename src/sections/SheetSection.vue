<template>
  <DemoBlock
    id="sheets"
    title="弹层与菜单"
    desc="ByteSheetBottom / ByteSheetMenu 通过 show prop 与 dismiss、click 事件控制显隐，过渡类名已适配 Vue 3。"
  >
    <div class="flex flex-wrap items-center gap-3">
      <ByteButton size="small" @click="showBottom = true">打开底部弹层</ByteButton>
      <ByteButton size="small" type="info" @click="showMenu = true">打开菜单弹层</ByteButton>
      <span class="text-xs text-slate-400">最近选择：{{ lastAction }}</span>
    </div>

    <ByteSheetBottom :show="showBottom" @dismiss="showBottom = false">
      <div class="p-6 text-left">
        <div class="text-base font-semibold text-slate-800">ByteSheetBottom</div>
        <p class="mt-2 text-sm text-slate-500">
          从底部滑出的弹层容器，点击右上角关闭图标触发 dismiss。
        </p>
        <div class="mt-4">
          <ByteButton size="small" @click="showBottom = false">知道了</ByteButton>
        </div>
      </div>
    </ByteSheetBottom>

    <ByteSheetMenu
      :show="showMenu"
      title="示例菜单"
      :items="menuItems"
      @dismiss="showMenu = false"
      @click="onMenuClick"
    />

    <template #code>
import { ByteSheetBottom, ByteSheetMenu } from '@bytehonor/web-ui'

&lt;ByteSheetBottom :show="show" @dismiss="show = false"&gt;
  &lt;div&gt;弹层内容&lt;/div&gt;
&lt;/ByteSheetBottom&gt;

&lt;ByteSheetMenu :show="showMenu" :items="items" @dismiss="showMenu = false" @click="onMenuClick" /&gt;
    </template>
  </DemoBlock>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { ByteButton, ByteSheetBottom, ByteSheetMenu } from '@bytehonor/web-ui'
import DemoBlock from '@/components/DemoBlock.vue'

const showBottom = ref(false)
const showMenu = ref(false)
const lastAction = ref('无')
const menuItems = [
  { key: 'signal', name: '信号中心', icon: 'el-icon-s-data', remark: '查看信号' },
  { key: 'indicator', name: '指标中心', icon: 'el-icon-s-marketing', remark: '管理指标' },
  { key: 'user', name: '个人中心', icon: 'el-icon-user', remark: '账户信息' },
]

function onMenuClick(key: string) {
  lastAction.value = key
  showMenu.value = false
}
</script>
