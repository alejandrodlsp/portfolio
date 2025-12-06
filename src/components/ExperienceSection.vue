<template>
  <section class="section">
    <h2 class="section-title">
      <span class="terminal-symbol">//</span> experience.history
    </h2>
    <div class="experience-list">
      <div 
        v-for="job in displayedExperience" 
        :key="job.company" 
        class="experience-card"
      >
        <div class="job-header">
          <h3 class="company">{{ job.company }}</h3>
          <span class="period">{{ job.period }}</span>
        </div>
        <h4 class="position">{{ job.position }}</h4>
        <p class="job-description">{{ job.description }}</p>
      </div>
    </div>
    
    <div v-if="hasMoreExperience" class="show-more-container">
      <button @click="toggleShowMore" class="show-more-link">
        {{ showAll ? 'show less' : 'show more' }}
        <span class="arrow" :class="{ 'rotated': showAll }">→</span>
      </button>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'
import experienceData from '../data/experience.json'

const showAll = ref(false)
const maxInitialItems = 3

const experience = ref(experienceData)

const displayedExperience = computed(() => {
  return showAll.value ? experience.value : experience.value.slice(0, maxInitialItems)
})

const hasMoreExperience = computed(() => {
  return experience.value.length > maxInitialItems
})

const toggleShowMore = () => {
  showAll.value = !showAll.value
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

.experience-list {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.experience-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 8px;
  padding: 2rem;
  transition: all 0.3s ease;
}

.experience-card:hover {
  background: var(--bg-card-hover);
  border-color: var(--border-hover);
  transform: translateY(-2px);
}

.job-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 0.5rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.company {
  color: var(--accent-primary);
  font-size: 1.2rem;
  font-weight: 600;
}

.period {
  color: var(--accent-tertiary);
  font-size: 0.9rem;
  opacity: 0.8;
}

.position {
  color: var(--text-primary);
  font-size: 1rem;
  font-weight: 500;
  margin-bottom: 0.5rem;
}

.job-description {
  color: var(--text-muted);
  opacity: 0.9;
}

.show-more-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 2rem;
}

.show-more-link {
  background: none;
  border: none;
  color: var(--accent-tertiary);
  font-size: 0.85rem;
  cursor: pointer;
  transition: var(--transition-smooth);
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem;
  opacity: 0.8;
}

.show-more-link:hover {
  color: var(--accent-primary);
  opacity: 1;
}

.show-more-link .arrow {
  transition: transform 0.3s ease;
  transform: rotate(90deg);
  font-size: 0.8rem;
}

.show-more-link .arrow.rotated {
  transform: rotate(-90deg);
}

@media (max-width: 768px) {
  .section {
    margin-bottom: 3rem;
  }
  
  .job-header {
    flex-direction: column;
    gap: 0.5rem;
  }
  
  .show-more-link {
    font-size: 0.8rem;
  }
}
</style>
