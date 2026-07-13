<script setup lang="ts">
const props = defineProps<{
  title: string
  url: string
  desc?: string
  category?: string
  index: number
  size: number
}>()

function getInitial(name: string): string {
  return name.charAt(0).toUpperCase()
}

function getColorFromName(name: string): string {
  const colors = [
    '#ff3300', '#ffcc00', '#00ccff', '#ff00ff',
    '#33ff00', '#ff6600', '#6600ff', '#00ffcc'
  ]
  const hash = name.split('').reduce((acc, char) => acc + char.charCodeAt(0), 0)
  return colors[hash % colors.length]
}

function getHostname(url: string): string {
  try {
    return new URL(url).hostname.replace('www.', '')
  } catch {
    return url
  }
}
</script>

<template>
  <a
    :href="url"
    target="_blank"
    rel="noopener noreferrer"
    class="group relative block hardcard cursor-pointer overflow-hidden"
    :style="{
      animationDelay: `${index * 50}ms`,
    }"
  >
    <!-- 顶部色条 -->
    <div
      class="h-1 w-full"
      :style="{ background: getColorFromName(title) }"
    ></div>

    <div
      class="origin-top-left transition-transform duration-200"
      :style="{
        transform: `scale(${size / 100})`,
        width: `${100 / (size / 100)}%`,
      }"
    >
      <div class="p-4 sm:p-5">
        <div class="flex items-start gap-3 sm:gap-4">
          <!-- 首字母方块 -->
          <div
            class="flex-shrink-0 w-11 h-11 sm:w-14 sm:h-14 flex items-center justify-center text-white font-black text-lg sm:text-2xl"
            :style="{
              background: getColorFromName(title),
              border: '2px solid var(--border)',
            }"
          >
            {{ getInitial(title) }}
          </div>

          <!-- 内容 -->
          <div class="flex-1 min-w-0">
            <h3 class="font-bold text-base sm:text-lg text-[var(--text-primary)] uppercase tracking-tight leading-snug truncate group-hover:text-[var(--accent)] transition-colors duration-150" style="font-family: 'Inter', sans-serif;">
              {{ title }}
            </h3>
            <span
              v-if="category"
              class="tag mt-1.5 mb-1.5"
            >
              {{ category }}
            </span>
            <p
              v-if="desc"
              class="text-[0.8125em] sm:text-[0.875em] leading-relaxed line-clamp-2 mt-1"
              :style="{ color: 'var(--text-secondary)', fontFamily: 'Inter, sans-serif' }"
            >
              {{ desc }}
            </p>
          </div>
        </div>

        <!-- 底部 -->
        <div class="mt-3 pt-2.5 flex items-center justify-between" style="border-top: 1px solid var(--border-thin);">
          <span class="font-mono text-[0.625em] sm:text-[0.6875em] uppercase tracking-wider truncate" :style="{ color: 'var(--text-secondary)' }">
            {{ getHostname(url) }}
          </span>
          <svg class="w-3.5 h-3.5 sm:w-4 sm:h-4 group-hover:translate-x-1 transition-all duration-150 flex-shrink-0 ml-2" :style="{ color: 'var(--text-secondary)' }" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="square" stroke-linejoin="miter" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
          </svg>
        </div>
      </div>
    </div>
  </a>
</template>
