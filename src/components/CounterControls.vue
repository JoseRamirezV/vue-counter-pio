<script setup lang="ts">
import { useCounterStore } from '../stores/counter'

const counter = useCounterStore()

const increment = () => counter.increment()
const decrement = () => counter.decrement()
const reset = () => counter.reset()
</script>

<template>
  <div class="counter-controls">
    <button class="btn" @click="decrement">-</button>
    <button class="btn" @click="increment">+</button>
    <button class="btn small" @click="reset">Reset</button>
  </div>
</template>

<style scoped>
.counter-controls {
  display: flex;
  gap: 8px;
  align-items: center;
}

.btn {
  padding: 8px 12px;
  font-size: 1rem;
  cursor: pointer;
}

.btn.small {
  padding: 6px 10px;
  font-size: 0.9rem;
}
</style>
