<script setup lang="ts">
import { ref, computed } from 'vue'
import HeaderSection from './components/HeaderSection.vue'
import CategoryFilter from './components/CategoryFilter.vue'
import SearchBox from './components/SearchBox.vue'
import SiteGrid from './components/SiteGrid.vue'
import sitesData from './data/sites.json'

interface Site {
  title: string
  url: string
  desc?: string
  category?: string
}

const selectedCategory = ref<string>('全部')
const searchQuery = ref<string>('')

// 提取所有分类（去重）
const categories = computed(() => {
  const cats = new Set<string>()
  cats.add('全部')
  sitesData.forEach((site: Site) => {
    if (site.category) {
      cats.add(site.category)
    }
  })
  return Array.from(cats)
})

// 过滤逻辑
const filteredSites = computed(() => {
  return sitesData.filter((site: Site) => {
    const matchCategory = selectedCategory.value === '全部' ||
                         site.category === selectedCategory.value
    const query = searchQuery.value.toLowerCase()
    const matchSearch = !query ||
                       site.title.toLowerCase().includes(query) ||
                       (site.desc && site.desc.toLowerCase().includes(query))
    return matchCategory && matchSearch
  })
})
</script>

<template>
  <div class="min-h-screen bg-[var(--bg-primary)] p-4 md:p-8">
    <div class="max-w-7xl mx-auto">
      <HeaderSection />
      <CategoryFilter
        :categories="categories"
        :selected="selectedCategory"
        @update:selected="selectedCategory = $event"
      />
      <SearchBox v-model="searchQuery" />
      <SiteGrid :sites="filteredSites" />
    </div>
  </div>
</template>
