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
    'from-cyan-500 to-blue-500',
    'from-purple-500 to-pink-500',
    'from-green-500 to-teal-500',
    'from-orange-500 to-red-500',
    'from-indigo-500 to-purple-500',
    'from-pink-500 to-rose-500',
  ]
  const hash = name.split('').reduce((acc, char) => acc + char.charCodeAt(0), 0)
  return colors[hash % colors.length]
}
</script>

<template>
  <a
    :href="url"
    target="_blank"
    rel="noopener noreferrer"
    class="group block bg-[var(--bg-secondary)] border border-[var(--border-glow)] rounded-xl p-5 transition-all duration-300 hover:-translate-y-2 hover:shadow-[0_0_25px_var(--border-glow)] hover:border-[var(--accent-cyan)]"
    :style="{
      animationDelay: `${index * 50}ms`,
      zoom: size / 100
    }"
  >
    <div class="flex items-start gap-4">
      <!-- 首字母图标 -->
      <div
        :class="[
          'flex-shrink-0 w-12 h-12 rounded-lg bg-gradient-to-br flex items-center justify-center font-orbitron text-white font-bold text-lg',
          getColorFromName(title)
        ]"
      >
        {{ getInitial(title) }}
      </div>

      <!-- 内容区 -->
      <div class="flex-1 min-w-0">
        <div class="flex items-center justify-between mb-1">
          <h3 class="font-rajdhani font-semibold text-[var(--text-primary)] group-hover:text-[var(--accent-cyan)] transition-colors truncate">
            {{ title }}
          </h3>
          <span
            v-if="category"
            class="ml-2 px-2 py-0.5 text-xs bg-[var(--bg-tertiary)] text-[var(--text-secondary)] rounded-full border border-[var(--border-glow)] whitespace-nowrap"
          >
            {{ category }}
          </span>
        </div>
        <p
          v-if="desc"
          class="font-rajdhani text-sm text-[var(--text-secondary)] line-clamp-2"
        >
          {{ desc }}
        </p>
      </div>
    </div>
  </a>
</template>
