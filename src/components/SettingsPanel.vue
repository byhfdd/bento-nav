<script setup lang="ts">
interface Settings {
  columns: number
  cardSize: number
  fontSize: number
  scale: number
  darkMode: boolean
}

const props = defineProps<{
  modelValue: Settings
  visible: boolean
}>()

const emit = defineEmits<{
  'update:modelValue': [value: Settings]
  'update:visible': [value: boolean]
}>()

function updateField<K extends keyof Settings>(key: K, value: Settings[K]) {
  emit('update:modelValue', { ...props.modelValue, [key]: value })
}

function close() {
  emit('update:visible', false)
}

function resetToDefault() {
  emit('update:modelValue', {
    columns: 4,
    cardSize: 100,
    fontSize: 100,
    scale: 100,
    darkMode: true
  })
}
</script>

<template>
  <Teleport to="body">
    <Transition name="fade">
      <div
        v-if="visible"
        class="fixed inset-0 z-50 flex items-end sm:items-center justify-center p-0 sm:p-4 bg-black/80"
        @click.self="close"
      >
        <div
          class="w-full sm:max-w-md sm:rounded-none"
          :style="{
            border: '3px solid var(--border)',
            borderTop: 'none',
            background: 'var(--bg-secondary)',
            boxShadow: 'var(--shadow)',
          }"
        >
          <!-- 标题栏 -->
          <div class="flex items-center justify-between px-4 sm:px-6 py-3 sm:py-4" style="border-bottom: 2px solid var(--border);">
            <div class="flex items-center gap-2 sm:gap-3">
              <span class="tag tag-accent">SYS</span>
              <h2 class="text-lg sm:text-xl font-black text-[var(--text-primary)] uppercase tracking-wider">
                设置
              </h2>
            </div>
            <button
              @click="close"
              class="w-9 h-9 sm:w-10 sm:h-10 flex items-center justify-center cursor-pointer hover:bg-[var(--bg-tertiary)] transition-colors"
              :style="{ border: '2px solid var(--border)' }"
              aria-label="关闭设置"
            >
              <svg class="w-3.5 h-3.5 sm:w-4 sm:h-4 text-[var(--text-primary)]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="square" stroke-linejoin="miter" stroke-width="2.5" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>

          <div class="p-4 sm:p-6 space-y-4 sm:space-y-5">
            <!-- 每行显示数量 -->
            <div>
              <div class="flex items-center justify-between mb-2">
                <label class="font-mono text-[10px] sm:text-xs font-bold text-[var(--text-secondary)] uppercase tracking-wider">
                  每行数量
                </label>
                <span class="font-mono text-sm font-bold text-[var(--accent)]">
                  {{ props.modelValue.columns }}
                </span>
              </div>
              <input
                :value="props.modelValue.columns"
                @change="updateField('columns', Number(($event.target as HTMLInputElement).value))"
                type="range"
                min="2"
                max="6"
                step="1"
                class="w-full accent-[var(--accent)]"
                aria-label="每行显示数量"
              />
            </div>

            <!-- 卡片大小 -->
            <div>
              <div class="flex items-center justify-between mb-2">
                <label class="font-mono text-[10px] sm:text-xs font-bold text-[var(--text-secondary)] uppercase tracking-wider">
                  卡片大小
                </label>
                <span class="font-mono text-sm font-bold text-[var(--accent)]">
                  {{ props.modelValue.cardSize }}%
                </span>
              </div>
              <input
                :value="props.modelValue.cardSize"
                @change="updateField('cardSize', Number(($event.target as HTMLInputElement).value))"
                type="range"
                min="70"
                max="130"
                step="5"
                class="w-full accent-[var(--accent)]"
                aria-label="卡片大小"
              />
            </div>

            <!-- 文字大小 -->
            <div>
              <div class="flex items-center justify-between mb-2">
                <label class="font-mono text-[10px] sm:text-xs font-bold text-[var(--text-secondary)] uppercase tracking-wider">
                  文字大小
                </label>
                <span class="font-mono text-sm font-bold text-[var(--accent)]">
                  {{ props.modelValue.fontSize }}%
                </span>
              </div>
              <input
                :value="props.modelValue.fontSize"
                @change="updateField('fontSize', Number(($event.target as HTMLInputElement).value))"
                type="range"
                min="80"
                max="120"
                step="5"
                class="w-full accent-[var(--accent)]"
                aria-label="文字大小"
              />
            </div>

            <!-- 整体缩放 -->
            <div>
              <div class="flex items-center justify-between mb-2">
                <label class="font-mono text-[10px] sm:text-xs font-bold text-[var(--text-secondary)] uppercase tracking-wider">
                  整体缩放
                </label>
                <span class="font-mono text-sm font-bold text-[var(--accent)]">
                  {{ props.modelValue.scale }}%
                </span>
              </div>
              <input
                :value="props.modelValue.scale"
                @change="updateField('scale', Number(($event.target as HTMLInputElement).value))"
                type="range"
                min="80"
                max="120"
                step="5"
                class="w-full accent-[var(--accent)]"
                aria-label="整体缩放"
              />
            </div>

            <!-- 主题切换 -->
            <div class="flex items-center justify-between pt-2" style="border-top: 2px solid var(--border-thin);">
              <label class="font-mono text-[10px] sm:text-xs font-bold text-[var(--text-secondary)] uppercase tracking-wider">
                主题模式
              </label>
              <button
                @click="updateField('darkMode', !props.modelValue.darkMode)"
                class="flex items-center gap-2 px-3 sm:px-4 py-2 font-mono text-[10px] sm:text-xs font-bold uppercase tracking-wider cursor-pointer transition-colors"
                :class="props.modelValue.darkMode
                  ? 'bg-[var(--accent)] text-white'
                  : 'bg-[var(--bg-tertiary)] text-[var(--text-primary)]'"
                :style="{ border: '2px solid var(--border)' }"
                :aria-label="props.modelValue.darkMode ? '切换到日间模式' : '切换到夜间模式'"
              >
                <svg v-if="props.modelValue.darkMode" class="w-3.5 h-3.5 sm:w-4 sm:h-4" fill="currentColor" viewBox="0 0 20 20">
                  <path d="M17.293 13.293A8 8 0 016.707 2.707a8.001 8.001 0 1010.586 10.586z" />
                </svg>
                <svg v-else class="w-3.5 h-3.5 sm:w-4 sm:h-4" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 2a1 1 0 011 1v1a1 1 0 11-2 0V3a1 1 0 011-1zm4 8a4 4 0 11-8 0 4 4 0 018 0zm-.464 4.95l.707.707a1 1 0 001.414-1.414l-.707-.707a1 1 0 00-1.414 1.414zm2.12-10.607a1 1 0 010 1.414l-.706.707a1 1 0 11-1.414-1.414l.707-.707a1 1 0 011.414 0zM17 11a1 1 0 100-2h-1a1 1 0 100 2h1zm-7 4a1 1 0 011 1v1a1 1 0 11-2 0v-1a1 1 0 011-1zM5.05 6.464A1 1 0 106.465 5.05l-.708-.707a1 1 0 00-1.414 1.414l.707.707zm1.414 8.486l-.707.707a1 1 0 01-1.414-1.414l.707-.707a1 1 0 011.414 1.414zM4 11a1 1 0 100-2H3a1 1 0 000 2h1z" clip-rule="evenodd" />
                </svg>
                {{ props.modelValue.darkMode ? 'DARK' : 'LIGHT' }}
              </button>
            </div>

            <!-- 按钮行 -->
            <div class="flex gap-0 pt-4" style="border-top: 2px solid var(--border);">
              <button
                @click="resetToDefault"
                class="flex-1 px-4 py-3 font-mono text-xs font-bold uppercase tracking-wider cursor-pointer transition-colors hover:bg-[var(--bg-tertiary)] text-[var(--text-primary)]"
                :style="{ border: '2px solid var(--border)', marginRight: '-2px' }"
              >
                恢复默认
              </button>
              <button
                @click="close"
                class="flex-1 px-4 py-3 font-mono text-xs font-bold uppercase tracking-wider cursor-pointer text-white bg-[var(--accent)] hover:opacity-90 transition-opacity"
                :style="{ border: '2px solid var(--accent)' }"
              >
                完成
              </button>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
