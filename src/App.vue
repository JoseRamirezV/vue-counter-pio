<script setup lang="ts">
import CounterDisplay from './components/CounterDisplay.vue'
import CounterControls from './components/CounterControls.vue'
</script>

<template>
  <div id="app">
    <h1>Pinia Counter Example</h1>
    <CounterDisplay />
    <CounterControls />
    <p class="hint">This example uses `src/stores/counter.ts` (Pinia store).</p>
  </div>
</template>

<style scoped>
#app {
  max-width: 520px;
  margin: 36px auto;
  padding: 18px;
  font-family:
    system-ui,
    -apple-system,
    'Segoe UI',
    Roboto,
    'Helvetica Neue',
    Arial;
  color: #1f2937;
}

h1 {
  margin: 0 0 8px 0;
  font-size: 1.5rem;
}

.hint {
  margin-top: 14px;
  color: #6b7280;
  font-size: 0.9rem;
}
</style>
