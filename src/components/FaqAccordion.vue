<script setup>
import { ref, useId } from 'vue'

defineProps({ questions: { type: Array, required: true } })
const id = useId()
const openIndex = ref(null)

function toggle(index) {
  openIndex.value = openIndex.value === index ? null : index
}
</script>

<template>
  <div class="faq-accordion">
    <div v-for="(item, index) in questions" :key="item.question" class="faq-item" :class="{ expanded: openIndex === index }">
      <h3>
        <button type="button" :aria-expanded="openIndex === index" :aria-controls="id + '-' + index" @click="toggle(index)">
          <span class="number" aria-hidden="true">{{ String(index + 1).padStart(2, '0') }}</span>
          {{ item.question }}
          <span class="toggle" aria-hidden="true"></span>
        </button>
      </h3>
      <div :id="id + '-' + index" class="answer" :inert="openIndex !== index">
        <div><p>{{ item.answer }}</p></div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.faq-accordion {
  --ease: cubic-bezier(.22,.8,.25,1);
  --inset: clamp(16px, 1.6vw, 24px);
  display: grid;
  align-content: start;
  gap: 12px;
  min-width: 0;
}
.faq-item {
  background: rgba(10,28,19,.86);
  border: 1px solid rgba(190,222,197,.14);
  border-radius: 18px;
  transition: background-color .3s, border-color .3s;
}
.faq-item:hover { border-color: rgba(181,230,0,.42) }
.faq-item.expanded { background-color: #10291c; border-color: rgba(181,230,0,.65) }
h3 { margin: 0 }
button {
  display: grid;
  grid-template-columns: 24px 1fr 36px;
  align-items: center;
  gap: 14px;
  width: 100%;
  padding: 18px var(--inset);
  border: 0;
  border-radius: inherit;
  background: transparent;
  color: var(--color-white);
  text-align: left;
  font: 650 17px/1.4 'DM Sans', sans-serif;
  cursor: pointer;
}
button:focus-visible { outline: 2px solid var(--color-primary); outline-offset: 3px; border-radius: 18px }
.number { font: 600 13px monospace; color: #99af9f }
.expanded .number { color: var(--color-primary) }
.toggle {
  display: grid;
  place-items: center;
  height: 36px;
  border-radius: 50%;
  background: rgba(181,230,0,.08);
  color: var(--color-primary);
  transition: transform .4s var(--ease), background-color .25s, color .25s;
}
.toggle::before, .toggle::after {
  content: '';
  grid-area: 1/1;
  width: 14px;
  height: 2px;
  background: currentColor;
  border-radius: 2px;
}
.toggle::after { transform: rotate(90deg); transition: transform .4s var(--ease) }
.expanded .toggle { transform: rotate(180deg); background: var(--color-primary); color: #07110d }
.expanded .toggle::after { transform: rotate(0) }
.answer {
  display: grid;
  grid-template-rows: 0fr;
  opacity: 0;
  transition: grid-template-rows .4s var(--ease), opacity .2s ease;
}
.expanded .answer { grid-template-rows: 1fr; opacity: 1; transition-delay: 0s, .06s }
.answer > div { min-height: 0; overflow: hidden }
.answer p {
  margin: 0;
  padding: 0 calc(var(--inset) + 50px) 22px calc(var(--inset) + 38px);
  color: #c2d2c6;
  font-size: 16px;
  line-height: 1.65;
  transform: translateY(-6px);
  transition: transform .4s var(--ease);
}
.expanded p { transform: translateY(0) }
@media(max-width: 600px) {
  button { grid-template-columns: 1fr 32px; font-size: 16px; padding-block: 16px }
  .toggle { height: 32px }
  .number { display: none }
  .answer p { padding: 0 var(--inset) 18px; font-size: 15px }
}
@media(prefers-reduced-motion: reduce) {
  .faq-item, .toggle, .toggle::after, .answer, .answer p { transition: none }
}
</style>
