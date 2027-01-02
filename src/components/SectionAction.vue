<script setup>
defineProps({ href: { type: String, required: true } })
defineEmits(['navigate'])
</script>

<template>
  <div class="section-action">
    <a :href="href" @click.prevent="$emit('navigate')">
      <slot />
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M3 12h17m-7-7 7 7-7 7"/>
      </svg>
    </a>
  </div>
</template>

<style scoped>
.section-action {
  display: flex;
  align-items: center;
  justify-content: center;
  width: min(100%, 750px);
  gap: clamp(12px, 4vw, 35px);
  margin: clamp(32px, 4vw, 48px) auto 0;
}
.section-action::before, .section-action::after {
  content: '';
  flex: 1;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--agency-lime));
}
.section-action::after { transform: scaleX(-1) }
.section-action a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 13px;
  min-height: 45px;
  padding: 0 25px;
  border-radius: 999px;
  background: var(--agency-lime);
  color: var(--agency-bg);
  font: 700 clamp(14px, 2vw, 16px)/1.3 var(--agency-font);
}
.section-action a:is(:hover, :focus-visible) {
  background: #d6ff32;
  box-shadow: 0 5px 20px #c1f00029;
}
@media (prefers-reduced-motion: no-preference) {
  a { transition: background-color .25s, box-shadow .25s }
  svg { transition: transform .25s }
  a:is(:hover, :focus-visible) svg { transform: translateX(4px) }
}
</style>
