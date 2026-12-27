<script setup>
import { computed, ref } from 'vue'
import ServiceArt from './ServiceArt.vue'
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
      <span aria-current="page">Portfolio</span>
    </nav>

    <header class="portfolio-intro">
      <span class="portfolio-kicker">OUR WORK</span>
      <h1 id="portfolio-title">Work that<br /><em>speaks for itself.</em></h1>
      <p>Websites, digital products, brand design, and campaigns—explore the kinds of work our team can create for your business.</p>
      <span class="portfolio-summary"><strong>{{ portfolioProjects.length }}</strong> creative directions <i>·</i> <strong>{{ portfolioFilters.length - 1 }}</strong> service categories</span>
    </header>

    <div class="portfolio-filters" role="group" aria-label="Filter portfolio by service">
      <button v-for="filter in portfolioFilters" :key="filter" type="button" :class="{ 'is-selected': selectedFilter === filter }" :aria-pressed="selectedFilter === filter" @click="selectedFilter = filter">
        {{ filter }} <small v-if="filter === 'All work'">{{ portfolioProjects.length }}</small>
      </button>
    </div>

    <TransitionGroup name="portfolio-card" tag="div" class="portfolio-grid">
      <article v-for="project in visibleProjects" :key="project.number" class="portfolio-card">
        <div class="portfolio-browser">
          <div class="browser-bar" aria-hidden="true"><i></i><i></i><i></i><span><b></b> NEON CONCEPT · {{ project.number }}</span></div>
          <div class="portfolio-art" aria-hidden="true"><ServiceArt :service="project" /></div>
        </div>
        <div class="portfolio-card-body">
          <span class="portfolio-category">{{ project.category }} <i>· CONCEPT</i></span>
          <h2>{{ project.title }}</h2>
          <p>{{ project.description }}</p>
          <ul aria-label="Project capabilities"><li v-for="tag in project.tags" :key="tag">{{ tag }}</li></ul>
          <div class="portfolio-card-footer">
            <a href="#project" @click.prevent="emit('open-project', project)">View concept details <span aria-hidden="true">↗</span></a>
            <a class="portfolio-service-link" href="#service" @click.prevent="selectService(project)">Service</a>
          </div>
        </div>
      </article>
    </TransitionGroup>
  </section>
</template>
