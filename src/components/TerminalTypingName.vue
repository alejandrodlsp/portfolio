<template>
  <div class="terminal-typing-name">
    <span class="typed-text">
      <span class="name-part highlight" v-if="displayedText.length > 0">
        {{ getHighlightedPart() }}
      </span>
      <span class="name-part normal" v-if="displayedText.length > 9">
        {{ getNormalPart() }}
      </span>
    </span>
    <span class="cursor blinking">█</span>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const fullText = 'Alejandro De los Santos'
const displayedText = ref('')
const isTyping = ref(true)

const getHighlightedPart = () => {
  return displayedText.value.slice(0, Math.min(9, displayedText.value.length))
}

const getNormalPart = () => {
  return displayedText.value.slice(9)
}

const typeText = async () => {  
  await new Promise(resolve => setTimeout(resolve, 1000))

  for (let i = 0; i <= fullText.length; i++) {
    displayedText.value = fullText.slice(0, i)
    
    const delay = Math.random() * 80 + 70
    await new Promise(resolve => setTimeout(resolve, delay))
    
    if (fullText[i] === ' ') {
      await new Promise(resolve => setTimeout(resolve, 150))
    }
  }
  
  isTyping.value = false
}

onMounted(() => {
  typeText()
})
</script>

<style scoped>
.terminal-typing-name {
  font-family: var(--font-mono);
  display: inline-flex;
  align-items: center;
}

.typed-text {
  display: inline-flex;
  font-weight: 700;
  font-size: inherit;
}

.name-part.highlight {
  color: var(--accent-primary);
  text-shadow: 
    0 0 10px rgba(236, 72, 153, 0.4),
    var(--text-shadow-subtle);
}

.name-part.normal {
  margin-left: 1rem;
  color: var(--text-primary);
  text-shadow: var(--text-shadow-subtle);
}

.cursor {
  color: var(--accent-success);
  font-weight: 400;
  margin-left: 3px;
  transition: opacity 0.1s ease-in-out;
  text-shadow: 0 0 8px currentColor;
}

.cursor.blinking {
  animation: blink 1s infinite;
}

@keyframes blink {
  0%, 50% { 
    opacity: 1; 
  }
  51%, 100% { 
    opacity: 0; 
  }
}
</style>
