<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue'
import HeaderSection from './components/HeaderSection.vue'
import CategoryFilter from './components/CategoryFilter.vue'
import SearchBox from './components/SearchBox.vue'
import SiteGrid from './components/SiteGrid.vue'
import SettingsPanel from './components/SettingsPanel.vue'
import TerminalLog from './components/TerminalLog.vue'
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

const SETTINGS_VERSION = 2

const defaultSettings: Settings = {
  columns: 4,
  cardSize: 100,
  fontSize: 100,
  scale: 100,
  darkMode: false
}

function loadSettings(): Settings {
  try {
    const saved = localStorage.getItem('nav-settings')
    if (saved) {
      const parsed = JSON.parse(saved)
      // 版本不匹配则使用默认值（首次加载或升级后重置）
      if (parsed._v !== SETTINGS_VERSION) {
        localStorage.removeItem('nav-settings')
        return { ...defaultSettings }
      }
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
  document.documentElement.style.fontSize = `${settings.value.fontSize}%`
})

watch(settings, (newSettings) => {
  localStorage.setItem('nav-settings', JSON.stringify({ ...newSettings, _v: SETTINGS_VERSION }))
  applyTheme(newSettings.darkMode)
  document.documentElement.style.fontSize = `${newSettings.fontSize}%`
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
  <div
    class="min-h-screen bg-[var(--bg-primary)]"
    :style="{
      fontSize: `${settings.fontSize}%`,
      transform: `scale(${settings.scale / 100})`,
      transformOrigin: 'top center',
      width: settings.scale !== 100 ? `${100 / (settings.scale / 100)}%` : '100%',
      marginLeft: settings.scale !== 100 ? `${-(100 / (settings.scale / 100) - 100) / 2}%` : '0',
    }"
  >
    <SettingsPanel
      v-model="settings"
      v-model:visible="showSettings"
    />
    <div
      class="p-3 sm:p-6 md:p-8 transition-all duration-200"
      :style="{
        '--grid-max-cols': '4',
      }"
    >
      <div class="max-w-[1400px] mx-auto">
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
        
        <!-- 底部组件区域 -->
        <div class="mt-12">
          <TerminalLog />
        </div>
      </div>
    </div>
  </div>
</template>

<style>
/* 响应式网格列数限制 */
@media (max-width: 639px) {
  :root {
    --grid-max-cols: 1 !important;
  }
}
@media (min-width: 640px) and (max-width: 767px) {
  :root {
    --grid-max-cols: 2 !important;
  }
}
@media (min-width: 768px) and (max-width: 1023px) {
  :root {
    --grid-max-cols: 3 !important;
  }
}
@media (min-width: 1024px) {
  :root {
    --grid-max-cols: 4 !important;
  }
}
</style>
