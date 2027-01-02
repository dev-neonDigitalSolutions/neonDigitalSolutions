<script setup>
import { computed, ref } from 'vue'
import { portfolioProjects, portfolioFilters } from '../data/portfolio.js'
import './PortfolioPage.css'

const emit = defineEmits(['open-project', 'select-home'])
const selectedFilter = ref('All work')
const visibleProjects = computed(() => selectedFilter.value === 'All work'
  ? portfolioProjects
  : portfolioProjects.filter((project) => project.category === selectedFilter.value))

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
        <a :href="'/works/' + project.slug" :aria-label="'View case study: ' + project.shortTitle"
          @click.prevent="emit('open-project', project)">
          <div class="portfolio-art" :class="{ dashboard: project.service === 'software-development' }" aria-hidden="true">
            <div class="portfolio-screen">
              <img :src="project.image" alt="" loading="lazy" decoding="async" />
            </div>
          </div>
          <div class="portfolio-card-body">
            <span class="portfolio-category">{{ project.category }}</span>
            <h2>{{ project.shortTitle }}</h2>
            <p>{{ project.showcaseDescription }}</p>
            <span class="portfolio-case-link">View Case Study <span aria-hidden="true">&rarr;</span></span>
          </div>
        </a>
      </article>
    </TransitionGroup>
  </section>
</template>
