<template>
  <section :id="id" class="scroll-mt-24 space-y-3">
    <div>
      <h2 class="text-lg font-semibold text-slate-800">{{ title }}</h2>
      <p v-if="desc" class="mt-1 text-sm text-slate-500">{{ desc }}</p>
    </div>
    <div class="rounded-xl border border-slate-200 bg-white p-5 shadow-sm">
      <div class="space-y-4">
        <slot />
      </div>
      <div v-if="$slots.code" class="mt-5 border-t border-slate-100 pt-4">
        <div class="mb-2 text-xs font-medium text-slate-400">示例代码</div>
        <pre class="overflow-x-auto rounded-lg bg-slate-900 p-3 text-left text-xs leading-5 text-slate-100"><code><slot name="code" /></code></pre>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
defineProps<{
  id: string
  title: string
  desc?: string
}>()
</script>
