<template>
  <section class="section">
    <h2 class="section-title">
      <span class="terminal-symbol">//</span> about.me
    </h2>
    <div class="about-content">
      <p>
        Currently Senior Software Engineer <a href="https://prime.tirant.com/es/" class="company-link" target="_blank">@Tirant</a>.
        Passionate about creating elegant, performant web applications. 
        Specialized in Ruby on Rails ecosystem with 5+ years of experience building 
        scalable fullstack solutions. I love clean code, modern architecture, 
        and turning complex problems into intuitive user experiences.
      </p>
    </div>
  </section>
</template>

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

.about-content p {
  font-size: 1.1rem;
  color: var(--text-muted);
  max-width: 800px;
  margin: 0;
  text-align: left;
  line-height: 1.7;
}

.company-link {
  color: var(--accent-primary);
  text-decoration: none;
  font-weight: 500;
  transition: var(--transition-smooth);
}

.company-link:hover {
  color: var(--accent-tertiary);
  text-decoration: underline;
}

@media (max-width: 768px) {
  .section {
    margin-bottom: 3rem;
  }
  
  .about-content p {
    text-align: left;
  }
}
</style>
