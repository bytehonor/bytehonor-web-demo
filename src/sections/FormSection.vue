<template>
  <DemoBlock
    id="forms"
    title="表单选择组件"
    desc="ByteSelector / ByteCheckbox / ByteChooser / ByteSwitch 均使用 Vue 3 的 emits 声明与标准 v-model 事件，无全局属性依赖。"
  >
    <div class="grid gap-5 md:grid-cols-2">
      <div class="space-y-2">
        <div class="text-xs font-medium text-slate-500">ByteSelector（单选下拉）</div>
        <ByteSelector :options="options" @change="selected = $event" />
        <div class="text-xs text-slate-400">选择结果：{{ selected || '未选择' }}</div>
      </div>

      <div class="space-y-2">
        <div class="text-xs font-medium text-slate-500">ByteCheckbox（多选下拉）</div>
        <ByteCheckbox :options="options" :values="checked" @change="checked = $event" />
        <div class="text-xs text-slate-400">选中项：{{ checked.join(', ') || '无' }}</div>
      </div>

      <div class="space-y-2">
        <div class="text-xs font-medium text-slate-500">ByteChooser（横向选择）</div>
        <ByteChooser :options="chooserOptions" @change="chosen = $event" />
        <div class="text-xs text-slate-400">当前频道：{{ chosen }}</div>
      </div>

      <div class="space-y-2">
        <div class="text-xs font-medium text-slate-500">ByteSwitch（开关）</div>
        <ByteSwitch :value="enabled" @change="enabled = $event" />
        <div class="text-xs text-slate-400">开关状态：{{ enabled ? '开启' : '关闭' }}</div>
      </div>
    </div>

    <template #code>
import { ByteSelector, ByteCheckbox, ByteChooser, ByteSwitch } from '@bytehonor/web-ui'

&lt;ByteSelector :options="options" @change="selected = $event" /&gt;
&lt;ByteCheckbox :options="options" :values="checked" @change="checked = $event" /&gt;
&lt;ByteChooser :options="channels" @change="chosen = $event" /&gt;
&lt;ByteSwitch :value="enabled" @change="enabled = $event" /&gt;
    </template>
  </DemoBlock>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { ByteCheckbox, ByteChooser, ByteSelector, ByteSwitch } from '@bytehonor/web-ui'
import DemoBlock from '@/components/DemoBlock.vue'

const options = [
  { key: 'a', label: '选项 A' },
  { key: 'b', label: '选项 B' },
  { key: 'c', label: '选项 C' },
]
const chooserOptions = [
  { key: 'news', label: '快讯' },
  { key: 'signal', label: '信号' },
  { key: 'indicator', label: '指标' },
]

const selected = ref('')
const checked = ref<string[]>(['a'])
const chosen = ref('')
const enabled = ref(false)
</script>
