<script setup>
import TrustedBrands from './TrustedBrands.vue'

defineEmits(['contact', 'works'])

const clients = [
  { name: 'Shithilota', file: 'shithilota.png', mark: 'shithilota' },
  { name: 'EK International', file: 'ek_international.png', mark: 'ek' },
  { name: 'PIISC', file: 'piisc-transparent.png' },
  { name: 'Gadget Tango', file: 'gadget-transparent.png', mark: 'gadget' },
]
</script>

<template>
  <section id="home" class="agency-hero" aria-labelledby="hero-title">
    <div class="hero-inner">
      <div class="hero-badge"><span aria-hidden="true"></span>Strategy &middot; Design &middot; Technology &middot; Marketing</div>
      <h1 id="hero-title">We Build Digital Experiences <span>That Grow Businesses.</span></h1>
      <p>Strategic digital marketing, high-performing websites, and creative solutions designed to turn your business goals into measurable results.</p>
      <div class="hero-links">
        <a class="project-link" href="/contact" @click.prevent="$emit('contact')">
          Start a Project
          <svg width="18" height="18" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M4 16 16 4M5 4h11v11"/></svg>
        </a>
        <a href="/works" @click.prevent="$emit('works')">View Our Work</a>
      </div>
      <TrustedBrands v-if="clients.length" :clients="clients" />
    </div>
  </section>
</template>

<style scoped>
.agency-hero {
  position: relative;
  isolation: isolate;
  padding: clamp(64px, 7.5vw, 120px) var(--page-edge) clamp(48px, 5vw, 80px);
  color: var(--agency-white);
  font-family: var(--agency-font);
  text-align: center;
}
.agency-hero::before {
  content: '';
  position: absolute;
  inset: -96px 0 0;
  z-index: -1;
  background: radial-gradient(circle, rgb(193 240 0 / 12%) .8px, transparent 1px) center / 24px 24px,
    radial-gradient(ellipse 62% 54% at 50% 40%, #0c3924, transparent), var(--agency-bg);
  mask-image: linear-gradient(black 93%,transparent);
}
.hero-inner { max-width: 1320px; margin: auto }
.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 14px;
  background: var(--agency-surface);
  border: 1px solid #709334;
  border-radius: 999px;
  padding: 10px 22px;
  font-size: clamp(12px,1.2vw,15px);
  font-weight: 600;
}
.hero-badge span {
  width: 10px;
  height: 10px;
  flex: none;
  background: var(--agency-lime);
  border-radius: 50%;
  animation: ripple 1.2s ease-out infinite;
}
@keyframes ripple {
  from { box-shadow: 0 0 0 0 rgb(193 240 0 / 42%) }
  to { box-shadow: 0 0 0 8px transparent }
}
#hero-title {
  max-width: none;
  margin: 32px auto 0;
  color: inherit;
  font: 900 clamp(52px,5vw,72px)/1.08 var(--agency-font);
  letter-spacing: -.045em;
  text-wrap: balance;
}
#hero-title span { display: block; font-size: 1.11em; color: var(--agency-lime) }
.hero-inner > p {
  max-width: 820px;
  margin: 24px auto 0;
  color: #b5c2b8;
  font: 400 clamp(18px,1.53vw,22px)/1.6 var(--agency-font);
  text-wrap: balance;
}
.hero-links { display: flex; justify-content: center; gap: 16px; margin-top: 36px }
.hero-links a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  min-height: 60px;
  padding: 0 36px;
  border-radius: 16px;
  border: 1px solid var(--agency-lime);
  color: inherit;
  font-size: 16px;
  font-weight: 700;
  transition: background-color .24s;
}
.hero-links a:hover { background: var(--agency-surface) }
.hero-links .project-link { background: var(--agency-lime); color: var(--agency-bg) }
.hero-links .project-link:hover { background: #d2ff32 }
@media(min-width:1200px) { .agency-hero { padding-top: clamp(96px,7.5vw,120px) } }
@media(max-width:1024px) {
  #hero-title { font-size: clamp(38px,7.3vw,56px) }
  .hero-inner > p { font-size: clamp(16px,2.35vw,18px) }
}
@media(max-width:760px) {
  #hero-title span { display: inline; font-size: inherit }
  #hero-title { margin-top: 24px }
  .hero-badge { gap: 9px; padding: 9px 12px; font-size: clamp(10px,3.1vw,13px) }
}
@media(max-width:500px) {
  .hero-links { flex-direction: column; margin-top: 28px }
  .hero-links a { min-height: 54px }
}
@media(prefers-reduced-motion:no-preference) {
  .hero-inner > * { animation: enter .48s ease-out backwards }
  #hero-title { animation-delay: 50ms }
  .hero-inner > p { animation-delay: 100ms }
  .hero-links { animation-delay: 150ms }
  .trusted-brands { animation-delay: 200ms }
}
@keyframes enter { from { opacity: 0; transform: translateY(10px) } }
@media(prefers-reduced-motion:reduce) { .hero-badge span { animation:none } }
</style>
