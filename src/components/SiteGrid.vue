<script setup lang="ts">
import SiteCard from './SiteCard.vue'

interface Site {
  title: string
  url: string
  desc?: string
  category?: string
}

defineProps<{
  sites: Site[]
  columns: number
  cardSize: number
}>()
</script>

<template>
  <div
    class="grid gap-5"
    :style="{
      gridTemplateColumns: `repeat(${columns}, minmax(0, 1fr))`
    }"
  >
    <div
      v-for="(site, index) in sites"
      :key="site.url"
      class="animate-fade-in-up"
      :style="{ animationDelay: `${index * 50}ms` }"
    >
      <SiteCard
        :title="site.title"
        :url="site.url"
        :desc="site.desc"
        :category="site.category"
        :index="index"
        :size="cardSize"
      />
    </div>
  </div>

  <!-- 空状态 -->
  <div
    v-if="sites.length === 0"
    class="text-center py-20"
  >
    <div class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-[var(--bg-tertiary)] mb-4">
      <svg class="w-8 h-8 text-[var(--text-secondary)]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
      </svg>
    </div>
    <p class="text-lg text-[var(--text-secondary)]">没有找到匹配的网站</p>
    <p class="text-sm text-[var(--text-secondary)] mt-2 opacity-70">尝试调整搜索条件或筛选器</p>
  </div>
</template>
