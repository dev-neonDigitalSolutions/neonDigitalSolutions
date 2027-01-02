<script setup>
import { computed, ref, onUnmounted } from 'vue'
import './PartnershipSection.css'

const school = { name: 'Humayun Ahmed', company: 'Peace International School & College', initials: 'HA' }
const travel = { name: 'Rohani Faruque', company: 'EK International', initials: 'RF' }
const stories = [
  {
    client: travel,
    comment: 'When someone visits EK International for the first time, they often have a very specific question about a visa or their travel plans. I wanted our website to give them a clear idea of how we could help before they picked up the phone.',
    praise: 'Neon got that first conversation right.',
    closing: 'I love how the team organized our guidance and put the call option right where visitors need it. The website feels like a warm introduction to our team.',
  },
  {
    client: school,
    comment: 'I kept thinking about a parent looking at our school for the first time. Where would they find the admissions information? Could they get a feel for school life and know who to contact with questions?',
    praise: 'Neon designed the website with those parents in mind.',
    closing: 'The gallery gives families a glimpse into our school, and the notices and academic information are easy to find. I am especially pleased with how welcoming the whole site feels.',
  },
  {
    client: school,
    comment: 'A school website needs attention long after launch. An admissions notice changes, a new event poster goes up, and suddenly we have a whole gallery of photos to share with families.',
    praise: 'My favorite part is how much control Neon gave our staff.',
    closing: 'We can manage all of those updates from one dashboard, right down to choosing which posters appear on the site. I appreciate the thought the team put into the small tasks we handle every week.',
  },
]

const mobile = window.matchMedia('(max-width: 760px)')
const count = ref(mobile.matches ? 1 : 2)
const start = ref(0)
const last = computed(() => Math.max(0, stories.length - count.value))
function resize() {
  count.value = mobile.matches ? 1 : 2
  start.value = Math.min(start.value, last.value)
}
mobile.addEventListener('change', resize)
onUnmounted(() => mobile.removeEventListener('change', resize))

function move(direction) {
  const next = start.value + direction * count.value
  start.value = direction > 0
    ? (start.value === last.value ? 0 : Math.min(next, last.value))
    : (start.value === 0 ? last.value : Math.max(0, next))
}
</script>

<template>
  <section id="testimonials" class="partnership-section" aria-labelledby="partnership-title" aria-roledescription="carousel">
    <header class="story-heading">
      <span class="home-section-label">Testimonials</span>
      <h2 id="partnership-title">What our <em>clients say</em></h2>
    </header>
    <div class="story-window">
      <div class="story-track" :style="{ '--count': count, '--start': start }">
        <article v-for="(story, i) in stories" :key="story.comment" class="story-card"
          :inert="i < start || i >= start + count">
          <div class="review-label"><span aria-hidden="true">&ldquo;</span> Draft review</div>
          <p>{{ story.comment }} <strong>{{ story.praise }}</strong></p>
          <p>{{ story.closing }}</p>
          <div class="story-person">
            <span aria-hidden="true">{{ story.client.initials }}</span>
            <div><strong>{{ story.client.name }}</strong><small>{{ story.client.company }}</small></div>
          </div>
        </article>
      </div>
    </div>
    <div class="story-controls" v-if="last">
      <button type="button" aria-label="Previous reviews" @click="move(-1)">←</button>
      <span aria-live="polite" aria-atomic="true">{{ start + 1 }}<template v-if="count > 1">–{{ start + count }}</template> of {{ stories.length }}</span>
      <button type="button" aria-label="Next reviews" @click="move(1)">→</button>
    </div>
  </section>
</template>
