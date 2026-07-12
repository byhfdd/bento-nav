<script setup lang="ts">
const model = defineModel<string>({ required: true })
</script>

<template>
  <div class="mb-8 relative">
    <svg
      class="absolute left-4 top-1/2 -translate-y-1/2 w-5 h-5 text-[var(--text-secondary)]"
      fill="none"
      stroke="currentColor"
      viewBox="0 0 24 24"
    >
      <path
        stroke-linecap="round"
        stroke-linejoin="round"
        stroke-width="2"
        d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"
      />
    </svg>
    <input
      v-model="model"
      type="text"
      placeholder="搜索网站..."
      class="w-full pl-12 pr-4 py-3 bg-[var(--bg-secondary)] border border-[var(--border-glow)] rounded-xl font-rajdhani text-[var(--text-primary)] placeholder-[var(--text-secondary)] focus:outline-none focus:border-[var(--accent-cyan)] focus:shadow-[0_0_15px_var(--border-glow)] transition-all duration-300"
    />
  </div>
</template>
