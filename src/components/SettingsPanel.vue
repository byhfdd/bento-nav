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
        class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60 backdrop-blur-md"
        @click.self="close"
      >
        <div
          class="rounded-2xl p-8 max-w-md w-full shadow-[var(--shadow-glow-strong)]"
          :style="{
            background: 'var(--bg-secondary)',
            backdropFilter: 'blur(20px)',
            WebkitBackdropFilter: 'blur(20px)',
            border: '1px solid var(--border-glow)',
          }"
        >
          <div class="flex items-center justify-between mb-8">
            <h2 class="text-2xl font-bold text-[var(--text-primary)]">
              设置
            </h2>
            <button
              @click="close"
              class="text-[var(--text-secondary)] hover:text-[var(--accent-cyan)] transition-colors p-2 rounded-lg hover:bg-[var(--bg-tertiary)] cursor-pointer"
              aria-label="关闭设置"
            >
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>

          <div class="space-y-6">
            <!-- 每行显示数量 -->
            <div>
              <label class="block text-[var(--text-primary)] mb-3 font-medium">
                每行显示数量: <span class="text-[var(--accent-cyan)] font-bold">{{ props.modelValue.columns }}</span>
              </label>
              <input
                :value="props.modelValue.columns"
                @change="updateField('columns', Number(($event.target as HTMLInputElement).value))"
                type="range"
                min="2"
                max="6"
                step="1"
                class="w-full accent-[var(--accent-cyan)]"
                aria-label="每行显示数量"
              />
              <div class="flex justify-between text-xs text-[var(--text-secondary)] mt-1">
                <span>2</span>
                <span>6</span>
              </div>
            </div>

            <!-- 卡片大小 -->
            <div>
              <label class="block text-[var(--text-primary)] mb-3 font-medium">
                卡片大小: <span class="text-[var(--accent-cyan)] font-bold">{{ props.modelValue.cardSize }}%</span>
              </label>
              <input
                :value="props.modelValue.cardSize"
                @change="updateField('cardSize', Number(($event.target as HTMLInputElement).value))"
                type="range"
                min="70"
                max="130"
                step="5"
                class="w-full accent-[var(--accent-cyan)]"
                aria-label="卡片大小"
              />
              <div class="flex justify-between text-xs text-[var(--text-secondary)] mt-1">
                <span>70%</span>
                <span>130%</span>
              </div>
            </div>

            <!-- 文字大小 -->
            <div>
              <label class="block text-[var(--text-primary)] mb-3 font-medium">
                文字大小: <span class="text-[var(--accent-cyan)] font-bold">{{ props.modelValue.fontSize }}%</span>
              </label>
              <input
                :value="props.modelValue.fontSize"
                @change="updateField('fontSize', Number(($event.target as HTMLInputElement).value))"
                type="range"
                min="80"
                max="120"
                step="5"
                class="w-full accent-[var(--accent-cyan)]"
                aria-label="文字大小"
              />
              <div class="flex justify-between text-xs text-[var(--text-secondary)] mt-1">
                <span>80%</span>
                <span>120%</span>
              </div>
            </div>

            <!-- 整体缩放 -->
            <div>
              <label class="block text-[var(--text-primary)] mb-3 font-medium">
                整体缩放: <span class="text-[var(--accent-cyan)] font-bold">{{ props.modelValue.scale }}%</span>
              </label>
              <input
                :value="props.modelValue.scale"
                @change="updateField('scale', Number(($event.target as HTMLInputElement).value))"
                type="range"
                min="80"
                max="120"
                step="5"
                class="w-full accent-[var(--accent-cyan)]"
                aria-label="整体缩放"
              />
              <div class="flex justify-between text-xs text-[var(--text-secondary)] mt-1">
                <span>80%</span>
                <span>120%</span>
              </div>
            </div>

            <!-- 主题切换 -->
            <div class="flex items-center justify-between">
              <label class="text-[var(--text-primary)] font-medium">
                {{ props.modelValue.darkMode ? '夜间模式' : '日间模式' }}
              </label>
              <button
                @click="updateField('darkMode', !props.modelValue.darkMode)"
                class="relative w-14 h-7 rounded-full border transition-colors cursor-pointer"
                :class="props.modelValue.darkMode ? 'bg-[var(--accent-cyan)]' : 'bg-[var(--bg-tertiary)]'"
                :style="{ borderColor: 'var(--border-glow)' }"
                :aria-label="props.modelValue.darkMode ? '切换到日间模式' : '切换到夜间模式'"
              >
                <span
                  class="absolute top-0.5 left-0.5 w-6 h-6 bg-white rounded-full transition-transform flex items-center justify-center shadow-md"
                  :class="{ 'translate-x-7': props.modelValue.darkMode }"
                >
                  <!-- 月亮图标（夜间模式） -->
                  <svg v-if="props.modelValue.darkMode" class="w-4 h-4 text-[var(--accent-cyan)]" fill="currentColor" viewBox="0 0 20 20">
                    <path d="M17.293 13.293A8 8 0 016.707 2.707a8.001 8.001 0 1010.586 10.586z" />
                  </svg>
                  <!-- 太阳图标（日间模式） -->
                  <svg v-else class="w-4 h-4 text-amber-500" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M10 2a1 1 0 011 1v1a1 1 0 11-2 0V3a1 1 0 011-1zm4 8a4 4 0 11-8 0 4 4 0 018 0zm-.464 4.95l.707.707a1 1 0 001.414-1.414l-.707-.707a1 1 0 00-1.414 1.414zm2.12-10.607a1 1 0 010 1.414l-.706.707a1 1 0 11-1.414-1.414l.707-.707a1 1 0 011.414 0zM17 11a1 1 0 100-2h-1a1 1 0 100 2h1zm-7 4a1 1 0 011 1v1a1 1 0 11-2 0v-1a1 1 0 011-1zM5.05 6.464A1 1 0 106.465 5.05l-.708-.707a1 1 0 00-1.414 1.414l.707.707zm1.414 8.486l-.707.707a1 1 0 01-1.414-1.414l.707-.707a1 1 0 011.414 1.414zM4 11a1 1 0 100-2H3a1 1 0 000 2h1z" clip-rule="evenodd" />
                  </svg>
                </span>
              </button>
            </div>

            <!-- 重置按钮 -->
            <div class="flex gap-3 pt-6" :style="{ borderTop: '1px solid var(--border-glow)' }">
              <button
                @click="resetToDefault"
                class="flex-1 px-4 py-2.5 font-medium rounded-lg transition-all cursor-pointer"
                :style="{
                  background: 'var(--bg-tertiary)',
                  color: 'var(--text-primary)',
                  border: '1px solid var(--border-glow)',
                }"
              >
                恢复默认
              </button>
              <button
                @click="close"
                class="flex-1 px-4 py-2.5 font-medium text-white rounded-lg hover:shadow-[var(--shadow-glow)] transition-all cursor-pointer"
                style="background: linear-gradient(135deg, var(--accent-cyan), var(--accent-blue));"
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
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
