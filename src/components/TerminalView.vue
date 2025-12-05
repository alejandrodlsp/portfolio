<template>
  <div class="terminal-view">
    <div class="terminal-wrapper">
      <Terminal />
    </div>
  </div>
</template>

<script setup>
import Terminal from './Terminal.vue'

defineEmits(['goHome'])
</script>

<style scoped>
.terminal-view {
  min-height: 100vh;
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  position: relative;
}

.terminal-wrapper {
  max-width: 1000px;
  margin: 0 auto;
}

@media (max-width: 768px) {
  .terminal-view {
    padding: 1rem;
  }
}
</style>
