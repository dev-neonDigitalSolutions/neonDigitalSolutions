<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import './WhyChooseUs.css'

const reasons = [
  {
    title: 'One team, from idea to launch',
    heading: 'One team, start to finish',
    description: 'Strategy, design, development, and marketing work together under one roof, so your project keeps moving with one clear point of contact.',
    visualTitle: 'Your whole digital team',
    visualCopy: 'From the first idea to launch day, every specialist is working toward the same goal.',
    stages: ['Plan', 'Create', 'Build', 'Grow'],
    proof: 'One coordinated team, one clear direction',
    icon: 'team',
  },
  {
    title: 'Built around your business',
    heading: 'Made for your goals',
    description: 'We take time to understand your audience, priorities, and day-to-day reality before shaping a solution that fits your business.',
    visualTitle: 'Your goals lead the work',
    visualCopy: 'A practical plan shaped around your customers, your market, and what success means to you.',
    stages: ['Listen', 'Plan', 'Make', 'Improve'],
    proof: 'Thoughtful work with a clear purpose',
    icon: 'target',
  },
  {
    title: 'Works on every screen',
    heading: 'Fast on every phone',
    description: 'We build responsive websites and digital experiences that feel clear, quick, and easy to use wherever your customers find you.',
    visualTitle: 'A better experience everywhere',
    visualCopy: 'Careful design and development help customers move comfortably from first visit to next step.',
    stages: ['Mobile', 'Tablet', 'Desktop'],
    proof: 'Designed for the way people browse today',
    icon: 'screen',
  },
  {
    title: 'Clear, honest pricing',
    heading: 'Know what to expect',
    description: 'You get a clear scope, straightforward communication, and pricing discussed up front, so you can make confident decisions.',
    visualTitle: 'Clarity at every step',
    visualCopy: 'We agree on the work, milestones, and investment together before your project gets underway.',
    stages: ['Scope', 'Timeline', 'Budget'],
    proof: 'No confusing surprises along the way',
    icon: 'check',
  },
  {
    title: 'Support after launch',
    heading: 'Here after launch',
    description: 'Going live is the beginning. We can help your team get comfortable, answer questions, and keep your digital tools moving forward.',
    visualTitle: 'A real team to call on',
    visualCopy: 'Get practical help and ongoing guidance when your team needs a hand after launch.',
    stages: ['Launch', 'Learn', 'Support'],
    proof: 'Help that continues beyond delivery',
    icon: 'support',
  },
  {
    title: 'Results you can measure',
    heading: 'See the progress',
    description: 'We connect the work to meaningful business goals and use useful reporting to understand what is working and where to improve.',
    visualTitle: 'Progress you can follow',
    visualCopy: 'Keep an eye on the signals that matter and use them to make smarter next moves.',
    stages: ['Measure', 'Learn', 'Improve'],
    proof: 'Decisions grounded in useful insights',
    icon: 'growth',
  },
]

const activeIndex = ref(0)
const isPaused = ref(false)
const activeReason = computed(() => reasons[activeIndex.value])
const progressKey = ref(0)
const ROTATION_DELAY = 6000
let rotationTimer
let progressTimer
const reducedMotion = typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches

function stopRotation() {
  window.clearTimeout(rotationTimer)
  window.clearTimeout(progressTimer)
}

function scheduleRotation() {
  stopRotation()
  if (isPaused.value || reducedMotion) return
  progressKey.value += 1
  rotationTimer = window.setTimeout(() => {
    activeIndex.value = (activeIndex.value + 1) % reasons.length
    scheduleRotation()
  }, ROTATION_DELAY)
}

function selectReason(index) {
  activeIndex.value = index
  scheduleRotation()
}

function pauseRotation() {
  isPaused.value = true
  stopRotation()
}

function resumeRotation() {
  isPaused.value = false
  scheduleRotation()
}

onMounted(scheduleRotation)
onUnmounted(stopRotation)
</script>

<template>
  <section id="why-choose-us" class="why-section" aria-labelledby="why-title" @mouseenter="pauseRotation" @mouseleave="resumeRotation" @focusin="pauseRotation" @focusout="resumeRotation">
    <div class="why-layout">
      <div class="why-left">
        <div class="why-intro">
          <span class="why-eyebrow"><i></i> Why Neon</span>
          <h2 id="why-title">Why growing brands<br /><em>choose Neon</em></h2>
          <p>We bring strategy, creativity, and technology together to help businesses build a stronger digital presence and grow with confidence.</p>
        </div>

        <div class="why-options" role="tablist" aria-label="Reasons to choose Neon">
          <button v-for="(reason, index) in reasons" :key="reason.title" :id="`why-tab-${index}`" class="why-option" :class="{ 'is-active': activeIndex === index }" type="button" role="tab" :aria-selected="activeIndex === index" :aria-controls="`why-panel-${index}`" @click="selectReason(index)">
            <span class="why-option-number">{{ String(index + 1).padStart(2, '0') }}</span>
            <span class="why-option-title">{{ reason.title }}</span>
            <span class="why-option-arrow" aria-hidden="true"><svg viewBox="0 0 20 20"><path d="M4 10h11M10 5l5 5-5 5" /></svg></span>
            <span v-if="activeIndex === index" :key="progressKey" class="why-option-progress"></span>
          </button>
        </div>

        <a class="why-cta" href="#quick-links">Let’s talk about your goals <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></a>
      </div>

      <Transition name="why-panel" mode="out-in">
        <article :id="`why-panel-${activeIndex}`" :key="activeIndex" class="why-panel" role="tabpanel" :aria-labelledby="`why-tab-${activeIndex}`" tabindex="0">
          <div class="why-panel-copy">
            <span class="why-panel-icon" aria-hidden="true">
              <svg v-if="activeReason.icon === 'team'" viewBox="0 0 24 24"><circle cx="9" cy="8" r="3"/><path d="M3.5 19v-1.5A5.5 5.5 0 0 1 9 12a5.5 5.5 0 0 1 5.5 5.5V19M16 5.5a3 3 0 0 1 0 5.8M17 13a4.5 4.5 0 0 1 3.5 4.4V19"/></svg>
              <svg v-else-if="activeReason.icon === 'target'" viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5"/><circle cx="12" cy="12" r="4.5"/><circle cx="12" cy="12" r="1"/></svg>
              <svg v-else-if="activeReason.icon === 'screen'" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="13" rx="2"/><path d="M8 21h8m-4-4v4"/></svg>
              <svg v-else-if="activeReason.icon === 'check'" viewBox="0 0 24 24"><path d="M12 3 20 6v5.5c0 4.7-3.2 7.8-8 9.5-4.8-1.7-8-4.8-8-9.5V6l8-3Z"/><path d="m8.5 12 2.3 2.3 4.8-5"/></svg>
              <svg v-else-if="activeReason.icon === 'support'" viewBox="0 0 24 24"><path d="M4 13v-2a8 8 0 0 1 16 0v2M4 13H3v4h4v-4H4Zm16 0h1v4h-4v-4h3ZM17 19a5 5 0 0 1-5 2h-1"/></svg>
              <svg v-else viewBox="0 0 24 24"><path d="M4 17 10 11l4 4 6-8M15 7h5v5"/></svg>
            </span>
            <h3>{{ activeReason.heading }}</h3>
            <p>{{ activeReason.description }}</p>
          </div>
          <div class="why-panel-visual">
            <div class="why-visual-heading"><span class="why-visual-mark">✦</span><span>{{ activeReason.visualTitle }}</span></div>
            <p>{{ activeReason.visualCopy }}</p>
            <div class="why-stage-list" aria-label="How we work">
              <template v-for="(stage, index) in activeReason.stages" :key="stage"><span class="why-stage"><i>{{ String(index + 1).padStart(2, '0') }}</i>{{ stage }}</span><b v-if="index < activeReason.stages.length - 1" aria-hidden="true">—</b></template>
            </div>
          </div>
          <div class="why-proof"><span aria-hidden="true">✓</span>{{ activeReason.proof }}</div>
        </article>
      </Transition>
    </div>
  </section>
</template>
