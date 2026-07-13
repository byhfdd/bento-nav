<script setup lang="ts">
import { computed, ref, onMounted, onUnmounted } from 'vue'
import SiteCard from './SiteCard.vue'

interface Site {
  title: string
  url: string
  desc?: string
  category?: string
}

const props = defineProps<{
  sites: Site[]
  columns: number
  cardSize: number
}>()

const windowWidth = ref(typeof window !== 'undefined' ? window.innerWidth : 1024)

function handleResize() {
  windowWidth.value = window.innerWidth
}

onMounted(() => {
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
})

// 移动端1列, 小屏2列, 平板3列, 桌面用设置值
const effectiveColumns = computed(() => {
  const w = windowWidth.value
  if (w < 640) return 1
  if (w < 768) return 2
  if (w < 1024) return Math.min(props.columns, 3)
  return props.columns
})
</script>

<template>
  <div
    class="grid gap-3 sm:gap-4"
    :style="{
      gridTemplateColumns: `repeat(${effectiveColumns}, minmax(0, 1fr))`,
    }"
  >
    <TransitionGroup name="card">
      <div
        v-for="(site, index) in sites"
        :key="site.url"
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
    </TransitionGroup>
  </div>

  <!-- 空状态 -->
  <Transition name="fade">
    <div
      v-if="sites.length === 0"
      class="text-center py-20"
    >
      <div class="font-mono text-xs text-[var(--text-secondary)] uppercase tracking-widest mb-2">NO RESULTS</div>
      <p class="text-lg text-[var(--text-secondary)]">没有找到匹配的网站</p>
      <p class="text-sm text-[var(--text-secondary)] mt-1 opacity-70">尝试调整搜索条件或筛选器</p>
    </div>
  </Transition>
</template>

<style scoped>
/* 分类切换动效 */
.card-enter-active {
  transition: all 0.4s cubic-bezier(0.22, 1, 0.36, 1);
}
.card-leave-active {
  transition: all 0.3s cubic-bezier(0.22, 1, 0.36, 1);
}
.card-enter-from {
  opacity: 0;
  transform: translateY(20px) scale(0.9);
}
.card-leave-to {
  opacity: 0;
  transform: translateY(-10px) scale(0.9);
}
.card-move {
  transition: transform 0.4s cubic-bezier(0.22, 1, 0.36, 1);
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
