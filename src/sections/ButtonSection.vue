<template>
  <DemoBlock
    id="buttons"
    title="ByteButton"
    desc="基础按钮组件，支持 primary / danger / success / warning / info 主题，以及 border、dark、size 变体。"
  >
    <div class="grid grid-cols-2 gap-2 sm:grid-cols-3">
      <div><ByteButton @click="count += 1">主要按钮</ByteButton></div>
      <div><ByteButton type="danger" border @click="count += 1">危险按钮</ByteButton></div>
      <div><ByteButton type="success" dark @click="count += 1">成功按钮</ByteButton></div>
      <div><ByteButton type="warning" size="small" @click="count += 1">警告小按钮</ByteButton></div>
      <div><ByteButton type="info" dark @click="count += 1">信息按钮</ByteButton></div>
      <div><ByteButton type="primary" dark border @click="count += 1">描边按钮</ByteButton></div>
    </div>
    <div class="text-xs text-slate-400">点击次数：{{ count }}</div>

    <template #code>
import { ByteButton } from '@bytehonor/web-ui'

&lt;ByteButton type="danger" border @click="onClick"&gt;危险按钮&lt;/ByteButton&gt;
&lt;ByteButton type="success" dark size="small"&gt;成功&lt;/ByteButton&gt;
    </template>
  </DemoBlock>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { ByteButton } from '@bytehonor/web-ui'
import DemoBlock from '@/components/DemoBlock.vue'

const count = ref(0)
</script>
