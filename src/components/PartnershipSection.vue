<script setup>
import { computed, ref, onUnmounted, useId } from 'vue'
import { clients } from '../data/clients.js'
import './PartnershipSection.css'

const id = useId()
const stories = [
  {
    name: 'Monira Moni', brand: 'Shithilota', project: 'Fashion Store',
    comment: 'I wanted our sarees to be the first thing people noticed. Neon gave the collection room to shine. I especially love how shoppers can save a favorite and come back to it later.',
  },
  {
    name: 'Humayun Ahmed', brand: 'PIISC', project: 'School Website',
    comment: 'Neon kept parents in mind throughout the design. Families can find admissions information and school notices quickly, and the gallery gives them a real feel for school life.',
  },
  {
    name: 'Shamim Ahmed', brand: 'Gadget Tango', project: 'Electronics Store',
    comment: 'We sell everything from phones to small accessories. Neon made the store easy to browse, and I love that customers can find a deal and check delivery options in the same visit.',
  },
  {
    name: 'Rohani Faruque', brand: 'EK International', project: 'Visa & Travel',
    comment: 'Our visitors often have a specific visa question. Neon organized our travel guidance so people can read about their options and call us right when they need a little help.',
  },
  {
    name: 'Humayun Ahmed', brand: 'PIISC', project: 'School CMS',
    comment: 'My favorite part is how much control Neon gave our staff. We can publish notices, update admissions information and change gallery photos from one dashboard.',
  },
].map(story => ({
  ...story,
  client: clients.find(client => client.name === story.brand),
  initials: story.name.split(' ').map(word => word[0]).join(''),
}))

const phone = window.matchMedia('(max-width: 760px)')
const tablet = window.matchMedia('(max-width: 1120px)')
const visibleCount = () => phone.matches ? 1 : tablet.matches ? 2 : 3
const count = ref(visibleCount())
const start = ref(0)
const positions = computed(() => stories.length - count.value + 1)
function resize() {
  count.value = visibleCount()
  start.value = Math.min(start.value, positions.value - 1)
}
for (const query of [phone, tablet]) query.addEventListener('change', resize)
onUnmounted(() => {
  for (const query of [phone, tablet]) query.removeEventListener('change', resize)
})

function move(direction) {
  start.value = (start.value + direction + positions.value) % positions.value
}
let touchX
function swipe(event) {
  const distance = touchX - event.changedTouches[0].clientX
  if (Math.abs(distance) > 50) move(Math.sign(distance))
}
</script>

<template>
  <section id="testimonials" class="partnership-section" aria-labelledby="partnership-title" aria-roledescription="carousel">
    <svg width="0" height="0" class="story-defs" aria-hidden="true">
      <filter :id="id + '-ink'" color-interpolation-filters="sRGB">
        <feColorMatrix values="0 0 0 0 1  0 0 0 0 1  0 0 0 0 1  0 0 5 0 -2.7" />
      </filter>
    </svg>
    <header class="story-heading reveal" data-reveal>
      <span class="home-section-label">Client Testimonials</span>
      <h2 id="partnership-title">Authentic Customer <em>Experiences.</em></h2>
      <p>Hear from the brands and business owners who have worked with us.</p>
    </header>
    <div class="story-carousel" @keydown.left.prevent="move(-1)" @keydown.right.prevent="move(1)">
      <button v-for="direction in [-1, 1]" :key="direction" type="button" class="story-arrow"
        :class="{ next: direction === 1 }" :aria-label="direction === 1 ? 'Next reviews' : 'Previous reviews'" @click="move(direction)">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 12h18m-8-8 8 8-8 8"/></svg>
      </button>
      <div class="story-window" @touchstart.passive="touchX = $event.touches[0].clientX" @touchend.passive="swipe">
        <div class="story-track" :style="{ '--count': count, '--start': start }">
          <article v-for="(story, i) in stories" :key="story.project" class="story-card" :inert="i < start || i >= start + count">
            <div class="story-top">
              <svg viewBox="0 0 40 32" aria-hidden="true"><path d="M0 31V18Q0 2 16 0v6Q8 8 8 16h8v15Zm22 0V18Q22 2 38 0v6q-8 2-8 10h8v15Z"/></svg>
            </div>
            <blockquote>&ldquo;{{ story.comment }}&rdquo;</blockquote>
            <div class="story-stars" aria-hidden="true">
              <svg v-for="star in 5" :key="star" viewBox="0 0 24 24"><path d="m12 2 3 6.6 7.3.8-5.4 5 1.5 7.1-6.4-3.6-6.4 3.6 1.5-7.1-5.4-5 7.3-.8Z"/></svg>
            </div>
            <div class="story-person">
              <span class="story-avatar" aria-hidden="true">{{ story.initials }}</span>
              <div><strong>{{ story.name }}</strong><small>{{ story.project }}</small></div>
              <div class="story-brand">
                <img :src="'/images/clients_logo/' + story.client.file" alt="" decoding="async"
                  :style="story.client.mark === 'shithilota' ? { filter: 'url(#' + id + '-ink)' } : null" />
                {{ story.brand }}
              </div>
            </div>
          </article>
        </div>
      </div>
      <div class="story-dots">
        <button v-for="n in positions" :key="n" type="button" :aria-label="'Show reviews starting with ' + stories[n - 1].project"
          :aria-pressed="start === n - 1" @click="start = n - 1"></button>
      </div>
      <span class="sr-only" aria-live="polite">Reviews {{ start + 1 }} to {{ start + count }} of {{ stories.length }}</span>
    </div>
    <p class="story-note">Sample reviews and ratings. Client approval is pending.</p>
  </section>
</template>
