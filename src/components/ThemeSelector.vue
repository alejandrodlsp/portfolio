<template>
  <div class="theme-selector" :class="{ expanded: isExpanded }" @mouseenter="expand" @mouseleave="collapse">
    <!-- Flecha que aparece cuando está colapsado, dentro del contenedor -->
    <div class="collapse-arrow" v-if="!isExpanded">
      <span class="arrow-icon">▶</span>
    </div>
    
    <!-- Indicator que siempre se ve afuera -->
    <div class="theme-indicator">
      <div class="indicator-dots">
        <div class="dot" v-for="n in 4" :key="n"></div>
      </div>
    </div>
    
    <!-- Botones de tema que se muestran al expandir -->
    <div class="theme-buttons">
      <div 
        v-for="theme in themes" 
        :key="theme.name"
        class="theme-button"
        :class="{ active: currentTheme === theme.name }"
        @click="changeTheme(theme.name)"
        :title="theme.title"
        :style="{ background: theme.preview }"
      ></div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const currentTheme = ref('dracula')
const isExpanded = ref(false)

const themes = [
  {
    name: 'dracula',
    title: 'Dracula Theme',
    preview: 'linear-gradient(135deg, #bd93f9 0%, #ff79c6 50%, #50fa7b 100%)'
  },
  {
    name: 'cyberpunk',
    title: 'Cyberpunk Theme',
    preview: 'linear-gradient(135deg, #ff006e 0%, #ffbe0b 50%, #00f5ff 100%)'
  },
  {
    name: 'ocean',
    title: 'Ocean Theme',
    preview: 'linear-gradient(135deg, #4facfe 0%, #00f2fe 50%, #43e97b 100%)'
  },
  {
    name: 'sunset',
    title: 'Sunset Theme',
    preview: 'linear-gradient(135deg, #ff7b94 0%, #ffab76 50%, #ffeaa7 100%)'
  }
]

const expand = () => {
  isExpanded.value = true
}

const collapse = () => {
  isExpanded.value = false
}

const changeTheme = (themeName) => {
  currentTheme.value = themeName
  document.documentElement.className = themeName
  localStorage.setItem('theme', themeName)
}

onMounted(() => {
  const savedTheme = localStorage.getItem('theme') || 'dracula'
  currentTheme.value = savedTheme
  document.documentElement.className = savedTheme
})
</script>

<style scoped>
.theme-selector {
  position: fixed;
  left: -80px; /* Más pequeño y oculto */
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  background: rgba(0, 0, 0, 0.7); /* Menos opaco */
  backdrop-filter: blur(8px); /* Menos blur */
  border-radius: 0 8px 8px 0; /* Bordes más pequeños */
  border: 1px solid rgba(255, 255, 255, 0.05); /* Borde más sutil */
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.2); /* Sombra más sutil */
  z-index: 1000;
  transition: all 0.3s ease; /* Animación más rápida */
  overflow: hidden;
  width: 100px; /* Más angosto */
  padding: 12px 0; /* Menos padding */
}

.theme-selector.expanded {
  left: 0;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
}

.collapse-arrow {
  position: absolute;
  right: 4px; /* Más hacia afuera */
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  align-items: center;
  justify-content: center;
  width: 24px; /* Más grande */
  height: 24px; /* Más grande */
  z-index: 1001;
}

.arrow-icon {
  font-size: 16px; /* Más grande: de 12px a 16px */
  color: var(--accent-primary);
  opacity: 0.9; /* Un poco más visible */
  transition: all 0.3s ease;
  font-weight: bold;
  text-shadow: 0 0 6px rgba(255, 255, 255, 0.4); /* Más brillo */
}

.theme-selector:hover .arrow-icon {
  opacity: 1;
  color: var(--accent-secondary);
  text-shadow: 0 0 12px var(--accent-primary); /* Más brillo en hover */
  transform: translateX(3px); /* Más movimiento hacia afuera */
  font-size: 18px; /* Crece un poco en hover */
}

.theme-indicator {
  position: absolute;
  right: -16px; /* Indicador más pequeño */
  top: 50%;
  transform: translateY(-50%);
  width: 16px; /* Más pequeño */
  height: 40px; /* Más pequeño */
  background: rgba(0, 0, 0, 0.8);
  backdrop-filter: blur(8px);
  border-radius: 0 8px 8px 0;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-left: none;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.2s ease; /* Más rápido */
}

.theme-selector:hover .theme-indicator {
  background: rgba(255, 255, 255, 0.05); /* Menos cambio */
  transform: translateY(-50%) translateX(1px); /* Movimiento más sutil */
}

.indicator-dots {
  display: flex;
  flex-direction: column;
  gap: 2px; /* Menos espacio */
  align-items: center;
}

.dot {
  width: 3px; /* Más pequeños */
  height: 3px;
  border-radius: 50%;
  background: linear-gradient(45deg, var(--accent-primary), var(--accent-secondary));
  opacity: 0.5; /* Menos visible */
  transition: all 0.2s ease;
}

.theme-selector:hover .dot {
  opacity: 0.8; /* Menos cambio */
  transform: scale(1.1); /* Menos crecimiento */
}

.theme-buttons {
  display: flex;
  flex-direction: column;
  gap: 8px; /* Menos espacio */
  padding: 0 16px; /* Menos padding */
  opacity: 0;
  transform: translateX(-10px); /* Menos movimiento */
  transition: all 0.3s ease;
}

.theme-selector.expanded .theme-buttons {
  opacity: 1;
  transform: translateX(0);
}

.theme-button {
  width: 20px; /* Más pequeños */
  height: 20px;
  border-radius: 4px; /* Bordes más pequeños */
  cursor: pointer;
  transition: all 0.2s ease; /* Más rápido */
  border: 1px solid transparent; /* Borde más sutil */
  position: relative;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2); /* Sombra más sutil */
}

.theme-button:hover {
  transform: scale(1.05); /* Menos crecimiento */
  box-shadow: 0 3px 10px rgba(255, 255, 255, 0.1); /* Menos brillo */
  border-color: rgba(255, 255, 255, 0.2);
}

.theme-button.active {
  border-color: rgba(255, 255, 255, 0.6); /* Menos visible */
  box-shadow: 0 0 8px rgba(255, 255, 255, 0.2); /* Menos brillo */
  transform: scale(1.02); /* Menos crecimiento */
}

.theme-button.active::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 4px; /* Más pequeño */
  height: 4px;
  background: white;
  border-radius: 50%;
  opacity: 0.8; /* Menos visible */
  animation: subtle-pulse 3s infinite; /* Más lento y sutil */
}

@keyframes subtle-pulse {
  0%, 100% {
    opacity: 0.8;
    transform: translate(-50%, -50%) scale(1);
  }
  50% {
    opacity: 0.6;
    transform: translate(-50%, -50%) scale(1.1); /* Menos movimiento */
  }
}

/* Animaciones más sutiles */
.theme-selector.expanded .theme-button:nth-child(1) {
  transition-delay: 0.05s; /* Más rápido */
}
.theme-selector.expanded .theme-button:nth-child(2) {
  transition-delay: 0.08s;
}
.theme-selector.expanded .theme-button:nth-child(3) {
  transition-delay: 0.11s;
}
.theme-selector.expanded .theme-button:nth-child(4) {
  transition-delay: 0.14s;
}

@media (max-width: 768px) {
  .theme-selector {
    left: -70px;
    width: 90px;
    padding: 10px 0;
  }
  
  .theme-indicator {
    right: -14px;
    width: 14px;
    height: 35px;
  }
  
  .dot {
    width: 2px;
    height: 2px;
  }
  
  .theme-buttons {
    gap: 6px;
    padding: 0 12px;
  }
  
  .theme-button {
    width: 18px;
    height: 18px;
  }
}

@media (max-width: 480px) {
  .theme-selector {
    left: -60px;
    width: 80px;
  }
  
  .theme-indicator {
    right: -12px;
    width: 12px;
    height: 30px;
  }
  
  .theme-buttons {
    padding: 0 10px;
    gap: 5px;
  }
  
  .theme-button {
    width: 16px;
    height: 16px;
  }
  
  .theme-button.active::after {
    width: 3px;
    height: 3px;
  }
}
</style>
