<script setup>
import './ProcessSection.css'

const steps = [
  { title: 'Discovery', description: 'Understand your business, challenges, audience and goals in depth.', icon: 'search' },
  { title: 'Strategy', description: 'Turn insights into a clear, prioritized plan with the right approach and roadmap.', icon: 'knight' },
  { title: 'Execution', description: 'Bring the plan to life through design, development and marketing execution.', icon: 'layers' },
  { title: 'Optimization', description: 'Measure, learn and improve continuously for better performance and growth.', icon: 'growth' },
]
</script>

<template>
  <section id="how-we-work" class="process-section" aria-labelledby="process-title">
    <header class="process-heading reveal" data-reveal>
      <span class="home-section-label">Our Process</span>
      <h2 id="process-title">Discovery, Strategy, Execution <em>and Optimization.</em></h2>
      <p>A clear, collaborative process that turns your goals into measurable results.</p>
    </header>

    <ol class="process-steps">
      <li v-for="(step, index) in steps" :key="step.icon" class="process-step">
        <div class="process-icon" aria-hidden="true">
          <svg viewBox="0 0 32 32">
            <g v-if="step.icon === 'search'">
              <circle cx="13" cy="13" r="10"/>
              <path d="m20 20 9 9M7.5 11l2-2"/>
            </g>
            <g v-else-if="step.icon === 'knight'">
              <path d="M8 21C3 10 10 3 17 3V1l3 3 6 6q2 4-2 4l-7-1c0 4 6 4 6 11M7 24h18v5H6v-2"/>
              <circle cx="18" cy="8" r="1" fill="currentColor" stroke="none"/>
            </g>
            <g v-else-if="step.icon === 'layers'">
              <path d="M3 9 16 3l13 6-13 6Z" fill="currentColor"/>
              <path d="m6 15-3 1 13 6 13-6-3-1M6 22l-3 1 13 6 13-6-3-1"/>
            </g>
            <g v-else>
              <path d="m4 16 8-7 5 3 10-10m-6 0h6v6"/>
              <path d="M3 30v-8h6v8zm10 0V18h6v12zm10 0V12h6v18z" fill="currentColor" stroke="none"/>
            </g>
          </svg>
        </div>
        <span class="process-number" aria-hidden="true">{{ String(index + 1).padStart(2, '0') }}</span>
        <h3>{{ step.title }}</h3>
        <p>{{ step.description }}</p>
        <span v-if="index < steps.length - 1" class="process-arrow" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M3 12h18m-8-8 8 8-8 8"/></svg>
        </span>
        <span class="process-node" aria-hidden="true"></span>
      </li>
    </ol>
  </section>
</template>
