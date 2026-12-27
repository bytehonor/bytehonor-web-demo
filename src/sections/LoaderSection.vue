<template>
  <DemoBlock
    id="loaders"
    title="加载与分页"
    desc="ByteLoaderSmooth 组合了折叠过渡、加载动画与分页器，loading 切换时带有 90ms 防抖与定时器清理。"
  >
    <div class="flex items-center gap-3">
      <ByteButton size="small" @click="loading = !loading">
        {{ loading ? '结束加载' : '开始加载' }}
      </ByteButton>
      <span class="text-xs text-slate-400">loading = {{ loading }} · 第 {{ page }} 页</span>
      <ByteLoaderSpin />
    </div>
    <ByteLoaderSmooth :loading="loading" :total="12" :limit="5" @change="page = $event">
      <div class="divide-y divide-slate-100 rounded-sm border border-slate-100">
        <div v-for="item in 5" :key="item" class="p-3 text-left text-sm text-slate-600">
          列表内容 {{ item }}
        </div>
      </div>
    </ByteLoaderSmooth>

    <template #code>
import { ByteLoaderSmooth } from '@bytehonor/web-ui'

&lt;ByteLoaderSmooth :loading="loading" :total="12" :limit="5" @change="page = $event"&gt;
  &lt;div&gt;列表内容&lt;/div&gt;
&lt;/ByteLoaderSmooth&gt;
    </template>
  </DemoBlock>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { ByteButton, ByteLoaderSmooth, ByteLoaderSpin } from '@bytehonor/web-ui'
import DemoBlock from '@/components/DemoBlock.vue'

const loading = ref(false)
const page = ref(1)
</script>
