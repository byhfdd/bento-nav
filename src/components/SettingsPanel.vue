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
        class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/50 backdrop-blur-sm"
        @click.self="close"
      >
        <div class="bg-[var(--bg-secondary)] border border-[var(--border-glow)] rounded-2xl p-6 max-w-md w-full shadow-[0_0_40px_var(--border-glow)]">
          <div class="flex items-center justify-between mb-6">
            <h2 class="font-orbitron text-2xl font-bold text-[var(--text-primary)]">
              设置
            </h2>
            <button
              @click="close"
              class="text-[var(--text-secondary)] hover:text-[var(--accent-cyan)] transition-colors"
            >
              <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>

          <div class="space-y-6">
            <!-- 每行显示数量 -->
            <div>
              <label class="block font-rajdhani text-[var(--text-primary)] mb-2 font-semibold">
                每行显示数量: {{ props.modelValue.columns }}
              </label>
              <input
                :value="props.modelValue.columns"
                @input="updateField('columns', Number(($event.target as HTMLInputElement).value))"
                type="range"
                min="2"
                max="6"
                step="1"
                class="w-full accent-[var(--accent-cyan)]"
              />
              <div class="flex justify-between text-xs text-[var(--text-secondary)] mt-1">
                <span>2</span>
                <span>6</span>
              </div>
            </div>

            <!-- 卡片大小 -->
            <div>
              <label class="block font-rajdhani text-[var(--text-primary)] mb-2 font-semibold">
                卡片大小: {{ props.modelValue.cardSize }}%
              </label>
              <input
                :value="props.modelValue.cardSize"
                @input="updateField('cardSize', Number(($event.target as HTMLInputElement).value))"
                type="range"
                min="70"
                max="130"
                step="5"
                class="w-full accent-[var(--accent-cyan)]"
              />
              <div class="flex justify-between text-xs text-[var(--text-secondary)] mt-1">
                <span>70%</span>
                <span>130%</span>
              </div>
            </div>

            <!-- 文字大小 -->
            <div>
              <label class="block font-rajdhani text-[var(--text-primary)] mb-2 font-semibold">
                文字大小: {{ props.modelValue.fontSize }}%
              </label>
              <input
                :value="props.modelValue.fontSize"
                @input="updateField('fontSize', Number(($event.target as HTMLInputElement).value))"
                type="range"
                min="80"
                max="120"
                step="5"
                class="w-full accent-[var(--accent-cyan)]"
              />
              <div class="flex justify-between text-xs text-[var(--text-secondary)] mt-1">
                <span>80%</span>
                <span>120%</span>
              </div>
            </div>

            <!-- 整体缩放 -->
            <div>
              <label class="block font-rajdhani text-[var(--text-primary)] mb-2 font-semibold">
                整体缩放: {{ props.modelValue.scale }}%
              </label>
              <input
                :value="props.modelValue.scale"
                @input="updateField('scale', Number(($event.target as HTMLInputElement).value))"
                type="range"
                min="80"
                max="120"
                step="5"
                class="w-full accent-[var(--accent-cyan)]"
              />
              <div class="flex justify-between text-xs text-[var(--text-secondary)] mt-1">
                <span>80%</span>
                <span>120%</span>
              </div>
            </div>

            <!-- 主题切换 -->
            <div class="flex items-center justify-between">
              <label class="font-rajdhani text-[var(--text-primary)] font-semibold">
                {{ props.modelValue.darkMode ? '夜间模式' : '日间模式' }}
              </label>
              <button
                @click="updateField('darkMode', !props.modelValue.darkMode)"
                class="relative w-14 h-7 bg-[var(--bg-tertiary)] rounded-full border border-[var(--border-glow)] transition-colors"
                :class="{ 'bg-[var(--accent-cyan)]': props.modelValue.darkMode }"
              >
                <span
                  class="absolute top-0.5 left-0.5 w-6 h-6 bg-white rounded-full transition-transform flex items-center justify-center text-sm"
                  :class="{ 'translate-x-7': props.modelValue.darkMode }"
                >
                  {{ props.modelValue.darkMode ? '🌙' : '☀️' }}
                </span>
              </button>
            </div>

            <!-- 重置按钮 -->
            <div class="flex gap-3 pt-4 border-t border-[var(--border-glow)]">
              <button
                @click="resetToDefault"
                class="flex-1 px-4 py-2 font-rajdhani font-semibold bg-[var(--bg-tertiary)] text-[var(--text-primary)] rounded-lg border border-[var(--border-glow)] hover:border-[var(--accent-cyan)] transition-all"
              >
                恢复默认
              </button>
              <button
                @click="close"
                class="flex-1 px-4 py-2 font-rajdhani font-semibold bg-gradient-to-r from-[var(--accent-cyan)] to-[var(--accent-blue)] text-white rounded-lg hover:shadow-[0_0_20px_var(--accent-cyan)] transition-all"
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
