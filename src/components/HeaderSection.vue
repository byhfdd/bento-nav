<script setup lang="ts">
defineEmits<{
  openSettings: []
}>()
</script>

<template>
  <header class="text-center mb-12 relative">
    <button
      @click="$emit('openSettings')"
      class="absolute top-0 right-0 p-3 rounded-xl transition-all duration-300 cursor-pointer group"
      :style="{
        background: 'var(--bg-secondary)',
        backdropFilter: 'blur(var(--glass-blur))',
        WebkitBackdropFilter: 'blur(var(--glass-blur))',
        border: '1px solid var(--border-glow)',
      }"
      title="设置"
      aria-label="打开设置"
    >
      <svg class="w-5 h-5 text-[var(--text-secondary)] group-hover:text-[var(--accent-cyan)] transition-colors duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
      </svg>
    </button>

    <div class="mb-3">
      <h1 class="text-5xl md:text-6xl font-bold mb-3 bg-gradient-to-r from-[var(--accent-cyan)] via-[var(--accent-blue)] to-[var(--accent-purple)] bg-clip-text text-transparent bg-[length:200%_auto] animate-gradient tracking-tight">
        NAVIGATOR
      </h1>
      <div class="flex items-center justify-center gap-3 text-[var(--text-secondary)]">
        <span class="w-1.5 h-1.5 rounded-full bg-[var(--accent-cyan)] animate-pulse"></span>
        <p class="text-sm tracking-widest font-medium uppercase">
          探索 · 连接 · 发现
        </p>
        <span class="w-1.5 h-1.5 rounded-full bg-[var(--accent-cyan)] animate-pulse"></span>
      </div>
    </div>
  </header>
</template>

<style scoped>
@keyframes gradient {
  0%, 100% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
}

.animate-gradient {
  animation: gradient 8s ease infinite;
}
</style>
