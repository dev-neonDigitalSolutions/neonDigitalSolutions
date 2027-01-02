<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import './WhyChooseUs.css'

const reasons = [
  {
    title: 'Strategy Before Execution',
    heading: 'Start with a clear plan',
    description: 'Every project starts with your business goals and a clear plan.',
    visualTitle: 'What success looks like',
    visualCopy: 'We identify who you want to reach, what you want them to do and how we?ll measure progress.',
    stages: ['Goals', 'Audience', 'Plan'],
    proof: 'A shared direction before work begins',
    icon: 'target',
  },
  {
    title: 'Design Meets Technology',
    heading: 'From design to working screens',
    description: 'Creative design and solid development working together.',
    visualTitle: 'Design in practice',
    visualCopy: 'Our designers and developers test layouts, navigation and forms together on phones, tablets and desktops.',
    stages: ['Design', 'Build', 'Test'],
    proof: 'A consistent experience across devices',
    icon: 'screen',
  },
  {
    title: 'End-to-End Solutions',
    heading: 'One team from idea to launch',
    description: 'Marketing, design and development under one roof.',
    visualTitle: 'A connected launch',
    visualCopy: 'We coordinate your website, campaign visuals and messaging so customers see the same offer from the first ad to the final click.',
    stages: ['Plan', 'Create', 'Launch'],
    proof: 'One point of contact for the whole project',
    icon: 'team',
  },
  {
    title: 'Transparent Communication',
    heading: 'Know what?s happening next',
    description: 'Clear expectations, regular updates and true collaboration.',
    visualTitle: 'A project you can follow',
    visualCopy: 'We agree on milestones up front, share work in progress and make time for your feedback before each major decision.',
    stages: ['Agree', 'Review', 'Refine'],
    proof: 'You know what?s ready and what needs your input',
    icon: 'support',
  },
  {
    title: 'Results-Focused Approach',
    heading: 'Measure what matters',
    description: 'Solutions that deliver meaningful, measurable outcomes.',
    visualTitle: 'From numbers to decisions',
    visualCopy: 'We track actions such as enquiries, bookings or purchases and use what we learn to improve your site and campaigns.',
    stages: ['Measure', 'Learn', 'Improve'],
    proof: 'Progress measured against your goals',
    icon: 'growth',
  },
  {
    title: 'Built for Long-Term Growth',
    heading: 'Room to grow after launch',
    description: 'Scalable, reliable solutions that evolve with your business.',
    visualTitle: 'Ready for the next step',
    visualCopy: 'We plan for new products, more visitors and changing workflows so your team can expand the site as your business grows.',
    stages: ['Launch', 'Support', 'Expand'],
    proof: 'A foundation you can keep building on',
    icon: 'check',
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
          <span class="home-section-label">Why Neon</span>
          <h2 id="why-title">More Than an Agency.<br /><em>Your Growth Partner.</em></h2>
          <p>We combine strategy, creativity and technology to build digital solutions that drive real business results.</p>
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
