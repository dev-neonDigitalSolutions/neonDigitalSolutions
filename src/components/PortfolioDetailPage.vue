<script setup>
import { portfolioProjects } from '../data/portfolio.js'
import './PortfolioDetailPage.css'

const props = defineProps({ project: { type: Object, required: true }, services: { type: Array, required: true } })
const emit = defineEmits(['back', 'select'])

function selectService() {
  const service = props.services.find((item) => item.slug === props.project.service)
  if (service) emit('select', service)
}
</script>

<template>
  <section class="portfolio-detail-page" aria-labelledby="portfolio-detail-title">
    <nav class="portfolio-detail-breadcrumb" aria-label="Breadcrumb">
      <a href="/" @click.prevent="emit('back', 'home')">Home</a><span>/</span>
      <a href="/works" @click.prevent="emit('back', 'portfolio')">Works</a><span>/</span>
      <span aria-current="page">{{ project.title }}</span>
    </nav>

    <div class="portfolio-detail-layout">
      <div class="portfolio-detail-art">
        <span class="portfolio-detail-index">PROJECT {{ project.number }} / {{ String(portfolioProjects.length).padStart(2, '0') }}</span>
        <img class="portfolio-detail-image" :src="project.image" :alt="project.title + ' project preview'" />
      </div>
      <article class="portfolio-detail-copy">
        <span class="portfolio-detail-category">{{ project.category }}</span>
        <h1 id="portfolio-detail-title">{{ project.title }}</h1>
        <p class="portfolio-detail-lead">{{ project.description }}</p>
        <p>{{ project.detail }}</p>
        <div class="portfolio-detail-divider"></div>
        <h2>Project scope</h2>
        <ul><li v-for="(item, index) in project.deliverables" :key="item"><span>0{{ index + 1 }}</span>{{ item }}</li></ul>
        <div class="portfolio-detail-tags"><span v-for="tag in project.tags" :key="tag">{{ tag }}</span></div>
        <div class="portfolio-detail-actions">
          <button class="portfolio-detail-primary" type="button" @click="selectService">Explore the related service <span aria-hidden="true">↗</span></button>
          <button class="portfolio-detail-back" type="button" @click="emit('back', 'portfolio')">Back to all work</button>
        </div>
      </article>
    </div>
  </section>
</template>
