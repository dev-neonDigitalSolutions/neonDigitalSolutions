<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import ServiceArt from './ServiceArt.vue'
import ServiceOrbit from './ServiceOrbit.vue'
import './ServicesOverview.css'

const props = defineProps({
  items: { type: Array, required: true },
})

const emit = defineEmits(['select'])
const activeIndex = ref(0)
const desktopStages = ref([])
const mobileStages = ref([])
let desktopObserver
let mobileObserver

const activeService = computed(() => props.items[activeIndex.value] ?? props.items[0])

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

onMounted(() => {
  desktopObserver = new IntersectionObserver(activateNearestStage, { threshold: 0.48 })
  desktopStages.value.forEach((stage) => desktopObserver.observe(stage))

  mobileObserver = new IntersectionObserver(activateNearestStage, {
    rootMargin: '-12% 0px -12% 0px',
    threshold: 0.3,
  })
  mobileStages.value.forEach((stage) => mobileObserver.observe(stage))
})

onUnmounted(() => {
  desktopObserver?.disconnect()
  mobileObserver?.disconnect()
})
</script>

<template>
  <section id="our-services" class="services-overview" aria-labelledby="services-overview-title">
    <header class="services-overview-intro">
      <span class="services-overview-label">WHAT WE DO</span>
      <h2 id="services-overview-title">Our Expertise</h2>
      <p>Innovative digital solutions designed to help your business grow.</p>
    </header>

    <div class="services-scroll-track" aria-label="Explore our services by scrolling">
      <div class="services-scroll-stages" aria-hidden="true">
        <span
          v-for="(item, index) in items"
          :key="item.number"
          ref="desktopStages"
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
            <Transition name="service-switch" mode="out-in">
              <article v-if="activeService" :key="activeService.number" class="service-showcase">
                <ServiceArt :service="activeService" />
                <div class="service-showcase-body">
                  <span class="service-showcase-label">SERVICE</span>
                  <h3>{{ activeService.title }}</h3>
                  <p>{{ activeService.description }}</p>
                  <ul class="service-feature-list" :aria-label="`${activeService.title} features`">
                    <li v-for="(feature, index) in activeService.features" :key="feature">
                      <span>{{ `0${index + 1}` }}</span>
                      <strong>{{ feature }}</strong>
                    </li>
                  </ul>
                  <a
                    class="service-details-link"
                    :href="`/services/${activeService.destination.slug}`"
                    @click.prevent="emit('select', activeService.destination)"
                  >
                    View details
                    <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg>
                  </a>
                </div>
              </article>
            </Transition>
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
