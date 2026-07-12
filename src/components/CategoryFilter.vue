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
  <div class="mb-6 overflow-x-auto pb-2 scrollbar-hide">
    <div class="flex gap-2 min-w-max">
      <button
        v-for="cat in categories"
        :key="cat"
        @click="emit('update:selected', cat)"
        class="px-4 py-1.5 rounded-full text-sm font-medium transition-all duration-300 whitespace-nowrap cursor-pointer"
        :class="selected === cat
          ? 'bg-[var(--accent-cyan)] text-[var(--bg-primary)] shadow-[var(--shadow-glow)]'
          : ''"
        :style="selected !== cat ? {
          background: 'var(--bg-secondary)',
          backdropFilter: 'blur(var(--glass-blur))',
          WebkitBackdropFilter: 'blur(var(--glass-blur))',
          border: '1px solid var(--border-glow)',
          color: 'var(--text-secondary)',
        } : {}"
      >
        {{ cat }}
      </button>
    </div>
  </div>
</template>
