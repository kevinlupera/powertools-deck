<script setup lang="ts">
import { useNav } from '@slidev/client'
const { currentPage, total } = useNav()
</script>

<template>
  <footer class="deck-footer">
    <span>Kevin Lupera</span>
    <span>{{ String(currentPage).padStart(2, '0') }} / {{ String(total).padStart(2, '0') }}</span>
  </footer>
</template>

<style>
.deck-footer {
  position: absolute; left: 0; right: 0; bottom: 0; z-index: 10;
  display: flex; justify-content: space-between; padding: 8px 40px;
  font-size: 14px; color: var(--muted); font-family: var(--font-body);
}
</style>
