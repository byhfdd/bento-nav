<script setup lang="ts">
const model = defineModel<string>({ required: true })
</script>

<template>
  <div class="mb-6 sm:mb-8 relative">
    <div
      class="flex items-center"
      :style="{
        border: '2px solid var(--border)',
        background: 'var(--bg-secondary)',
      }"
    >
      <div class="px-3 sm:px-4 py-2.5 sm:py-3 font-mono text-[10px] sm:text-xs font-bold text-[var(--accent)] uppercase tracking-wider" style="border-right: 2px solid var(--border);">
        SEARCH
      </div>
      <input
        v-model="model"
        type="text"
        placeholder="输入关键词搜索..."
        class="flex-1 px-3 sm:px-4 py-2.5 sm:py-3 bg-transparent text-[var(--text-primary)] placeholder-[var(--text-secondary)] focus:outline-none font-mono text-xs sm:text-sm"
      />
      <svg
        class="w-4 h-4 sm:w-5 sm:h-5 mr-3 sm:mr-4 flex-shrink-0"
        :style="{ color: 'var(--text-secondary)' }"
        fill="none"
        stroke="currentColor"
        viewBox="0 0 24 24"
      >
        <path
          stroke-linecap="square"
          stroke-linejoin="miter"
          stroke-width="2"
          d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"
        />
      </svg>
    </div>
  </div>
</template>
