<template>
  <div :class="['min-h-screen bg-slate-50 text-slate-700', theme === 'green' ? 'bh-theme-green-up' : 'bh-theme-red-up']">
    <header class="sticky top-0 z-20 border-b border-slate-200 bg-white/90 backdrop-blur">
      <div class="mx-auto flex max-w-6xl flex-wrap items-center justify-between gap-3 px-6 py-4">
        <div class="flex items-center gap-3">
          <div class="grid h-9 w-9 place-items-center rounded-lg bg-sky-500 text-sm font-semibold text-white">B</div>
          <div>
            <div class="text-base font-semibold text-slate-800">bytehonor-web-demo</div>
            <div class="text-xs text-slate-400">
              @bytehonor/web-ui {{ uiVersion }} · @bytehonor/web-core {{ coreVersion }}
            </div>
          </div>
        </div>
        <div class="flex items-center gap-2 text-xs">
          <span class="text-slate-400">全局方向色：</span>
          <button
            class="rounded-sm px-3 py-1 transition"
            :class="theme === 'red' ? 'bg-sky-500 text-white' : 'bg-slate-100 text-slate-500'"
            @click="theme = 'red'"
          >
            红涨绿跌
          </button>
          <button
            class="rounded-sm px-3 py-1 transition"
            :class="theme === 'green' ? 'bg-sky-500 text-white' : 'bg-slate-100 text-slate-500'"
            @click="theme = 'green'"
          >
            绿涨红跌
          </button>
        </div>
      </div>
    </header>

    <div class="mx-auto grid max-w-6xl grid-cols-1 gap-8 px-6 py-8 md:grid-cols-[180px_1fr]">
      <aside class="hidden md:block">
        <nav class="sticky top-24 space-y-1 text-sm">
          <a
            v-for="item in navItems"
            :key="item.id"
            :href="`#${item.id}`"
            class="block rounded-sm px-3 py-2 text-slate-500 transition hover:bg-slate-100 hover:text-slate-700"
          >
            {{ item.label }}
          </a>
        </nav>
      </aside>

      <main class="min-w-0 space-y-10">
        <section id="overview" class="scroll-mt-24 space-y-4">
          <div>
            <h1 class="text-2xl font-semibold text-slate-800">Bytehonor 前端共享能力演示</h1>
            <p class="mt-2 max-w-2xl text-sm leading-6 text-slate-500">
              本演示站独立消费发布到私服的 <code class="text-sky-600">@bytehonor/web-ui</code> 与
              <code class="text-sky-600">@bytehonor/web-core</code>，用于展示基础组件、资产展示组件、
              方向色主题以及基础工具函数。
            </p>
          </div>
          <div class="grid gap-4 sm:grid-cols-3">
            <div class="rounded-xl border border-slate-200 bg-white p-4">
              <div class="text-xs text-slate-400">基础组件</div>
              <div class="mt-1 text-2xl font-semibold text-slate-800">{{ counts.element }}</div>
              <div class="mt-1 text-xs text-slate-400">Byte* / Layout* / Loader* / Sheet*</div>
            </div>
            <div class="rounded-xl border border-slate-200 bg-white p-4">
              <div class="text-xs text-slate-400">资产展示组件</div>
              <div class="mt-1 text-2xl font-semibold text-slate-800">{{ counts.asset }}</div>
              <div class="mt-1 text-xs text-slate-400">Asset* 方向色 / 选择器 / 卡片</div>
            </div>
            <div class="rounded-xl border border-slate-200 bg-white p-4">
              <div class="text-xs text-slate-400">核心工具模块</div>
              <div class="mt-1 text-2xl font-semibold text-slate-800">4</div>
              <div class="mt-1 text-xs text-slate-400">cookies / format / secret / request</div>
            </div>
          </div>
          <div class="rounded-xl border border-slate-200 bg-white p-4">
            <div class="mb-2 text-xs font-medium text-slate-400">应用接入方式</div>
            <pre class="overflow-x-auto rounded-lg bg-slate-900 p-3 text-left text-xs leading-5 text-slate-100"><code>import { createApp } from 'vue'
import ByteUI from '@bytehonor/web-ui'
import '@bytehonor/web-ui/style.css'

createApp(App).use(ByteUI).mount('#app')</code></pre>
          </div>
        </section>

        <ButtonSection />
        <FormSection />
        <LayoutSection />
        <LoaderSection />
        <SheetSection />
        <AssetSection />
        <CoreSection />

        <footer class="border-t border-slate-200 pt-6 pb-10 text-center text-xs text-slate-400">
          bytehonor-web-demo 0.1.0 · Vue 3 + Vite + Element Plus + Tailwind CSS 4
        </footer>
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import uiPkg from '@bytehonor/web-ui/package.json'
import corePkg from '@bytehonor/web-core/package.json'
import ButtonSection from '@/sections/ButtonSection.vue'
import FormSection from '@/sections/FormSection.vue'
import LayoutSection from '@/sections/LayoutSection.vue'
import LoaderSection from '@/sections/LoaderSection.vue'
import SheetSection from '@/sections/SheetSection.vue'
import AssetSection from '@/sections/AssetSection.vue'
import CoreSection from '@/sections/CoreSection.vue'

const theme = ref<'red' | 'green'>('red')
const uiVersion = uiPkg.version
const coreVersion = corePkg.version
const counts = { element: 34, asset: 23 }

const navItems = [
  { id: 'overview', label: '概览' },
  { id: 'buttons', label: 'ByteButton' },
  { id: 'forms', label: '表单选择' },
  { id: 'layout', label: '布局与折叠' },
  { id: 'loaders', label: '加载与分页' },
  { id: 'sheets', label: '弹层与菜单' },
  { id: 'assets', label: '资产与主题' },
  { id: 'core', label: 'Core 工具' },
]
</script>
