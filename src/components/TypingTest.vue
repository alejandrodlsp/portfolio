<template>
  <div class="typing-test-container" @keydown="handleKeydown" tabindex="0" ref="testContainer">
    <div class="typing-test-header">
      <h2>⌨️ Typing Speed Test</h2>
      <div class="stats">
        <div class="stat">
          <span class="label">WPM:</span>
          <span class="value">{{ wpm }}</span>
        </div>
        <div class="stat">
          <span class="label">Accuracy:</span>
          <span class="value">{{ accuracy }}%</span>
        </div>
        <div class="stat">
          <span class="label">Time:</span>
          <span class="value">{{ timeLeft }}s</span>
        </div>
      </div>
    </div>
    
    <div class="typing-area">
      <div class="text-to-type">
        <span 
          v-for="(char, index) in textChars" 
          :key="index"
          :class="{
            'correct': index < typedText.length && typedText[index] === char,
            'incorrect': index < typedText.length && typedText[index] !== char,
            'current': index === typedText.length,
            'untyped': index > typedText.length
          }"
        >{{ char }}</span>
      </div>
      
      <div class="input-area">
        <input 
          v-model="typedText" 
          ref="typingInput"
          class="typing-input"
          :disabled="gameState !== 'playing'"
          @input="handleInput"
          placeholder="Start typing here..."
          spellcheck="false"
          autocomplete="off"
        />
      </div>
    </div>
    
    <div class="game-controls">
      <button v-if="gameState === 'waiting'" @click="startTest" class="start-btn">
        Start Test
      </button>
      <button v-if="gameState === 'finished'" @click="resetTest" class="reset-btn">
        Try Again
      </button>
      <button @click="closeTest" class="close-btn">
        Exit (ESC)
      </button>
    </div>
    
    <div v-if="gameState === 'finished'" class="results">
      <h3>🎉 Test Complete!</h3>
      <div class="final-stats">
        <div class="final-stat">
          <span class="big-number">{{ finalWpm }}</span>
          <span class="label">Words Per Minute</span>
        </div>
        <div class="final-stat">
          <span class="big-number">{{ finalAccuracy }}%</span>
          <span class="label">Accuracy</span>
        </div>
        <div class="final-stat">
          <span class="big-number">{{ Math.round((correctChars / testDuration) * 60) }}</span>
          <span class="label">Characters Per Minute</span>
        </div>
      </div>
      
      <div class="performance-message">
        {{ getPerformanceMessage() }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'

const emit = defineEmits(['close'])
const testContainer = ref(null)
const typingInput = ref(null)

// Test texts relacionados con programación
const testTexts = [
  "function calculateSum(a, b) { return a + b; } const result = calculateSum(10, 20);",
  "import React from 'react'; export default function Component() { return <div>Hello World</div>; }",
  "const users = await fetch('/api/users').then(res => res.json()); console.log(users);",
  "for (let i = 0; i < array.length; i++) { if (array[i] % 2 === 0) { evenNumbers.push(array[i]); } }",
  "class Rectangle { constructor(width, height) { this.width = width; this.height = height; } }",
  "git add . && git commit -m 'feat: implement typing test' && git push origin main",
  "SELECT users.name, COUNT(orders.id) as order_count FROM users LEFT JOIN orders ON users.id = orders.user_id GROUP BY users.id;",
  "const handleClick = (event) => { event.preventDefault(); setState(prevState => ({ ...prevState, isOpen: !prevState.isOpen })); };"
]

// Estado del juego
const gameState = ref('waiting') // 'waiting', 'playing', 'finished'
const currentText = ref('')
const textChars = ref([])
const typedText = ref('')
const startTime = ref(null)
const timeLeft = ref(60)
const testDuration = 60
const correctChars = ref(0)
const totalChars = ref(0)

// Estadísticas en tiempo real
const wpm = computed(() => {
  if (!startTime.value || gameState.value !== 'playing') return 0
  const timeElapsed = (Date.now() - startTime.value) / 1000 / 60
  const wordsTyped = correctChars.value / 5 // 5 chars = 1 word average
  return Math.round(wordsTyped / timeElapsed) || 0
})

const accuracy = computed(() => {
  if (totalChars.value === 0) return 100
  return Math.round((correctChars.value / totalChars.value) * 100)
})

const finalWpm = ref(0)
const finalAccuracy = ref(0)

let timer = null

const selectRandomText = () => {
  const randomIndex = Math.floor(Math.random() * testTexts.length)
  currentText.value = testTexts[randomIndex]
  textChars.value = currentText.value.split('')
}

const startTest = () => {
  gameState.value = 'playing'
  startTime.value = Date.now()
  timeLeft.value = testDuration
  typedText.value = ''
  correctChars.value = 0
  totalChars.value = 0
  
  // Focus en el input
  typingInput.value?.focus()
  
  // Iniciar timer
  timer = setInterval(() => {
    timeLeft.value--
    if (timeLeft.value <= 0) {
      finishTest()
    }
  }, 1000)
}

const finishTest = () => {
  gameState.value = 'finished'
  clearInterval(timer)
  
  // Calcular estadísticas finales
  const timeElapsed = testDuration
  finalWpm.value = Math.round((correctChars.value / 5) / (timeElapsed / 60))
  finalAccuracy.value = accuracy.value
}

const resetTest = () => {
  gameState.value = 'waiting'
  typedText.value = ''
  timeLeft.value = testDuration
  correctChars.value = 0
  totalChars.value = 0
  selectRandomText()
}

const handleInput = () => {
  if (gameState.value !== 'playing') return
  
  // Contar caracteres correctos
  let correct = 0
  for (let i = 0; i < typedText.value.length; i++) {
    if (i < currentText.value.length && typedText.value[i] === currentText.value[i]) {
      correct++
    }
  }
  
  correctChars.value = correct
  totalChars.value = typedText.value.length
  
  // Terminar si se completa el texto
  if (typedText.value.length >= currentText.value.length) {
    finishTest()
  }
}

const handleKeydown = (event) => {
  if (event.key === 'Escape') {
    closeTest()
  }
}

const closeTest = () => {
  if (timer) {
    clearInterval(timer)
  }
  emit('close')
}

const getPerformanceMessage = () => {
  const wpm = finalWpm.value
  if (wpm >= 80) return "🚀 Lightning fast! You're a coding machine!"
  if (wpm >= 60) return "⚡ Excellent! Your fingers are flying!"
  if (wpm >= 40) return "👍 Good job! Keep practicing!"
  if (wpm >= 20) return "📈 Nice start! Practice makes perfect!"
  return "🐢 Take your time, accuracy is more important than speed!"
}

onMounted(() => {
  testContainer.value?.focus()
  selectRandomText()
})

onUnmounted(() => {
  if (timer) {
    clearInterval(timer)
  }
})
</script>

<style scoped>
.typing-test-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: linear-gradient(135deg, var(--bg-primary) 0%, var(--bg-secondary) 100%);
  z-index: 9999;
  outline: none;
  overflow-y: auto;
  padding: 2rem;
  box-sizing: border-box;
  font-family: var(--font-mono);
}

.typing-test-header {
  text-align: center;
  margin-bottom: 2rem;
}

.typing-test-header h2 {
  color: var(--accent-success);
  font-size: 2.5rem;
  margin-bottom: 1rem;
  text-shadow: var(--text-glow-success);
}

.stats {
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin-bottom: 1rem;
}

.stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 1rem;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 8px;
  min-width: 80px;
}

.stat .label {
  color: var(--text-muted);
  font-size: 0.8rem;
  margin-bottom: 0.5rem;
}

.stat .value {
  color: var(--accent-primary);
  font-size: 1.5rem;
  font-weight: bold;
}

.typing-area {
  max-width: 800px;
  margin: 0 auto 2rem;
  background: var(--bg-card);
  border: 2px solid var(--border-subtle);
  border-radius: 12px;
  padding: 2rem;
}

.text-to-type {
  font-size: 1.2rem;
  line-height: 1.8;
  margin-bottom: 2rem;
  padding: 1rem;
  background: var(--terminal-bg);
  border-radius: 8px;
  border: 1px solid var(--border-accent);
}

.text-to-type span.correct {
  background: rgba(16, 185, 129, 0.3);
  color: var(--green-light);
}

.text-to-type span.incorrect {
  background: rgba(239, 68, 68, 0.3);
  color: var(--red-light);
}

.text-to-type span.current {
  background: var(--accent-primary);
  color: white;
  animation: blink 1s infinite;
}

.text-to-type span.untyped {
  color: var(--text-muted);
}

.typing-input {
  width: 100%;
  padding: 1rem;
  background: var(--terminal-bg);
  border: 2px solid var(--border-subtle);
  border-radius: 8px;
  color: var(--text-primary);
  font-family: var(--font-mono);
  font-size: 1.1rem;
  outline: none;
  transition: border-color 0.3s ease;
}

.typing-input:focus {
  border-color: var(--accent-primary);
  box-shadow: 0 0 0 3px rgba(236, 72, 153, 0.1);
}

.game-controls {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 2rem;
}

.start-btn, .reset-btn, .close-btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 8px;
  font-family: var(--font-mono);
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.start-btn {
  background: var(--accent-success);
  color: white;
}

.reset-btn {
  background: var(--accent-primary);
  color: white;
}

.close-btn {
  background: var(--bg-secondary);
  color: var(--text-muted);
  border: 1px solid var(--border-subtle);
}

.start-btn:hover, .reset-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.close-btn:hover {
  background: var(--bg-tertiary);
  color: var(--text-primary);
}

.results {
  max-width: 600px;
  margin: 0 auto;
  text-align: center;
  background: var(--bg-card);
  border: 2px solid var(--border-success);
  border-radius: 12px;
  padding: 2rem;
}

.results h3 {
  color: var(--accent-success);
  font-size: 2rem;
  margin-bottom: 1.5rem;
}

.final-stats {
  display: flex;
  justify-content: space-around;
  margin-bottom: 2rem;
}

.final-stat {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.final-stat .big-number {
  color: var(--accent-primary);
  font-size: 3rem;
  font-weight: bold;
  line-height: 1;
}

.final-stat .label {
  color: var(--text-muted);
  font-size: 0.9rem;
  margin-top: 0.5rem;
}

.performance-message {
  background: var(--bg-success-subtle);
  border: 1px solid var(--border-success);
  border-radius: 8px;
  padding: 1rem;
  color: var(--accent-success);
  font-size: 1.1rem;
  font-weight: bold;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0.3; }
}

@media (max-width: 768px) {
  .typing-test-container {
    padding: 1rem;
  }
  
  .typing-test-header h2 {
    font-size: 2rem;
  }
  
  .stats {
    flex-direction: column;
    align-items: center;
    gap: 1rem;
  }
  
  .text-to-type {
    font-size: 1rem;
  }
  
  .final-stats {
    flex-direction: column;
    gap: 1rem;
  }
  
  .final-stat .big-number {
    font-size: 2rem;
  }
}
</style>
