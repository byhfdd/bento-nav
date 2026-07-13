<script setup lang="ts">
defineEmits<{
  openSettings: []
}>()
</script>

<template>
  <header class="mb-8 sm:mb-10 relative">
    <!-- 设置按钮 -->
    <button
      @click="$emit('openSettings')"
      class="absolute top-0 right-0 w-10 h-10 sm:w-12 sm:h-12 flex items-center justify-center cursor-pointer hardcard"
      title="设置"
      aria-label="打开设置"
    >
      <svg class="w-4 h-4 sm:w-5 sm:h-5 text-[var(--text-primary)]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="square" stroke-linejoin="miter" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
        <path stroke-linecap="square" stroke-linejoin="miter" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
      </svg>
    </button>

    <!-- 顶部元数据行 -->
    <div class="flex items-center gap-2 sm:gap-3 mb-3 sm:mb-4 font-mono text-[10px] sm:text-xs text-[var(--text-secondary)] uppercase tracking-widest">
      <span class="tag tag-accent">VOL.01</span>
      <span>2026</span>
      <span class="w-6 sm:w-8 h-px bg-[var(--border-thin)]"></span>
      <span>盒饭导航手册</span>
    </div>

    <!-- 大标题 -->
    <h1 class="text-5xl sm:text-7xl md:text-8xl lg:text-9xl leading-[0.85] mb-3 sm:mb-4">
      <span class="text-[var(--text-primary)]">NAVI</span><span class="text-[var(--accent)]">GATOR</span>
    </h1>

    <!-- 副标题行 -->
    <div class="flex items-center gap-3 sm:gap-4 font-mono text-xs sm:text-sm text-[var(--text-secondary)] uppercase tracking-wider">
      <span class="w-8 sm:w-12 h-px bg-[var(--accent)]"></span>
      <span>探索 · 连接 · 发现</span>
      <span class="w-8 sm:w-12 h-px bg-[var(--border-thin)]"></span>
    </div>

    <!-- 底部分隔线 -->
    <div class="mt-6 sm:mt-8 h-[3px] bg-[var(--border)]"></div>
  </header>
</template>
