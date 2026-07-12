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
}>()
</script>

<template>
  <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5">
    <div
      v-for="(site, index) in sites"
      :key="site.url"
      class="animate-fade-in-up"
      :style="{ animationDelay: `${index * 50}ms`, opacity: 0 }"
    >
      <SiteCard
        :title="site.title"
        :url="site.url"
        :desc="site.desc"
        :category="site.category"
        :index="index"
      />
    </div>
  </div>

  <!-- 空状态 -->
  <div
    v-if="sites.length === 0"
    class="text-center py-20 text-[var(--text-secondary)] font-rajdhani"
  >
    <p class="text-xl">没有找到匹配的网站</p>
  </div>
</template>
