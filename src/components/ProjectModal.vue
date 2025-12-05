<template>
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="show" class="modal-overlay" @click="closeModal">
        <div class="modal-container" @click.stop>
          <div class="modal-header">
            <div class="modal-title">
              <span class="modal-icon">📁</span>
              <h2>{{ project.name }}</h2>
            </div>
            <button class="close-button" @click="closeModal" aria-label="Cerrar modal">
              <span>✕</span>
            </button>
          </div>
          
          <div class="modal-body">
            <ProjectBash 
              :project="project" 
              :title="`bash - ${project.slug}`"
              :show-extended="true"
              :is-modal="true"
              class="modal-style"
            />
            
            <div class="project-details">
              <div class="project-features">
                <h3>Key Features:</h3>
                <ul>
                  <li v-for="feature in project.features" :key="feature">
                    <span class="feature-bullet">></span> {{ feature }}
                  </li>
                </ul>
              </div>
              
              <div class="project-tech">
                <h3>Technologies:</h3>
                <div class="tags">
                  <span 
                    v-for="tag in project.tags" 
                    :key="tag" 
                    class="tag"
                  >
                    {{ tag }}
                  </span>
                </div>
              </div>
              
              <div class="project-links" v-if="project.links">
                <span v-if="project.links.demo">
                  <a :href="project.links.demo" target="_blank" class="project-link">
                    <span class="link-icon">🔗</span> Live Demo
                  </a>
                </span>
                <span v-if="project.links.repo">
                  <a :href="project.links.repo" target="_blank" class="project-link">
                    <span class="link-icon">📂</span> GitHub Repo
                  </a>
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import ProjectBash from './ProjectBash.vue'

const props = defineProps({
  show: {
    type: Boolean,
    default: false
  },
  project: {
    type: Object,
    default: () => ({
      name: '',
      description: '',
      tags: [],
      features: [],
      links: {}
    })
  }
})

const emit = defineEmits(['close'])

const closeModal = () => {
  emit('close')
}

// Close modal on Escape key
const handleKeydown = (event) => {
  if (event.key === 'Escape') {
    closeModal()
  }
}

// Add/remove event listener when modal shows/hides
watch(() => props.show, (newValue) => {
  if (newValue) {
    document.addEventListener('keydown', handleKeydown)
    document.body.style.overflow = 'hidden'
  } else {
    document.removeEventListener('keydown', handleKeydown)
    document.body.style.overflow = ''
  }
})

// Cleanup on unmount
onUnmounted(() => {
  document.removeEventListener('keydown', handleKeydown)
  document.body.style.overflow = ''
})
</script>

<script>
import { watch, onUnmounted } from 'vue'
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: var(--bg-modal);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 2rem;
}

.modal-container {
  background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-tertiary) 100%);
  border: 1px solid var(--border-hover);
  border-radius: 12px;
  max-width: 800px;
  width: 100%;
  max-height: 90vh;
  overflow: hidden;
  box-shadow: var(--shadow-modal);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 2rem;
  border-bottom: 1px solid var(--border-subtle);
}

.modal-title {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.modal-icon {
  font-size: 1.5rem;
}

.modal-title h2 {
  color: var(--accent-success);
  font-size: 1.5rem;
  font-weight: 600;
  margin: 0;
}

.close-button {
  background: none;
  border: none;
  color: var(--text-muted);
  font-size: 1.5rem;
  cursor: pointer;
  padding: 0.5rem;
  border-radius: 4px;
  transition: all 0.3s ease;
}

.close-button:hover {
  color: var(--accent-primary);
  background: var(--bg-primary-hover);
}

.modal-body {
  padding: 2rem;
  overflow-y: auto;
  max-height: calc(90vh - 140px);
}

.modal-style {
  margin-bottom: 0;
}

.project-details > * {
  margin-bottom: 2rem;
}

.project-description {
  font-size: 1.1rem;
  color: var(--text-muted);
  line-height: 1.6;
}

.project-features h3,
.project-tech h3 {
  color: var(--text-primary);
  font-size: 1.1rem;
  margin-bottom: 1rem;
}

.project-features ul {
  list-style: none;
  padding: 0;
}

.project-features li {
  color: var(--text-muted);
  margin-bottom: 0.5rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.feature-bullet {
  color: var(--accent-success);
  font-weight: bold;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tag {
  background: var(--bg-card);
  color: var(--purple-light);
  padding: 0.25rem 0.75rem;
  border-radius: 4px;
  font-size: 0.8rem;
  font-weight: 500;
  border: 1px solid var(--border-accent);
}

.project-links {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.project-link {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: var(--accent-tertiary);
  text-decoration: none;
  padding: 0.75rem 1.5rem;
  border: 1px solid var(--border-subtle);
  border-radius: 6px;
  transition: all 0.3s ease;
  font-size: 0.9rem;
}

.project-link:hover {
  color: var(--accent-primary);
  border-color: var(--border-hover);
  background: var(--bg-primary-subtle);
  transform: translateY(-2px);
}

.link-icon {
  font-size: 0.9rem;
}

/* Modal Transitions */
.modal-enter-active,
.modal-leave-active {
  transition: all 0.3s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-from .modal-container,
.modal-leave-to .modal-container {
  transform: scale(0.9) translateY(-20px);
}

/* Responsive */
@media (max-width: 768px) {
  .modal-overlay {
    padding: 1rem;
  }
  
  .modal-header {
    padding: 1.5rem;
  }
  
  .modal-body {
    padding: 1.5rem;
  }
  
  .project-links {
    flex-direction: column;
  }
  
  .project-link {
    justify-content: center;
  }
}
</style>
