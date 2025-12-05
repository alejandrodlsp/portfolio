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

const showAll = ref(false)
const maxInitialItems = 3

const experience = ref([
    {
    company: 'Tirant lo Blanch',
    position: 'Senior Software Developer / Development Team Lead',
    period: 'Jun 2024 - Present',
    description: 'Leading development of a LegalTech platform using Ruby on Rails and Vue.js, integrating AI, automation, and high-quality content to optimize user experience and platform performance.'
    },
    {
    company: 'Advarra',
    position: 'Senior Software Consultant / Senior Full Stack Engineer',
    period: 'Sep 2023 - Feb 2025',
    description: 'Developed and maintained web applications with Ruby on Rails and Vue.js, delivering reliable back-end services and transforming Figma designs into functional front-end interfaces.'
    },
    {
    company: 'Avid Gaming',
    position: 'Senior Ruby Developer',
    period: 'Feb 2023 - Sep 2023',
    description: 'Built and maintained scalable backend systems and APIs for an e-gaming platform, ensuring high performance, security, and cross-team collaboration.'
    },
    {
    company: 'Advarra',
    position: 'Junior Software Engineer',
    period: 'Jan 2021 - Feb 2023',
    description: 'Worked on Ruby on Rails and Vue.js applications, contributing to full-stack development and supporting software maintenance and improvements.'
    },
    {
    company: 'Advarra',
    position: 'Automated Test Engineer Intern',
    period: 'Apr 2019 - Jul 2019',
    description: 'Created and maintained automated test frameworks using Robot Framework and Python, ensuring software quality and assisting in bug resolution.'
    }
])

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
  font-size: 0.8rem;
}

.show-more-link .arrow.rotated {
  transform: rotate(90deg);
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
