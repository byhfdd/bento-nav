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
  <div class="mb-6 overflow-x-auto pb-2">
    <div class="flex gap-3 min-w-max">
      <button
        v-for="cat in categories"
        :key="cat"
        @click="emit('update:selected', cat)"
        :class="[
          'px-5 py-2 rounded-full font-rajdhani text-sm font-medium transition-all duration-300 whitespace-nowrap',
          selected === cat
            ? 'bg-[var(--accent-cyan)] text-[var(--bg-primary)] shadow-[0_0_15px_var(--border-glow-strong)]'
            : 'bg-[var(--bg-secondary)] text-[var(--text-secondary)] border border-[var(--border-glow)] hover:border-[var(--accent-cyan)] hover:text-[var(--text-primary)]'
        ]"
      >
        {{ cat }}
      </button>
    </div>
  </div>
</template>
