<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue'
import HeaderSection from './components/HeaderSection.vue'
import CategoryFilter from './components/CategoryFilter.vue'
import SearchBox from './components/SearchBox.vue'
import SiteGrid from './components/SiteGrid.vue'
import SettingsPanel from './components/SettingsPanel.vue'
import sitesData from './data/sites.json'

interface Site {
  title: string
  url: string
  desc?: string
  category?: string
}

interface Settings {
  columns: number
  cardSize: number
  fontSize: number
  scale: number
  darkMode: boolean
}

const defaultSettings: Settings = {
  columns: 4,
  cardSize: 100,
  fontSize: 100,
  scale: 100,
  darkMode: true
}

function loadSettings(): Settings {
  try {
    const saved = localStorage.getItem('nav-settings')
    if (saved) {
      const parsed = JSON.parse(saved)
      // 确保所有必需字段都存在
      return {
        columns: parsed.columns ?? defaultSettings.columns,
        cardSize: parsed.cardSize ?? defaultSettings.cardSize,
        fontSize: parsed.fontSize ?? defaultSettings.fontSize,
        scale: parsed.scale ?? defaultSettings.scale,
        darkMode: parsed.darkMode ?? defaultSettings.darkMode
      }
    }
  } catch (e) {
    console.warn('Failed to load settings:', e)
  }
  return { ...defaultSettings }
}

const settings = ref<Settings>(loadSettings())
const showSettings = ref(false)

function applyTheme(dark: boolean) {
  document.documentElement.setAttribute('data-theme', dark ? 'dark' : 'light')
}

onMounted(() => {
  applyTheme(settings.value.darkMode)
})

// 监听设置变化
watch(settings, (newSettings) => {
  localStorage.setItem('nav-settings', JSON.stringify(newSettings))
  applyTheme(newSettings.darkMode)
}, { deep: true, flush: 'post' })

const selectedCategory = ref<string>('全部')
const searchQuery = ref<string>('')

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
  <div class="min-h-screen bg-[var(--bg-primary)] relative overflow-hidden">
    <!-- Ambient glow background -->
    <div class="fixed inset-0 pointer-events-none" :style="{ background: 'var(--ambient-glow)' }"></div>

    <SettingsPanel
      v-model="settings"
      v-model:visible="showSettings"
    />
    <div
      class="relative z-10 p-4 md:p-8 transition-all duration-300"
      :style="{
        fontSize: `${settings.fontSize}%`,
        '--card-scale': settings.cardSize / 100,
        '--grid-columns': settings.columns
      }"
    >
      <div class="max-w-7xl mx-auto">
        <HeaderSection @open-settings="showSettings = true" />
        <CategoryFilter
          :categories="categories"
          :selected="selectedCategory"
          @update:selected="selectedCategory = $event"
        />
        <SearchBox v-model="searchQuery" />
        <SiteGrid
          :sites="filteredSites"
          :columns="settings.columns"
          :card-size="settings.cardSize"
        />
      </div>
    </div>
  </div>
</template>
