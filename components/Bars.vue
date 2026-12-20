<script setup lang="ts">
// Usage: <Bars :items="[{ label: 'Python', value: 3305 }]" unit="estrellas" as-of="20-dic-2026" />
// Sorted horizontal bars; the first (largest) bar is the accent. Mount animation only.
import { computed } from 'vue'

const props = defineProps<{ items: { label: string; value: number }[]; unit?: string; asOf?: string }>()
const sorted = computed(() => [...props.items].sort((a, b) => b.value - a.value))
const max = computed(() => Math.max(...props.items.map(i => i.value)))
const fmt = (n: number) => n.toLocaleString('es-ES')
</script>

<template>
  <figure class="bars">
    <div v-for="(it, i) in sorted" :key="it.label" class="row">
      <span class="label">{{ it.label }}</span>
      <span class="track">
        <span class="bar" :class="{ accent: i === 0 }" :style="{ width: `${(it.value / max) * 100}%`, animationDelay: `${i * 120}ms` }" />
      </span>
      <span class="value">{{ fmt(it.value) }}</span>
    </div>
    <figcaption v-if="asOf">{{ unit }} · consultado el {{ asOf }}</figcaption>
  </figure>
</template>

<style scoped>
.bars { margin: 0; display: grid; gap: 14px; }
.row { display: grid; grid-template-columns: 110px 1fr 70px; align-items: center; gap: 14px; font-size: 18px; }
.label { color: var(--fg); font-weight: 600; }
.track { background: var(--panel); border: 1px solid var(--line); border-radius: 6px; height: 28px; overflow: hidden; }
.bar { display: block; height: 100%; background: var(--muted); transform-origin: left; animation: grow 0.6s both ease-out; }
.bar.accent { background: var(--accent); }
.value { color: var(--fg); font-family: var(--font-mono); text-align: right; }
figcaption { color: var(--muted); font-size: 14px; }
@keyframes grow { from { transform: scaleX(0); } to { transform: none; } }
@media (prefers-reduced-motion: reduce) { .bar { animation: none; } }
</style>
