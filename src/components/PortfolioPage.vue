<script setup>
import { computed, ref } from 'vue'
import { portfolioProjects, portfolioFilters } from '../data/portfolio.js'
import './PortfolioPage.css'

const props = defineProps({ services: { type: Array, required: true } })
const emit = defineEmits(['select', 'open-project', 'select-home'])
const selectedFilter = ref('All work')
const visibleProjects = computed(() => selectedFilter.value === 'All work'
  ? portfolioProjects
  : portfolioProjects.filter((project) => project.category === selectedFilter.value))

function selectService(project) {
  const service = props.services.find((item) => item.slug === project.service)
  if (service) emit('select', service)
}
</script>

<template>
  <section class="portfolio-page" aria-labelledby="portfolio-title">
    <nav class="portfolio-breadcrumb" aria-label="Breadcrumb">
      <a href="/" @click.prevent="$emit('select-home')">Home</a>
      <span aria-hidden="true">/</span>
      <span aria-current="page">Works</span>
    </nav>

    <header class="portfolio-intro">
      <span class="portfolio-kicker">OUR WORK</span>
      <h1 id="portfolio-title">Work that<br /><em>speaks for itself.</em></h1>
      <p>Explore online stores, school websites, content management tools and travel services.</p>
      <span class="portfolio-summary"><strong>{{ portfolioProjects.length }}</strong> agency projects <i>·</i> <strong>{{ portfolioFilters.length - 1 }}</strong> project types</span>
    </header>

    <div class="portfolio-filters" role="group" aria-label="Filter works by service">
      <button v-for="filter in portfolioFilters" :key="filter" type="button" :class="{ 'is-selected': selectedFilter === filter }" :aria-pressed="selectedFilter === filter" @click="selectedFilter = filter">
        {{ filter }} <small v-if="filter === 'All work'">{{ portfolioProjects.length }}</small>
      </button>
    </div>

    <TransitionGroup name="portfolio-card" tag="div" class="portfolio-grid">
      <article v-for="project in visibleProjects" :key="project.number" class="portfolio-card">
        <div class="portfolio-browser">
          <div class="browser-bar" aria-hidden="true"><i></i><i></i><i></i><span><b></b> NEON PROJECT · {{ project.number }}</span></div>
          <div class="portfolio-art"><img :src="project.image" :alt="project.title + ' screenshot preview'" loading="lazy" /></div>
        </div>
        <div class="portfolio-card-body">
          <span class="portfolio-category">{{ project.category }}</span>
          <h2>{{ project.title }}</h2>
          <p>{{ project.description }}</p>
          <ul aria-label="Project capabilities"><li v-for="tag in project.tags" :key="tag">{{ tag }}</li></ul>
          <div class="portfolio-card-footer">
            <a :href="'/works/' + project.slug" @click.prevent="emit('open-project', project)">View project <span aria-hidden="true">↗</span></a>
            <a class="portfolio-service-link" :href="'/services/' + project.service" @click.prevent="selectService(project)">Related service</a>
          </div>
        </div>
      </article>
    </TransitionGroup>
  </section>
</template>
