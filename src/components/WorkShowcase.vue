<script setup>
import { ref } from 'vue'
import ServiceArt from './ServiceArt.vue'
import { portfolioProjects } from '../data/portfolio.js'
import './WorkShowcase.css'

const emit = defineEmits(['open-project', 'view-portfolio'])
const slider = ref(null)

function scrollProjects(direction) {
  const card = slider.value?.querySelector('.work-slide')
  const step = card ? card.getBoundingClientRect().width + 18 : 360
  slider.value?.scrollBy({ left: step * direction, behavior: 'smooth' })
}
</script>

<template>
  <section id="our-work" class="work-showcase" aria-labelledby="work-showcase-title">
    <header class="work-showcase-heading">
      <div class="work-showcase-intro">
        <span class="work-showcase-kicker">OUR WORK</span>
        <h2 id="work-showcase-title">Projects we’ve <em>delivered.</em></h2>
        <p>Websites, digital products, brand design, and campaigns shaped around business goals.</p>
      </div>
      <div class="work-showcase-controls">
        <a class="work-all-link" href="/portfolio" @click.prevent="emit('view-portfolio')">View full portfolio <span aria-hidden="true">→</span></a>
        <button type="button" aria-label="Previous projects" @click="scrollProjects(-1)"><span aria-hidden="true">←</span></button>
        <button type="button" aria-label="Next projects" @click="scrollProjects(1)"><span aria-hidden="true">→</span></button>
      </div>
    </header>

    <div ref="slider" class="work-slider" aria-label="Featured project concepts">
      <article v-for="project in portfolioProjects" :key="project.slug" class="work-slide">
        <div class="work-slide-copy">
          <span class="work-slide-category">{{ project.category }} <i>· CONCEPT</i></span>
          <button class="work-slide-open" type="button" :aria-label="`View details for ${project.title}`" @click="emit('open-project', project)"><span aria-hidden="true">↗</span></button>
          <h3>{{ project.title }}</h3>
          <p>{{ project.description }}</p>
        </div>
        <button class="work-slide-art" type="button" :aria-label="`View ${project.title} concept details`" @click="emit('open-project', project)">
          <ServiceArt :service="project" />
          <span class="work-slide-art-caption">NEON DIGITAL <i>·</i> {{ project.number }} / 05</span>
        </button>
      </article>
    </div>
  </section>
</template>
