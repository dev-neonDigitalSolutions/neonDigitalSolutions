<script setup>
import './ServicesOverview.css'

defineProps({ items: { type: Array, required: true } })
const emit = defineEmits(['select'])
</script>

<template>
  <section id="our-services" class="services-overview" aria-labelledby="services-overview-title">
    <header class="services-overview-intro">
      <span class="services-overview-label"><i></i> Our Services</span>
      <h2 id="services-overview-title">Turning Ideas Into<br /><em>Digital Success.</em></h2>
      <p>From strategy to execution, we offer complete digital solutions<br class="services-intro-break" /> to help your business grow.</p>
    </header>

    <div class="services-card-grid">
      <a
        class="service-card service-card-featured"
        :href="'/services/' + items[0].destination.slug"
        @click.prevent="emit('select', items[0].destination)"
      >
        <span class="service-card-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="m3 10 13-5v14L3 14v-4Z"/><path d="M7 15l2 5h4l-2-4M19 9a4 4 0 0 0 0 6"/></svg>
        </span>
        <svg class="service-feature-art" viewBox="0 0 500 300" aria-hidden="true">
          <defs><linearGradient id="service-art-line" x1="0" y1="1" x2="1" y2="0"><stop stop-color="#b5e600" stop-opacity=".06"/><stop offset="1" stop-color="#b5e600"/></linearGradient><linearGradient id="service-bar" x1="0" y1="1" x2="0" y2="0"><stop stop-color="#0d5c28"/><stop offset="1" stop-color="#b5e600"/></linearGradient></defs>
          <defs><filter id="service-arrow-glow" x="200" y="0" width="310" height="270" filterUnits="userSpaceOnUse"><feGaussianBlur stdDeviation="9" result="blur"/><feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge></filter></defs>
          <path d="M27 238C133 236 175 207 235 174S358 111 461 42" fill="none" stroke="url(#service-art-line)" stroke-width="5" stroke-linecap="round"/>
          <rect x="260" y="211" width="34" height="64" rx="5" fill="url(#service-bar)" opacity=".68"/><rect x="305" y="183" width="34" height="92" rx="5" fill="url(#service-bar)" opacity=".78"/><rect x="350" y="151" width="34" height="124" rx="5" fill="url(#service-bar)" opacity=".88"/><rect x="395" y="119" width="34" height="156" rx="5" fill="url(#service-bar)"/>
          <path d="M243 224C306 191 352 155 388 116 409 93 430 69 456 39" fill="none" stroke="#b5e600" stroke-width="10" stroke-linecap="round" filter="url(#service-arrow-glow)"/>
          <path d="M486 9 473 56 456 39 439 22Z" fill="#d8ff3d" stroke="#b5e600" stroke-width="4" stroke-linejoin="round" filter="url(#service-arrow-glow)"/>
        </svg>
        <div class="service-card-copy">
          <h3>{{ items[0].title }}</h3>
          <p>Reach the right audience with result-driven marketing strategies.</p>
          <span class="service-card-link">Learn More <i aria-hidden="true">→</i></span>
        </div>
      </a>

      <a
        v-for="item in items.slice(1)"
        :key="item.number"
        class="service-card"
        :href="'/services/' + item.destination.slug"
        @click.prevent="emit('select', item.destination)"
      >
        <span class="service-card-icon" aria-hidden="true">
          <svg v-if="item.icon === 'code'" viewBox="0 0 24 24"><path d="m8 7-5 5 5 5M16 7l5 5-5 5M14 4l-4 16"/></svg>
          <svg v-else-if="item.icon === 'layers'" viewBox="0 0 24 24"><path d="M12 3a9 9 0 1 0 0 18h1.2a2.2 2.2 0 0 0 1.5-3.8 1.7 1.7 0 0 1 1.2-3h1.3A3.8 3.8 0 0 0 21 10.4C21 6.3 17 3 12 3Z"/><circle cx="7.5" cy="11" r="1"/><circle cx="10" cy="7.5" r="1"/><circle cx="15" cy="8" r="1"/></svg>
          <svg v-else-if="item.icon === 'screen'" viewBox="0 0 24 24"><path d="m12 3 9 5-9 5-9-5 9-5ZM3 12l9 5 9-5M3 16l9 5 9-5"/></svg>
          <svg v-else viewBox="0 0 24 24"><rect x="4" y="3" width="16" height="6" rx="1.5"/><rect x="4" y="10" width="16" height="5" rx="1.5"/><rect x="4" y="16" width="16" height="5" rx="1.5"/><path d="M7 6h.01M7 12.5h.01M7 18.5h.01M10 6h7M10 12.5h7M10 18.5h7"/></svg>
        </span>
        <div class="service-card-copy">
          <h3>{{ item.title }}</h3>
          <p>{{ item.description }}</p>
        </div>
        <span class="service-card-arrow" aria-hidden="true">→</span>
      </a>
    </div>

    <div class="services-all-wrap">
      <span></span><a href="#our-services">View All Services <i aria-hidden="true">→</i></a><span></span>
    </div>
  </section>
</template>
