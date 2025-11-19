<script setup lang="ts">
import { useCounterStore } from '../stores/counter'

const counter = useCounterStore()
</script>

<template>
  <div class="counter-display">
    <p><strong>Count:</strong> {{ counter.count }}</p>
    <p><strong>Double:</strong> {{ counter.doubleCount }}</p>
  </div>
</template>

<style scoped>
.counter-display {
  margin: 12px 0;
  font-size: 1.1rem;
}

.counter-display p {
  margin: 6px 0;
}
</style>
