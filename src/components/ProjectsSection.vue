<template>
  <section class="section">
    <h2 class="section-title">
      <span class="terminal-symbol">//</span> projects.showcase
    </h2>
    <div class="projects-grid">
      <div 
        v-for="project in projects" 
        :key="project.id" 
        class="project-card"
        @click="openProjectModal(project)"
      >
        <ProjectBash :project="project" />
        <div class="card-content">
          <div class="card-header">
            <h3 class="project-name">{{ project.name }}</h3>
          </div>
          <p class="project-description">{{ project.description }}</p>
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
      </div>
    </div>

    <!-- Project Modal -->
    <ProjectModal 
      :show="showModal" 
      :project="selectedProject"
      @close="closeModal"
    />
  </section>
</template>

<script setup>
import { ref } from 'vue'
import ProjectModal from './ProjectModal.vue'
import ProjectBash from './ProjectBash.vue'
import projectsData from '../data/projects.json'

const showModal = ref(false)
const selectedProject = ref({})

// Transform projects data to match the expected format
const projects = ref(projectsData.map(project => ({
  id: project.id,
  name: project.fullName,
  slug: project.name,
  description: project.description,
  terminalOutput: project.terminalOutput,
  tags: project.tags,
  features: project.features,
  links: project.links
})))

const openProjectModal = (project) => {
  selectedProject.value = project
  showModal.value = true
}

const closeModal = () => {
  showModal.value = false
  selectedProject.value = {}
}
</script>

<style scoped>
.section {
  margin-bottom: 5rem;
}

.section-title {
  font-size: 1.8rem;
  color: var(--text-primary);
  margin-bottom: 3rem;
  display: flex;
  align-items: center;
  gap: 1rem;
}

.terminal-symbol {
  color: var(--accent-success);
  opacity: 0.7;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(500px, 1fr));
  gap: 2.5rem;
}

.project-card {
  background: var(--bg-success-subtle);
  border: 1px solid var(--border-success);
  border-radius: 8px;
  transition: all 0.3s ease;
  cursor: pointer;
  position: relative;
  overflow: hidden;
}

.project-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, var(--accent-success), var(--accent-tertiary));
  transform: scaleX(0);
  transition: transform 0.3s ease;
}

.project-card:hover {
  background: var(--bg-success-hover);
  border-color: var(--border-success-hover);
  transform: translateY(-6px);
  box-shadow: 
    var(--shadow-card),
    var(--shadow-purple);
}

.project-card:hover::before {
  transform: scaleX(1);
}

.card-content {
  padding: 2rem;
}

.card-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 1rem;
}

.project-name {
  color: var(--accent-success);
  font-size: 1.2rem;
  font-weight: 600;
  margin: 0;
}

.project-description {
  color: var(--text-muted);
  margin-bottom: 1.5rem;
  line-height: 1.5;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1rem;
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

.project-card:hover .view-details {
  opacity: 1;
  color: var(--accent-primary);
}

@media (max-width: 1200px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .section {
    margin-bottom: 3rem;
  }
  
  .projects-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  
  .card-content {
    padding: 1.5rem;
  }
}

@media (max-width: 480px) {
  .card-content {
    padding: 1rem;
  }
  
  .project-name {
    font-size: 1.1rem;
  }
}
</style>
