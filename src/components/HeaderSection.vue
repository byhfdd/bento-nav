<script setup lang="ts">
defineEmits<{
  openSettings: []
}>()
</script>

<template>
  <header class="text-center mb-10 relative">
    <button
      @click="$emit('openSettings')"
      class="absolute top-0 right-0 p-2 bg-[var(--bg-secondary)] border border-[var(--border-glow)] rounded-lg hover:border-[var(--accent-cyan)] hover:shadow-[0_0_15px_var(--border-glow)] transition-all group"
      title="设置"
    >
      <svg class="w-6 h-6 text-[var(--text-secondary)] group-hover:text-[var(--accent-cyan)] transition-colors" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
      </svg>
    </button>
    <h1 class="font-mono text-4xl md:text-5xl font-bold mb-3 bg-gradient-to-r from-[var(--accent-cyan)] to-[var(--accent-blue)] bg-clip-text text-transparent">
      NAVIGATOR
    </h1>
    <p class="text-[var(--text-secondary)] text-lg">
      探索 · 连接 · 发现
    </p>
  </header>
</template>
