<script setup>
import './ProcessSection.css'

const steps = [
  { number: '01', title: 'Discover', description: 'We learn about your business, customers, goals, and current challenges.', icon: 'search' },
  { number: '02', title: 'Plan', description: 'We shape the right mix of strategy, design, technology, and marketing.', icon: 'compass' },
  { number: '03', title: 'Design', description: 'We map the experience and create a clear visual direction for the work.', icon: 'layout' },
  { number: '04', title: 'Build', description: 'We develop the website, software, content, or campaign around your plan.', icon: 'code' },
  { number: '05', title: 'Test & launch', description: 'We check the details, refine the work, and prepare everything for launch.', icon: 'rocket' },
  { number: '06', title: 'Support & grow', description: 'We stay available to help improve and support your digital presence.', icon: 'support', ongoing: true },
]
</script>

<template>
  <section id="how-we-work" class="process-section" aria-labelledby="process-title">
    <header class="process-heading reveal" data-reveal>
      <span class="home-section-label">How We Work</span>
      <h2 id="process-title">Simple steps, from<br /><em>idea to growth.</em></h2>
      <p>Clear collaboration, thoughtful work, and a steady path from your first idea to launch and beyond.</p>
    </header>

    <div class="process-steps">
      <span class="process-connector" aria-hidden="true"></span>
      <article v-for="(step, index) in steps" :key="step.number" class="process-step reveal" data-reveal :style="{ '--step-delay': `${index * 75}ms` }">
        <div class="process-icon" aria-hidden="true">
          <svg v-if="step.icon === 'search'" viewBox="0 0 24 24"><circle cx="10.8" cy="10.8" r="6.8"/><path d="m16 16 4.2 4.2"/></svg>
          <svg v-else-if="step.icon === 'compass'" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="m15.8 8.2-2.1 5.5-5.5 2.1 2.1-5.5 5.5-2.1Z"/></svg>
          <svg v-else-if="step.icon === 'layout'" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="7" rx="1.5"/><rect x="3" y="14" width="8" height="6" rx="1.5"/><rect x="14" y="14" width="7" height="6" rx="1.5"/></svg>
          <svg v-else-if="step.icon === 'code'" viewBox="0 0 24 24"><path d="m8 7-5 5 5 5m8-10 5 5-5 5m-2-13-4 16"/></svg>
          <svg v-else-if="step.icon === 'rocket'" viewBox="0 0 24 24"><path d="M5 14c-1.4 1-2.1 3-2 5 2 .1 4-.6 5-2m-2-3 7-7a7 7 0 0 1 7-2 7 7 0 0 1-2 7l-7 7-5-5Z"/><circle cx="15" cy="9" r="1.5"/><path d="m9 15-1 4m-3-7-4 1"/></svg>
          <svg v-else viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M9 9a3 3 0 0 1 6 0c0 2-3 2-3 4m0 3h.01M4 8h2m12 0h2M4 16h2m12 0h2"/></svg>
        </div>
        <div class="process-step-meta"><span>STEP {{ step.number }}</span><i v-if="step.ongoing">ONGOING</i></div>
        <h3>{{ step.title }}</h3>
        <p>{{ step.description }}</p>
      </article>
    </div>

    <footer class="process-footer reveal" data-reveal>
      <p>Every project starts with understanding what matters to you.</p>
      <a href="#quick-links">Explore our services <span aria-hidden="true">→</span></a>
    </footer>
  </section>
</template>
