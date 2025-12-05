<template>
  <div :class="['bash-container', { 'modal-style': isModal }]">
    <div class="terminal-container">
      <div class="terminal-header">
        <div class="terminal-buttons">
          <span class="terminal-button close"></span>
          <span class="terminal-button minimize"></span>
          <span class="terminal-button maximize"></span>
        </div>
        <div class="terminal-title">{{ title || 'bash' }}</div>
      </div>
      <div class="terminal-body">
        <div class="terminal-line">
          <span class="terminal-prompt">alejandrodlsp@portfolio:~$</span>
          <span class="terminal-command">cd {{ project.slug }}</span>
        </div>
        <div class="terminal-line">
          <span class="terminal-prompt">alejandrodlsp@portfolio:~/{{ project.slug }}$</span>
          <span class="terminal-command">cat README.txt</span>
        </div>
        <div class="terminal-output readme-content">
          {{ project.description }}
        </div>
        <div v-if="showExtended" class="terminal-line">
          <span class="terminal-prompt">alejandrodlsp@portfolio:~/{{ project.slug }}$</span>
          <span class="terminal-command">cat package.json</span>
        </div>
        <div v-if="showExtended" class="terminal-output">
          {{ project.terminalOutput }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  project: {
    type: Object,
    required: true
  },
  title: {
    type: String,
    default: 'bash'
  },
  showExtended: {
    type: Boolean,
    default: false
  },
  isModal: {
    type: Boolean,
    default: false
  }
})
</script>

<style scoped>
.bash-container {
  background: var(--bg-terminal);
  padding: 1.5rem;
  border-radius: 16px;
  margin: -1px -1px 0 -1px;
  position: relative;
}

.bash-container::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(45deg, var(--purple-light), var(--pink-light), var(--cyan-light), var(--green-light));
  border-radius: 16px;
  padding: 2px;
  mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  mask-composite: exclude;
  opacity: 0.6;
  z-index: -1;
}

.terminal-container {
  background: var(--terminal-bg);
  border-radius: 12px;
  box-shadow: var(--shadow-terminal);
  overflow: hidden;
}

.terminal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.75rem 1.25rem;
  background: var(--terminal-header);
  border-bottom: 1px solid var(--terminal-border);
}

.terminal-buttons {
  display: flex;
  gap: 0.75rem;
}

.terminal-button {
  width: 14px;
  height: 14px;
  border-radius: 50%;
  box-shadow: var(--shadow-button);
}

.terminal-button.close {
  background: var(--red-light);
  box-shadow: 0 1px 2px rgba(255, 85, 85, 0.3);
}

.terminal-button.minimize {
  background: var(--yellow-light);
  box-shadow: 0 1px 2px rgba(241, 250, 140, 0.3);
}

.terminal-button.maximize {
  background: var(--green-light);
  box-shadow: 0 1px 2px rgba(80, 250, 123, 0.3);
}

.terminal-title {
  color: var(--terminal-text);
  font-size: 0.85rem;
  font-weight: 500;
  text-shadow: var(--text-shadow-subtle);
}

.terminal-body {
  padding: 1.5rem;
  font-family: 'Fira Code', monospace;
  font-size: 0.9rem;
  line-height: 1.6;
  background: var(--terminal-bg);
  min-height: 140px;
}

.terminal-line {
  margin-bottom: 0.75rem;
}

.terminal-prompt {
  color: var(--green-light);
  margin-right: 0.75rem;
  font-weight: 500;
  text-shadow: var(--text-glow-success);
}

.terminal-command {
  color: var(--terminal-text);
  font-weight: 400;
}

.terminal-output {
  color: var(--purple-light);
  margin-top: 0.75rem;
  margin-left: 1.5rem;
  font-size: 0.85rem;
  opacity: 0.9;
  text-shadow: var(--text-glow-purple);
  margin-bottom: 1rem;
}

.readme-content {
  color: var(--yellow-light);
  margin-left: 1.5rem;
  font-style: italic;
  border-left: 3px solid var(--pink-light);
  padding-left: 1.5rem;
  text-shadow: var(--text-glow-yellow);
}

/* Estilos para modal */
.bash-container.modal-style {
  padding: 2rem;
  margin-bottom: 2.5rem;
}

.bash-container.modal-style .terminal-title {
  font-size: 1rem;
}

.bash-container.modal-style .terminal-body {
  padding: 2rem;
  font-size: 1rem;
  line-height: 1.8;
  min-height: 250px;
}

.bash-container.modal-style .terminal-line {
  margin-bottom: 1rem;
}

.bash-container.modal-style .terminal-output {
  margin-left: 2rem;
  margin-bottom: 1.5rem;
}

.bash-container.modal-style .readme-content {
  margin-left: 2rem;
}

/* Responsive */
@media (max-width: 768px) {
  .bash-container {
    padding: 1rem;
  }
  
  .terminal-body {
    padding: 1rem;
    font-size: 0.8rem;
    min-height: 120px;
  }
  
  .terminal-output {
    font-size: 0.75rem;
  }
}

@media (max-width: 480px) {
  .bash-container {
    padding: 0.75rem;
  }
  
  .terminal-body {
    padding: 0.75rem;
    font-size: 0.75rem;
    min-height: 100px;
  }
  
  .terminal-output {
    font-size: 0.7rem;
    margin-left: 1rem;
  }
  
  .terminal-prompt {
    margin-right: 0.5rem;
  }
}
</style>
