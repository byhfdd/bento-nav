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
  const gradients = [
    'from-emerald-400 to-cyan-500',
    'from-violet-400 to-purple-500',
    'from-green-400 to-teal-500',
    'from-orange-400 to-amber-500',
    'from-indigo-400 to-blue-500',
    'from-pink-400 to-rose-500',
  ]
  const hash = name.split('').reduce((acc, char) => acc + char.charCodeAt(0), 0)
  return gradients[hash % gradients.length]
}
</script>

<template>
  <a
    :href="url"
    target="_blank"
    rel="noopener noreferrer"
    class="group relative block rounded-2xl p-5 transition-all duration-300 hover:-translate-y-1 cursor-pointer"
    :style="{
      animationDelay: `${index * 50}ms`,
      background: 'var(--bg-secondary)',
      backdropFilter: 'blur(var(--glass-blur))',
      WebkitBackdropFilter: 'blur(var(--glass-blur))',
      border: '1px solid var(--border-glow)',
      boxShadow: 'var(--shadow-glow)',
    }"
  >
    <!-- Hover gradient overlay -->
    <div
      class="absolute inset-0 rounded-2xl opacity-0 group-hover:opacity-[0.06] transition-opacity duration-300 pointer-events-none"
      :style="{
        background: 'linear-gradient(135deg, var(--accent-cyan) 0%, var(--accent-blue) 50%, var(--accent-purple) 100%)',
      }"
    ></div>

    <!-- Top edge highlight -->
    <div class="absolute top-0 left-6 right-6 h-px bg-gradient-to-r from-transparent via-[var(--accent-cyan)]/30 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>

    <div class="relative flex items-start gap-4">
      <!-- Icon -->
      <div
        :class="[
          'flex-shrink-0 w-12 h-12 rounded-xl bg-gradient-to-br flex items-center justify-center text-white font-bold text-lg shadow-lg transition-all duration-300 group-hover:scale-110 group-hover:shadow-[var(--shadow-glow-strong)]',
          getColorFromName(title)
        ]"
      >
        {{ getInitial(title) }}
      </div>

      <!-- Content -->
      <div class="flex-1 min-w-0">
        <div class="flex items-center justify-between mb-1.5 gap-2">
          <h3 class="font-semibold text-[var(--text-primary)] group-hover:text-[var(--accent-cyan)] transition-colors duration-300 truncate text-base leading-tight">
            {{ title }}
          </h3>
          <span
            v-if="category"
            class="flex-shrink-0 px-2.5 py-0.5 text-[11px] font-medium bg-[var(--bg-tertiary)] text-[var(--text-secondary)] rounded-full border border-[var(--border-glow)] whitespace-nowrap transition-all duration-300 group-hover:border-[var(--accent-cyan)]/30 group-hover:text-[var(--accent-cyan)]"
          >
            {{ category }}
          </span>
        </div>
        <p
          v-if="desc"
          class="text-sm text-[var(--text-secondary)] line-clamp-2 leading-relaxed"
        >
          {{ desc }}
        </p>
      </div>
    </div>

    <!-- Bottom accent line -->
    <div class="absolute bottom-0 left-6 right-6 h-px bg-gradient-to-r from-transparent via-[var(--accent-cyan)]/0 to-transparent group-hover:via-[var(--accent-cyan)]/40 transition-all duration-500"></div>
  </a>
</template>
