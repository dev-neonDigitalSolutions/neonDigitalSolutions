<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import { portfolioProjects } from '../data/portfolio.js'
import './WorkShowcase.css'

const emit = defineEmits(['open-project', 'view-portfolio'])
const section = ref(null)
const cardElements = ref([])
const activeIndex = ref(0)
const scrollProgress = ref(0)
const isMobile = ref(false)
let resizeObserver
let scrollFrame

const slides = portfolioProjects.map((project) => ({
  ...project,
  displayTitle: project.showcaseTitle,
  accent: project.showcaseAccent,
  description: project.showcaseDescription,
}))

function setCardRef(element, index) {
  if (element) cardElements.value[index] = element
}

function updateProgress() {
  if (!section.value) return
  isMobile.value = window.matchMedia('(max-width: 800px)').matches

  if (isMobile.value) {
    const viewportCenter = window.innerHeight * 0.48
    let nearestIndex = 0
    let nearestDistance = Number.POSITIVE_INFINITY
    cardElements.value.forEach((card, index) => {
      if (!card) return
      const rect = card.getBoundingClientRect()
      const distance = Math.abs(rect.top + rect.height * 0.5 - viewportCenter)
      if (distance < nearestDistance) {
        nearestDistance = distance
        nearestIndex = index
      }
    })
    activeIndex.value = nearestIndex
    scrollProgress.value = 0
    return
  }

  const scrollRange = section.value.offsetHeight - window.innerHeight
  const sectionStart = section.value.getBoundingClientRect().top + window.scrollY
  scrollProgress.value = scrollRange > 0
    ? Math.max(0, Math.min(1, (window.scrollY - sectionStart) / scrollRange))
    : 0
  const position = scrollProgress.value * (slides.length - 1)
  const baseIndex = Math.floor(position)
  const transitionProgress = position - baseIndex
  activeIndex.value = Math.min(slides.length - 1, baseIndex + (transitionProgress >= 0.2 ? 1 : 0))
}

function scheduleProgressUpdate() {
  if (scrollFrame) return
  scrollFrame = window.requestAnimationFrame(() => {
    scrollFrame = undefined
    updateProgress()
  })
}

function cardStyle(index) {
  if (isMobile.value) return {}
  const position = scrollProgress.value * (slides.length - 1)
  const baseIndex = Math.min(slides.length - 1, Math.floor(position))
  const progress = position - baseIndex
  let y = 112
  let scale = 0.95
  let opacity = 0
  let zIndex = 1

  if (index === baseIndex && baseIndex < slides.length - 1) {
    y = -progress * 24
    scale = 1 - progress * 0.025
    opacity = progress < 0.1 ? 1 : Math.max(0, (0.2 - progress) / 0.1)
    zIndex = 10
  } else if (index === baseIndex + 1 && baseIndex < slides.length - 1) {
    y = (1 - progress) * 152
    scale = 0.95 + progress * 0.05
    opacity = progress < 0.2 ? 0 : Math.min(1, (progress - 0.2) / 0.35)
    zIndex = 11
  } else if (index === baseIndex && baseIndex === slides.length - 1) {
    y = 0
    scale = 1
    opacity = 1
    zIndex = 10
  }

  return {
    zIndex,
    opacity,
    transform: 'translate3d(0, ' + y + 'px, 0) scale(' + scale + ')',
    pointerEvents: index === activeIndex.value ? 'auto' : 'none',
  }
}

function navigateToSlide(direction) {
  const nextIndex = Math.max(0, Math.min(slides.length - 1, activeIndex.value + direction))
  if (nextIndex === activeIndex.value) return

  if (isMobile.value) {
    cardElements.value[nextIndex]?.scrollIntoView({ behavior: 'smooth', block: 'center' })
    return
  }

  if (!section.value) return
  const scrollRange = section.value.offsetHeight - window.innerHeight
  const sectionStart = section.value.getBoundingClientRect().top + window.scrollY
  window.scrollTo({ top: sectionStart + scrollRange * (nextIndex / (slides.length - 1)), behavior: 'smooth' })
}

function goToSlide(index) {
  if (index === activeIndex.value) return
  if (isMobile.value) {
    cardElements.value[index]?.scrollIntoView({ behavior: 'smooth', block: 'center' })
    return
  }

  if (!section.value) return
  const scrollRange = section.value.offsetHeight - window.innerHeight
  const sectionStart = section.value.getBoundingClientRect().top + window.scrollY
  window.scrollTo({ top: sectionStart + scrollRange * (index / (slides.length - 1)), behavior: 'smooth' })
}

onMounted(() => {
  updateProgress()
  window.addEventListener('scroll', scheduleProgressUpdate, { passive: true })
  window.addEventListener('resize', scheduleProgressUpdate)
  resizeObserver = new ResizeObserver(scheduleProgressUpdate)
  if (section.value) resizeObserver.observe(section.value)
})

onUnmounted(() => {
  window.removeEventListener('scroll', scheduleProgressUpdate)
  window.removeEventListener('resize', scheduleProgressUpdate)
  resizeObserver?.disconnect()
  if (scrollFrame) window.cancelAnimationFrame(scrollFrame)
})
</script>

<template>
  <section id="our-work" ref="section" class="work-showcase" aria-labelledby="work-showcase-title">
    <div class="work-sticky-scene">
      <header class="work-showcase-heading">
        <span class="work-showcase-kicker"><i></i> Our Work</span>
        <h2 id="work-showcase-title">Our Work Speaks<br /><em>for Itself.</em></h2>
        <p>Explore how we help businesses grow through strategic marketing, creative design and powerful digital solutions.</p>
        <a class="work-all-link" href="/portfolio" @click.prevent="emit('view-portfolio')">View All Work <span aria-hidden="true">↗</span></a>
      </header>

      <div class="work-stage" aria-label="Featured agency projects">
        <span class="work-card-depth work-card-depth-back" aria-hidden="true"></span>
        <span class="work-card-depth work-card-depth-mid" aria-hidden="true"></span>
        <span class="work-card-depth work-card-depth-front" aria-hidden="true"></span>
        <div class="work-card-stack">
          <article
            v-for="(slide, index) in slides"
            :key="slide.slug"
            :ref="(element) => setCardRef(element, index)"
            class="work-showcase-card"
            :class="{ 'is-active': activeIndex === index }"
            :style="cardStyle(index)"
            :aria-hidden="!isMobile && activeIndex !== index"
            :inert="!isMobile && activeIndex !== index"
          >
            <div class="work-slide-copy">
              <div class="work-slide-category">
                <span class="work-slide-icon" aria-hidden="true">
                  <svg v-if="slide.icon === 'code'" viewBox="0 0 24 24"><path d="m8 7-5 5 5 5M16 7l5 5-5 5M14 4l-4 16"/></svg>
                  <svg v-else-if="slide.icon === 'screen'" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="13" rx="2"/><path d="M8 21h8M12 17v4"/></svg>
                  <svg v-else viewBox="0 0 24 24"><path d="m12 3 9 5-9 5-9-5 9-5ZM3 12l9 5 9-5M3 16l9 5 9-5"/></svg>
                </span>
                <span>{{ slide.category }}</span>
              </div>
              <h3>{{ slide.displayTitle }}<br /><em>{{ slide.accent }}</em></h3>
              <p>{{ slide.description }}</p>
              <a class="work-service-link" :href="'/portfolio/' + slide.slug" @click.prevent="emit('open-project', slide)">View Project <span aria-hidden="true">→</span></a>
            </div>

            <div class="work-slide-visual" aria-hidden="true">
              <img class="work-project-photo" :src="slide.image" alt="" />
            </div>
          </article>
        </div>
      </div>

      <nav class="work-slide-controls" aria-label="Showcase navigation">
        <button type="button" aria-label="Previous project" :disabled="activeIndex === 0" @click="navigateToSlide(-1)"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M16 10H4m5-5-5 5 5 5"/></svg></button>
        <div class="work-slide-progress" role="group" aria-label="Choose a service slide">
          <button v-for="(slide, index) in slides" :key="slide.slug" type="button" :class="{ 'is-active': activeIndex === index }" :aria-label="'Show ' + slide.title" :aria-current="activeIndex === index ? 'true' : undefined" @click="goToSlide(index)"></button>
        </div>
        <button type="button" aria-label="Next project" :disabled="activeIndex === slides.length - 1" @click="navigateToSlide(1)"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h12m-5-5 5 5-5 5"/></svg></button>
      </nav>
    </div>
  </section>
</template>
