<script setup lang="ts">
defineProps<{
  categories: string[]
  selected: string
}>()

const emit = defineEmits<{
  (e: 'update:selected', value: string): void
}>()
</script>

<template>
  <div class="mb-5 sm:mb-6 overflow-x-auto pb-2 -mx-3 sm:mx-0 px-3 sm:px-0">
    <div class="flex gap-0 min-w-max">
      <button
        v-for="cat in categories"
        :key="cat"
        @click="emit('update:selected', cat)"
        class="px-3 sm:px-5 py-1.5 sm:py-2 font-mono text-[10px] sm:text-xs font-bold uppercase tracking-wider transition-all duration-200 cursor-pointer relative"
        :class="selected === cat
          ? 'bg-[var(--accent)] text-white'
          : 'bg-[var(--bg-secondary)] text-[var(--text-secondary)] hover:text-[var(--text-primary)]'"
        :style="{
          border: '2px solid var(--border)',
          marginRight: '-2px',
        }"
      >
        <span class="relative z-10">{{ cat }}</span>
        <!-- 选中态底部动效条 -->
        <span
          v-if="selected === cat"
          class="absolute bottom-0 left-0 right-0 h-[2px] bg-white animate-[slideUp_0.2s_ease-out]"
        ></span>
      </button>
    </div>
  </div>
</template>

<style scoped>
@keyframes slideUp {
  from {
    transform: translateY(100%);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}
</style>
