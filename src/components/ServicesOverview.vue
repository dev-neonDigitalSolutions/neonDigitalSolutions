<script setup>
import ServiceIllustration from './ServiceIllustration.vue'
import './ServicesOverview.css'

defineProps({ items: { type: Array, required: true } })
const emit = defineEmits(['select', 'contact'])
</script>

<template>
  <section id="our-services" class="services-overview" aria-labelledby="services-overview-title">
    <header class="services-overview-intro">
      <span class="home-section-label">Our Services</span>
      <h2 id="services-overview-title">Everything You Need to <em>Grow Online.</em></h2>
      <p>From attracting the right audience to building exceptional digital experiences, we bring strategy, creativity and technology together.</p>
    </header>

    <div class="services-card-grid">
      <a v-for="{ destination: service, description, features, link } in items"
        :key="service.slug" :href="'/services/' + service.slug"
        class="service-card" :class="{ featured: features }"
        @click.prevent="emit('select', service)">
        <span class="service-card-icon" aria-hidden="true">
          <svg v-if="features" viewBox="0 0 24 24"><path d="M3 20v-7h3v7zm7 0V8h3v12zm7 0V3h3v17z" fill="currentColor" stroke="none"/></svg>
          <svg v-else-if="service.icon === 'code'" viewBox="0 0 24 24"><path d="m8 7-5 5 5 5M16 7l5 5-5 5M14 4l-4 16"/></svg>
          <svg v-else-if="service.icon === 'layers'" viewBox="0 0 24 24"><path d="M12 3a9 9 0 1 0 0 18h1.2a2.2 2.2 0 0 0 1.5-3.8 1.7 1.7 0 0 1 1.2-3h1.3A3.8 3.8 0 0 0 21 10.4C21 6.3 17 3 12 3Z"/><circle cx="7.5" cy="11" r="1"/><circle cx="10" cy="7.5" r="1"/><circle cx="15" cy="8" r="1"/></svg>
          <svg v-else-if="service.icon === 'screen'" viewBox="0 0 24 24"><path d="m12 3 9 5-9 5-9-5 9-5ZM3 12l9 5 9-5M3 16l9 5 9-5"/></svg>
          <svg v-else viewBox="0 0 24 24"><rect x="4" y="3" width="16" height="6" rx="1.5"/><rect x="4" y="10" width="16" height="5" rx="1.5"/><rect x="4" y="16" width="16" height="5" rx="1.5"/><path d="M7 6h.01M7 12.5h.01M7 18.5h.01M10 6h7M10 12.5h7M10 18.5h7"/></svg>
        </span>
        <svg v-if="features" class="service-feature-art" viewBox="0 0 500 300" aria-hidden="true">
          <defs><linearGradient id="service-art-line" x1="0" y1="1" x2="1" y2="0"><stop stop-color="#b5e600" stop-opacity=".06"/><stop offset="1" stop-color="#eeff50"/></linearGradient><linearGradient id="service-bar" x1="0" y1="1" x2="0" y2="0"><stop stop-color="#0d5c28"/><stop offset="1" stop-color="#b5e600"/></linearGradient></defs>
          <defs><filter id="service-arrow-glow" x="0" y="0" width="510" height="270" filterUnits="userSpaceOnUse"><feGaussianBlur stdDeviation="9" result="blur"/><feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge></filter></defs>
          <path d="M28 243Q312 191 461 36" fill="none" stroke="url(#service-art-line)" stroke-width="8" filter="url(#service-arrow-glow)" stroke-linecap="round"/>
          <rect x="260" y="211" width="34" height="64" rx="5" fill="url(#service-bar)" opacity=".68"/><rect x="305" y="183" width="34" height="92" rx="5" fill="url(#service-bar)" opacity=".78"/><rect x="350" y="151" width="34" height="124" rx="5" fill="url(#service-bar)" opacity=".88"/><rect x="395" y="119" width="34" height="156" rx="5" fill="url(#service-bar)"/>
          <path d="M486 9 473 56 456 39 439 22Z" fill="#d8ff3d" stroke="#b5e600" stroke-width="4" stroke-linejoin="round" filter="url(#service-arrow-glow)"/>
        </svg>
        <ServiceIllustration v-else :icon="service.icon" />
        <h3>{{ service.title }}</h3>
        <p>{{ description }}</p>
        <ul v-if="features">
          <li v-for="feature in features" :key="feature">{{ feature }}</li>
        </ul>
        <span class="service-card-link">{{ link }} <i aria-hidden="true">&rarr;</i></span>
      </a>
    </div>

    <div class="services-project">
      <svg viewBox="0 0 24 24" aria-hidden="true" fill="currentColor">
        <path fill-rule="evenodd" d="M22 2Q12 2 7 10L3 10 1 15l5 1 2 2 1 5 5-2v-4Q22 12 22 2M17 7a2 2 0 1 0-4 0 2 2 0 0 0 4 0M5 18Q2 18 2 22Q6 22 6 19Z"/>
      </svg>
      <div><h3>Have a project in mind?</h3><p>Let’s talk about how we can help you achieve your goals.</p></div>
      <a href="/contact" @click.prevent="emit('contact')">Start a Project <i aria-hidden="true">&rarr;</i></a>
    </div>
  </section>
</template>
