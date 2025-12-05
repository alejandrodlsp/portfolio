<template>
  <div class="matrix-container" @click="stopMatrix" @keydown="stopMatrix" tabindex="0" ref="matrixContainer">
    <canvas ref="canvas" class="matrix-canvas"></canvas>
    <div class="matrix-overlay">
      <div class="matrix-text">
        <h2>MATRIX MODE ACTIVATED</h2>
        <p>Press any key or click to exit</p>
        <div class="matrix-stats">
          <span>DECODING REALITY...</span>
          <span class="blinking">█</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const canvas = ref(null)
const matrixContainer = ref(null)
const emit = defineEmits(['close'])

let animationId = null
let ctx = null
let drops = []

const matrixChars = 'アイウエオカキクケコサシスセソタチツテトナニヌネノハヒフヘホマミムメモヤユヨラリルレロワヲンABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789@#$%^&*(){}[]=+-_|\\:;<>?,./~`'
const fontSize = 16
let columns = 0

const resizeCanvas = () => {
  const canvasEl = canvas.value
  canvasEl.width = window.innerWidth
  canvasEl.height = window.innerHeight
  columns = canvasEl.width / fontSize
  
  // Reinicializar drops
  drops.length = 0
  for (let i = 0; i < columns; i++) {
    drops[i] = Math.random() * -100
  }
}

const drawMatrix = () => {
  ctx.fillStyle = 'rgba(0, 0, 0, 0.04)'
  ctx.fillRect(0, 0, canvas.value.width, canvas.value.height)
  
  ctx.fillStyle = '#0F0'
  ctx.font = fontSize + 'px monospace'
  
  for (let i = 0; i < drops.length; i++) {
    // Caracter aleatorio
    const text = matrixChars[Math.floor(Math.random() * matrixChars.length)]
    
    // Dibujar caracter
    ctx.fillText(text, i * fontSize, drops[i] * fontSize)
    
    // Reset drop cuando llega al final o aleatoriamente
    if (drops[i] * fontSize > canvas.value.height && Math.random() > 0.975) {
      drops[i] = 0
    }
    
    drops[i]++
  }
  
  animationId = requestAnimationFrame(drawMatrix)
}

const stopMatrix = () => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
  emit('close')
}

onMounted(() => {
  matrixContainer.value?.focus()

  const canvasEl = canvas.value
  ctx = canvasEl.getContext('2d')
  
  resizeCanvas()
  window.addEventListener('resize', resizeCanvas)
  
  drawMatrix()
})

onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
  window.removeEventListener('resize', resizeCanvas)
})
</script>

<style scoped>
.matrix-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: #000;
  z-index: 9999;
  cursor: pointer;
  outline: none;
}

.matrix-canvas {
  width: 100%;
  height: 100%;
  background: #000;
}

.matrix-overlay {
  position: absolute;
  top: 50px;
  left: 50%;
  transform: translateX(-50%);
  text-align: center;
  color: #0F0;
  font-family: var(--font-mono);
  pointer-events: none;
  text-shadow: 0 0 10px #0F0;
}

.matrix-text h2 {
  font-size: 2rem;
  margin-bottom: 1rem;
  letter-spacing: 2px;
  animation: glow 2s infinite alternate;
}

.matrix-text p {
  font-size: 1rem;
  opacity: 0.8;
  margin-bottom: 2rem;
}

.matrix-stats {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  font-size: 0.9rem;
}

.blinking {
  animation: blink 1s infinite;
}

@keyframes glow {
  from {
    text-shadow: 0 0 10px #0F0, 0 0 20px #0F0;
  }
  to {
    text-shadow: 0 0 20px #0F0, 0 0 30px #0F0, 0 0 40px #0F0;
  }
}

@keyframes blink {
  0%, 50% {
    opacity: 1;
  }
  51%, 100% {
    opacity: 0;
  }
}

@media (max-width: 768px) {
  .matrix-text h2 {
    font-size: 1.5rem;
  }
  
  .matrix-text p {
    font-size: 0.9rem;
  }
}
</style>
