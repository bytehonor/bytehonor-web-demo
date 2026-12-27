<template>
  <DemoBlock
    id="core"
    title="@bytehonor/web-core 基础能力"
    desc="格式化、Cookie、签名和请求工厂均为纯 TypeScript 实现，不依赖 Vue 与具体应用路由。"
  >
    <div class="grid gap-5 md:grid-cols-2">
      <div class="space-y-2 rounded-lg border border-slate-100 p-4">
        <div class="text-xs font-medium text-slate-500">时间格式化</div>
        <div class="space-y-1 text-sm text-slate-600">
          <div>touchTime：{{ times.touch }}</div>
          <div>touchAtShort：{{ times.short }}</div>
          <div>parseTime：{{ times.parsed }}</div>
          <div>formatTime：{{ times.relative }}</div>
        </div>
      </div>

      <div class="space-y-2 rounded-lg border border-slate-100 p-4">
        <div class="text-xs font-medium text-slate-500">Cookie</div>
        <div class="text-sm text-slate-600">Demo-Uuid：{{ uuid || '未设置' }}</div>
        <div class="flex gap-2">
          <ByteButton size="small" @click="writeCookie">写入 Cookie（1h）</ByteButton>
          <ByteButton size="small" type="info" @click="clearCookie">清除</ByteButton>
        </div>
        <div class="text-xs text-slate-400">使用 @bytehonor/web-core 的 cookies.get / set / remove</div>
      </div>

      <div class="space-y-2 rounded-lg border border-slate-100 p-4 md:col-span-2">
        <div class="text-xs font-medium text-slate-500">签名工具（createSecret）</div>
        <div class="space-y-1 break-all font-mono text-xs text-slate-500">
          <div>terminal：{{ secret.terminal() }}</div>
          <div>sign('/sms/asset/list?x=1', 1700000000000, 'demo-token')：{{ signed }}</div>
          <div>temp(1700000000000)：{{ tempToken }}</div>
        </div>
        <pre class="overflow-x-auto rounded-lg bg-slate-900 p-3 text-left text-xs leading-5 text-slate-100"><code>import { createRequest, createSecret } from '@bytehonor/web-core'

const secret = createSecret({ terminal: 'gauss' })
const request = createRequest({
  baseURL: 'https://api.bytehonor.com',
  secret,
  onUnauthorized: () =&gt; router.push({ name: 'error', query: { code: 'expired' } }),
})

const list = await request.get('/sms/asset/list')</code></pre>
      </div>
    </div>

    <template #code>
import { cookies, createSecret, parseTime, touchTime, formatTime } from '@bytehonor/web-core'

cookies.set('Api-Uuid', uuid, '7D')
const token = createSecret({ terminal: 'planck' }).get(Date.now())
    </template>
  </DemoBlock>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'
import { cookies, createSecret, formatTime, parseTime, touchTime, touchAtShort } from '@bytehonor/web-core'
import { ByteButton } from '@bytehonor/web-ui'
import DemoBlock from '@/components/DemoBlock.vue'

const sample = new Date(2026, 11, 27, 16, 0, 0)
const times = computed(() => ({
  touch: touchTime(sample),
  short: touchAtShort(sample),
  parsed: parseTime(sample.getTime(), '{y}年{m}月{d}日'),
  relative: formatTime(Date.now() - 90 * 1000),
}))

const uuid = ref(cookies.get('Demo-Uuid') || '')
function writeCookie() {
  const value = Math.random().toString(36).slice(2, 10)
  cookies.set('Demo-Uuid', value, '1h')
  uuid.value = value
}
function clearCookie() {
  cookies.remove('Demo-Uuid')
  uuid.value = ''
}

const secret = createSecret({ terminal: 'demo' })
const signed = secret.sign('/sms/asset/list?x=1', 1700000000000, 'demo-token')
const tempToken = secret.temp(1700000000000)
</script>
