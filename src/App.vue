<script setup>
import { ref } from 'vue'
import HeaderSection from './components/HeaderSection.vue'
import AboutSection from './components/AboutSection.vue'
import ExperienceSection from './components/ExperienceSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'
import FooterSection from './components/FooterSection.vue'
import TerminalView from './components/TerminalView.vue'
import ThemeSelector from './components/ThemeSelector.vue'

const currentView = ref('portfolio') // 'portfolio' or 'terminal'

const goToTerminal = () => {
  currentView.value = 'terminal'
}

const goToPortfolio = () => {
  currentView.value = 'portfolio'
}
</script>

<template>
  <div class="app">
    <!-- Theme Selector -->
    <ThemeSelector />
    
    <!-- Floating Terminal Access Button -->
    <div v-if="currentView === 'portfolio'" class="floating-terminal-btn">
      <button @click="goToTerminal" class="floating-btn" title="Open Interactive Terminal">
        <span class="terminal-icon">$</span>
      </button>
    </div>

    <!-- Back Arrow for Terminal View (Outside transitions) -->
    <button 
      v-if="currentView === 'terminal'" 
      @click="goToPortfolio" 
      class="back-arrow" 
      title="Back to Portfolio"
    >
      <span>←</span>
    </button>

    <!-- Main Content with Transitions -->
    <transition name="view-transition" mode="out-in">
      <!-- Portfolio View -->
      <div v-if="currentView === 'portfolio'" key="portfolio" class="portfolio">
        <div class="container">
          <HeaderSection />
          <AboutSection />
          <ExperienceSection />
          <ProjectsSection />
          
          <FooterSection />
        </div>
      </div>

      <!-- Terminal View -->
      <TerminalView 
        v-else-if="currentView === 'terminal'" 
        key="terminal"
        @go-home="goToPortfolio"
      />
    </transition>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  position: relative;
}

.portfolio {
  min-height: 100vh;
}

/* Floating Terminal Button */
.floating-terminal-btn {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  z-index: 100;
}

/* Back Arrow (Outside transitions to avoid animation issues) */
.back-arrow {
  position: fixed;
  top: 2rem;
  left: 2rem;
  z-index: 100;
  background: rgba(16, 185, 129, 0.1);
  border: 1px solid rgba(16, 185, 129, 0.2);
  border-radius: 12px;
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-success);
  font-size: 1.2rem;
  cursor: pointer;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
  opacity: 0.7;
}

.back-arrow:hover {
  opacity: 1;
  background: rgba(16, 185, 129, 0.15);
  border-color: rgba(16, 185, 129, 0.4);
  transform: translateX(-3px) scale(1.05);
  box-shadow: 0 8px 25px rgba(16, 185, 129, 0.2);
}

.back-arrow span {
  transition: transform 0.3s ease;
}

.back-arrow:hover span {
  transform: translateX(-2px);
}

.floating-btn {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent-success), var(--accent-tertiary));
  border: none;
  color: var(--bg-primary);
  font-family: var(--font-mono);
  font-size: 1.5rem;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 
    0 8px 25px rgba(16, 185, 129, 0.3),
    0 0 0 0 rgba(16, 185, 129, 0.5);
  transition: all 0.3s ease;
  animation: pulse 2s infinite;
}

.floating-btn:hover {
  transform: translateY(-3px) scale(1.1);
  box-shadow: 
    0 15px 35px rgba(16, 185, 129, 0.4),
    0 0 0 10px rgba(16, 185, 129, 0.1);
  animation: none;
}

.terminal-icon {
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
}

@keyframes pulse {
  0% {
    box-shadow: 
      0 8px 25px rgba(16, 185, 129, 0.3),
      0 0 0 0 rgba(16, 185, 129, 0.5);
  }
  70% {
    box-shadow: 
      0 8px 25px rgba(16, 185, 129, 0.3),
      0 0 0 15px rgba(16, 185, 129, 0);
  }
  100% {
    box-shadow: 
      0 8px 25px rgba(16, 185, 129, 0.3),
      0 0 0 0 rgba(16, 185, 129, 0);
  }
}

.feature-tag {
  background: var(--bg-card);
  color: var(--accent-tertiary);
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-family: var(--font-mono);
  font-size: 0.9rem;
  border: 1px solid var(--border-subtle);
  transition: all 0.3s ease;
}

.feature-tag:hover {
  background: var(--bg-card-hover);
  border-color: var(--border-hover);
  transform: translateY(-2px);
}

.terminal-button-main {
  background: linear-gradient(135deg, var(--bg-card), var(--bg-tertiary));
  border: 1px solid var(--border-subtle);
  border-radius: 16px;
  padding: 2rem 3rem;
  color: var(--text-secondary);
  font-family: var(--font-mono);
  font-size: 1.1rem;
  cursor: pointer;
  transition: all 0.4s ease;
  display: inline-flex;
  align-items: center;
  gap: 1.5rem;
  position: relative;
  overflow: hidden;
}

.terminal-button-main::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, var(--accent-success), var(--accent-tertiary), var(--accent-primary));
  transform: scaleX(0);
  transition: transform 0.4s ease;
}

.terminal-button-main:hover {
  background: linear-gradient(135deg, var(--bg-card-hover), var(--bg-secondary));
  border-color: var(--border-hover);
  color: var(--accent-tertiary);
  transform: translateY(-6px);
  box-shadow: 
    var(--shadow-card),
    var(--shadow-purple);
}

.terminal-button-main:hover::before {
  transform: scaleX(1);
}

.terminal-button-main .prompt {
  color: var(--accent-success);
  font-weight: 700;
  text-shadow: var(--text-glow-success);
}

.terminal-button-main .icon {
  font-size: 1.3rem;
  transition: transform 0.3s ease;
}

.terminal-button-main:hover .icon {
  transform: scale(1.2) rotate(10deg);
}

/* View Transitions */
.view-transition-enter-active,
.view-transition-leave-active {
  transition: all 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}

.view-transition-enter-from {
  opacity: 0;
  transform: translateX(50px) scale(0.95);
}

.view-transition-leave-to {
  opacity: 0;
  transform: translateX(-50px) scale(0.95);
}

.view-transition-enter-to,
.view-transition-leave-from {
  opacity: 1;
  transform: translateX(0) scale(1);
}

/* Responsive Design */
@media (max-width: 768px) {
  .floating-btn {
    width: 50px;
    height: 50px;
    font-size: 1.2rem;
    bottom: 1.5rem;
    right: 1.5rem;
  }

  .back-arrow {
    top: 1rem;
    left: 1rem;
    width: 40px;
    height: 40px;
    font-size: 1rem;
  }

  .promo-title {
    font-size: 2rem;
    flex-direction: column;
    gap: 0.5rem;
  }

  .promo-description {
    font-size: 1rem;
  }

  .terminal-button-main {
    padding: 1.5rem 2rem;
    font-size: 1rem;
  }

  .promo-features {
    gap: 0.5rem;
  }

  .feature-tag {
    font-size: 0.8rem;
    padding: 0.4rem 0.8rem;
  }
}
</style>
