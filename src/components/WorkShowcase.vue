<script setup>
import { portfolioProjects } from '../data/portfolio.js'
import './WorkShowcase.css'

const emit = defineEmits(['open-project', 'view-portfolio'])
const selectedWork = [
  'shithilota',
  'gadget-tango',
  'ek-international-visa-travel',
  'peace-international-school-website',
].map(slug => portfolioProjects.find(project => project.slug === slug))
</script>

<template>
  <section id="our-work" class="work-showcase" aria-labelledby="work-showcase-title">
    <header class="reveal" data-reveal>
      <span class="home-section-label">Selected Work</span>
      <h2 id="work-showcase-title">Projects, Case Studies and <em>Business Outcomes.</em></h2>
      <p>A closer look at how we turn strategy, design and technology into real business growth for our clients.</p>
    </header>

    <div class="work-grid">
      <article v-for="(project, index) in selectedWork" :key="project.slug"
        class="reveal" data-reveal :class="{ 'work-feature': index === 0 }">
        <a class="work-tile" :href="'/works/' + project.slug"
          :aria-labelledby="'work-title-' + project.slug"
          @click.prevent="emit('open-project', project)">
          <div class="work-stage" aria-hidden="true">
            <div class="work-device">
              <img :src="project.image" alt="" loading="lazy" decoding="async" />
            </div>
          </div>
          <div class="work-copy">
            <span v-if="!index" class="work-badge"><span aria-hidden="true">&#9733;</span> Featured Case Study</span>
            <h3 :id="'work-title-' + project.slug">{{ project.shortTitle }}</h3>
            <p>{{ project.showcaseDescription }}</p>
            <ul v-if="!index">
              <li v-for="item in project.highlights" :key="item">
                <svg viewBox="0 0 24 24" aria-hidden="true"><path d="m4 12 5 5L20 6"/></svg>
                {{ item }}
              </li>
            </ul>
            <span class="work-link">{{ index ? 'View Project' : 'View Case Study' }} <i aria-hidden="true">&rarr;</i></span>
          </div>
        </a>
      </article>
    </div>
    <div class="work-more">
      <a href="/works" @click.prevent="emit('view-portfolio')">View All Projects <i aria-hidden="true">&rarr;</i></a>
    </div>
  </section>
</template>
