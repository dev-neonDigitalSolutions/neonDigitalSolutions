<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import './WhyChooseUs.css'

const reasons = [
  {
    number: '01', label: 'CREATIVITY', title: 'Creative Ideas. Meaningful Impact.',
    description: 'We combine strategic thinking with fresh creative ideas to build memorable brands, engaging content, and digital experiences that help your business stand out.',
    tags: ['STRATEGY-FIRST', 'BRAND-FOCUSED', 'PURPOSE-DRIVEN DESIGN'], icon: 'target',
  },
  {
    number: '02', label: 'EXPERTISE', title: 'Everything Digital, Under One Roof.',
    description: 'Our multidisciplinary expertise brings digital marketing, web development, creative design, and software solutions together to deliver a consistent digital experience for your business.',
    tags: ['DIGITAL MARKETING', 'WEB & SOFTWARE', 'CREATIVE SOLUTIONS'], icon: 'team',
  },
  {
    number: '03', label: 'BUSINESS-FOCUSED', title: 'Solutions Built Around Your Business.',
    description: 'Every business has different goals. We understand your needs and create tailored digital solutions that solve real challenges and support sustainable growth.',
    tags: ['YOUR GOALS FIRST', 'TAILORED SOLUTIONS', 'MEASURABLE PROGRESS'], icon: 'check',
  },
  {
    number: '04', label: 'PARTNERSHIP', title: 'Your Growth Is Our Priority.',
    description: 'We believe great results come from great collaboration. From the first conversation to ongoing support, we stay focused on delivering quality work and building lasting partnerships.',
    tags: ['CLEAR COMMUNICATION', 'RELIABLE SUPPORT', 'LONG-TERM VALUE'], icon: 'heart',
  },
]

const activeIndex = ref(0)
const cards = ref([])
let observer

onMounted(() => {
  observer = new IntersectionObserver((entries) => {
    const visible = entries.filter((entry) => entry.isIntersecting)
    if (!visible.length) return
    visible.sort((a, b) => Math.abs(a.boundingClientRect.top + a.boundingClientRect.height / 2 - window.innerHeight / 2) - Math.abs(b.boundingClientRect.top + b.boundingClientRect.height / 2 - window.innerHeight / 2))
    activeIndex.value = Number(visible[0].target.dataset.reasonIndex)
    visible.forEach((entry) => entry.target.classList.add('is-revealed'))
  }, { rootMargin: '-18% 0px -18% 0px', threshold: 0.2 })
  cards.value.forEach((card) => observer.observe(card))
})

onUnmounted(() => observer?.disconnect())
</script>

<template>
  <section id="why-choose-us" class="why-section" aria-labelledby="why-title">
    <div class="why-layout">
      <aside class="why-intro">
        <span class="why-eyebrow">WHY CHOOSE NEON</span>
        <h2 id="why-title">More Than Services.<br /><em>A Partner in Your Growth.</em></h2>
        <p>From building your digital presence to growing your audience, we bring strategy, technology, and creativity together to help your business move forward.</p>
        <div class="why-progress" aria-label="Reasons to choose Neon Digital Solutions">
          <span>SCROLL TO EXPLORE</span>
          <strong>{{ reasons[activeIndex].number }} <i>—</i> 04</strong>
          <div class="why-progress-track"><i :style="{ transform: `scaleY(${(activeIndex + 1) / reasons.length})` }"></i></div>
        </div>
      </aside>

      <div class="why-reasons">
        <article v-for="(reason, index) in reasons" :key="reason.number" ref="cards" class="why-reason" :data-reason-index="index">
          <div class="why-reason-top">
            <span class="why-number">{{ reason.number }}</span>
            <svg v-if="reason.icon === 'target'" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="8.5"/><circle cx="12" cy="12" r="4.5"/><circle cx="12" cy="12" r="1"/></svg>
            <svg v-else-if="reason.icon === 'team'" viewBox="0 0 24 24" aria-hidden="true"><circle cx="9" cy="8" r="3"/><path d="M3.5 19v-1.5A5.5 5.5 0 0 1 9 12a5.5 5.5 0 0 1 5.5 5.5V19M16 5.5a3 3 0 0 1 0 5.8M17 13a4.5 4.5 0 0 1 3.5 4.4V19"/></svg>
            <svg v-else-if="reason.icon === 'check'" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3 20 6v5.5c0 4.7-3.2 7.8-8 9.5-4.8-1.7-8-4.8-8-9.5V6l8-3Z"/><path d="m8.5 12 2.3 2.3 4.8-5"/></svg>
            <svg v-else viewBox="0 0 24 24" aria-hidden="true"><path d="M20.8 8.8c0 5.1-8.8 11-8.8 11s-8.8-5.9-8.8-11a4.8 4.8 0 0 1 8.8-2.6 4.8 4.8 0 0 1 8.8 2.6Z"/><path d="M8.5 11.5h7"/></svg>
            <span class="why-category">{{ reason.label }}</span>
          </div>
          <h3>{{ reason.title }}</h3>
          <div class="why-rule"></div>
          <p>{{ reason.description }}</p>
          <ul><li v-for="tag in reason.tags" :key="tag">{{ tag }}</li></ul>
        </article>
      </div>
    </div>
  </section>
</template>
