<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import ServiceArt from './ServiceArt.vue'
import ServiceOrbit from './ServiceOrbit.vue'
import './ServicesOverview.css'

const props = defineProps({
  items: { type: Array, required: true },
})

const emit = defineEmits(['select'])
const activeIndex = ref(0)
const scrollTrack = ref(null)
const stageProgress = ref(0)
const mobileStages = ref([])
let mobileObserver
let scrollFrame

function activateNearestStage(entries) {
  const visible = entries.filter((entry) => entry.isIntersecting)
  if (!visible.length) return

  const viewportCenter = window.innerHeight / 2
  visible.sort((left, right) => {
    const leftCenter = left.boundingClientRect.top + left.boundingClientRect.height / 2
    const rightCenter = right.boundingClientRect.top + right.boundingClientRect.height / 2
    const distance = Math.abs(leftCenter - viewportCenter) - Math.abs(rightCenter - viewportCenter)
    return Math.abs(distance) < 2
      ? Number(left.target.dataset.serviceIndex) - Number(right.target.dataset.serviceIndex)
      : distance
  })
  activeIndex.value = Number(visible[0].target.dataset.serviceIndex)
}

function updateDesktopProgress() {
  if (!scrollTrack.value || window.matchMedia('(max-width: 900px)').matches) return
  const trackTop = scrollTrack.value.getBoundingClientRect().top + window.scrollY
  const progress = (window.scrollY - trackTop) / window.innerHeight
  stageProgress.value = Math.max(0, progress)
  activeIndex.value = Math.min(props.items.length - 1, Math.max(0, Math.floor(progress) - 1))
}

function scheduleDesktopProgress() {
  if (scrollFrame) return
  scrollFrame = window.requestAnimationFrame(() => {
    scrollFrame = undefined
    updateDesktopProgress()
  })
}

function cardStyle(index) {
  const lastIndex = props.items.length - 1
  const settledIndex = Math.min(lastIndex, Math.max(0, Math.floor(stageProgress.value) - 1))
  const incomingIndex = Math.min(lastIndex, settledIndex + 1)
  const incomingProgress = incomingIndex === settledIndex
    ? 0
    : Math.max(0, Math.min(1, stageProgress.value - incomingIndex))
  const progress = incomingProgress * incomingProgress * (3 - 2 * incomingProgress)
  const isSettled = index <= settledIndex
  const isIncoming = index === incomingIndex && incomingIndex !== settledIndex
  let transform

  if (isSettled) {
    const depth = settledIndex - index + progress
    transform = `translate3d(0, ${-depth * 12}px, 0) scale(${1 - depth * 0.028}, ${1 - depth * 0.012})`
  } else if (isIncoming) {
    transform = `translate3d(0, ${(1 - progress) * 100}%, 0)`
  } else {
    transform = 'translate3d(0, 100%, 0)'
  }

  return {
    zIndex: index + 1,
    opacity: 1,
    visibility: isSettled || (isIncoming && incomingProgress > 0) ? 'visible' : 'hidden',
    transform,
    pointerEvents: index === activeIndex.value ? 'auto' : 'none',
  }
}

onMounted(() => {
  mobileObserver = new IntersectionObserver(activateNearestStage, {
    rootMargin: '-12% 0px -12% 0px',
    threshold: 0.3,
  })
  mobileStages.value.forEach((stage) => mobileObserver.observe(stage))
  updateDesktopProgress()
  window.addEventListener('scroll', scheduleDesktopProgress, { passive: true })
  window.addEventListener('resize', scheduleDesktopProgress)
})

onUnmounted(() => {
  mobileObserver?.disconnect()
  window.removeEventListener('scroll', scheduleDesktopProgress)
  window.removeEventListener('resize', scheduleDesktopProgress)
  if (scrollFrame) window.cancelAnimationFrame(scrollFrame)
})
</script>

<template>
  <section id="our-services" class="services-overview" aria-labelledby="services-overview-title">
    <header class="services-overview-intro">
      <span class="services-overview-label">WHAT WE DO</span>
      <h2 id="services-overview-title">Our Expertise</h2>
      <p>Innovative digital solutions designed to help your business grow.</p>
    </header>

    <div ref="scrollTrack" class="services-scroll-track" aria-label="Explore our services by scrolling">
      <div class="services-scroll-stages" aria-hidden="true">
        <span
          v-for="(item, index) in items"
          :key="item.number"
          class="services-scroll-stage"
          :data-service-index="index"
          :style="{ top: `${index * 100}svh` }"
        ></span>
      </div>

      <div class="services-sticky-scene">
        <div class="services-story-grid">
          <ServiceOrbit :items="items" :active-index="activeIndex" />

          <div class="service-progress" role="group" aria-label="Service showcase progress">
            <span
              v-for="(item, index) in items"
              :key="item.number"
              class="service-progress-dot"
              :class="{ 'is-active': activeIndex === index }"
              :aria-label="`Service ${item.number}: ${item.title}`"
              :aria-current="activeIndex === index ? 'step' : undefined"
            ></span>
          </div>

          <div class="service-showcase-wrap">
            <div class="service-showcase-stack">
              <article
                v-for="(service, serviceIndex) in items"
                :key="service.number"
                class="service-showcase service-scroll-card"
                :class="{ 'is-current': serviceIndex === activeIndex }"
                :style="cardStyle(serviceIndex)"
                :aria-hidden="serviceIndex !== activeIndex"
              >
                <ServiceArt :service="service" />
                <div class="service-showcase-body">
                  <span class="service-showcase-label">SERVICE</span>
                  <h3>{{ service.title }}</h3>
                  <p>{{ service.description }}</p>
                  <ul class="service-feature-list" :aria-label="`${service.title} features`">
                    <li v-for="(feature, index) in service.features" :key="feature">
                      <span>{{ `0${index + 1}` }}</span>
                      <strong>{{ feature }}</strong>
                    </li>
                  </ul>
                  <a
                    class="service-details-link"
                    :href="`/services/${service.destination.slug}`"
                    @click.prevent="emit('select', service.destination)"
                  >
                    View details
                    <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg>
                  </a>
                </div>
              </article>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="services-scroll-release" aria-hidden="true"></div>

    <div class="mobile-service-sequence">
      <ServiceOrbit :items="items" :active-index="activeIndex" compact />
      <div class="mobile-service-list">
        <article
          v-for="(item, index) in items"
          :key="item.number"
          ref="mobileStages"
          class="mobile-service-card"
          :class="{ 'is-active': activeIndex === index }"
          :data-service-index="index"
        >
          <ServiceArt :service="item" />
          <div class="service-showcase-body">
            <span class="service-showcase-label">SERVICE · {{ item.number }}</span>
            <h3>{{ item.title }}</h3>
            <p>{{ item.description }}</p>
            <ul class="service-feature-list" :aria-label="`${item.title} features`">
              <li v-for="(feature, featureIndex) in item.features" :key="feature">
                <span>{{ `0${featureIndex + 1}` }}</span>
                <strong>{{ feature }}</strong>
              </li>
            </ul>
            <a
              class="service-details-link"
              :href="`/services/${item.destination.slug}`"
              @click.prevent="emit('select', item.destination)"
            >
              View details
              <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg>
            </a>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>
