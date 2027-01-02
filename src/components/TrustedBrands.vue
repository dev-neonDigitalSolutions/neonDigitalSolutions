<script setup>
import { onMounted, onUnmounted, ref, useId } from 'vue'

defineProps({ clients: { type: Array, required: true } })
const id = useId()
const viewport = ref(null)
const track = ref(null)
const copies = ref(1)
const duration = ref(0)
const pixelsPerSecond = 40
let observer

function measure() {
  const width = track.value.firstElementChild.getBoundingClientRect().width
  if (!width) return
  duration.value = width / pixelsPerSecond
  copies.value = Math.ceil(viewport.value.clientWidth / width) + 1
}

onMounted(() => {
  observer = new ResizeObserver(measure)
  observer.observe(viewport.value)
  observer.observe(track.value.firstElementChild)
})
onUnmounted(() => observer.disconnect())
</script>

<template>
  <section class="trusted-brands" :aria-labelledby="id">
    <h2 :id="id">Trusted by the brands we work with</h2>
    <!-- Retain the existing white mark extracted from Shithilota's warm background. -->
    <svg width="0" height="0" aria-hidden="true" style="position:absolute">
      <filter :id="id + '-mark'" color-interpolation-filters="sRGB">
        <feColorMatrix values="0 0 0 0 1
                               0 0 0 0 1
                               0 0 0 0 1
                               0 0 5 0 -2.7" />
      </filter>
    </svg>
    <div ref="viewport" class="brand-window">
      <div ref="track" class="brand-track" :style="{ '--duration': duration + 's' }">
        <ul v-for="copy in copies" :key="copy" :aria-hidden="copy !== 1">
          <li v-for="client in clients" :key="client.name">
            <span class="mark" :class="client.mark">
              <img :style="client.mark === 'shithilota' ? { filter: 'url(#' + id + '-mark)' } : null" :src="'/images/clients_logo/' + client.file" :alt="client.name + ' logo'" decoding="async" />
              <img v-if="client.mark === 'shithilota'" class="original" :src="'/images/clients_logo/' + client.file" alt="" decoding="async" />
            </span>
            <span aria-hidden="true">{{ client.name }}</span>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>

<style scoped>
.trusted-brands {
  --muted: #b5c2b8;
  --size: 40px;
  --space: 24px;
  padding: 32px 0 40px;
  color: var(--muted);
  font-family: var(--agency-font);
}
h2 {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 24px;
  margin: 0 0 32px;
  font: 500 14px/1.5 var(--agency-font);
  letter-spacing: .15em;
  text-transform: uppercase;
  text-align: center;
  text-wrap: balance;
  color: inherit;
}
h2::before, h2::after {
  content: '';
  height: 1px;
  flex: 0 1 clamp(120px,11vw,160px);
  background: linear-gradient(90deg,transparent,#819685);
}
h2::after { transform: rotate(180deg) }
.brand-window {
  min-width: 0;
  overflow: hidden;
  mask-image: linear-gradient(90deg,transparent,#000 6%,#000 94%,transparent);
}
.brand-track, ul, li { display: flex; align-items: center }
ul {
  flex: none;
  margin: 0;
  padding: 0;
  list-style: none;
  animation: scroll-left var(--duration) linear infinite;
}
@keyframes scroll-left { to { transform: translateX(-100%) } }
li {
  position: relative;
  height: 64px;
  gap: 14px;
  padding-inline: var(--space);
  color: #9cac9f;
  font-size: 16px;
  font-weight: 600;
  white-space: nowrap;
  transition: color .35s ease;
}
li::before {
  content: '';
  position: absolute;
  left: 0;
  height: 32px;
  width: 1px;
  background: rgb(181 194 184 / 12%);
}
li::after {
  content: '';
  position: absolute;
  inset: auto 3% 0;
  height: 18px;
  background: radial-gradient(ellipse at bottom, rgb(193 240 0 / 6%), transparent 70%);
  opacity: 0;
  transition: opacity .35s ease;
}
.mark {
  display: grid;
  place-items: center;
  height: var(--size);
  width: var(--size);
  overflow: hidden;
  opacity: .55;
  transition: opacity .35s ease;
}
img {
  display: block;
  width: auto;
  height: var(--size);
  max-width: none;
  filter: grayscale(100%) brightness(var(--light, 1));
  transition: filter .35s ease;
}
/* Frame the symbols without repeating the wordmarks printed below them. */
.ek { --light: 4; width: calc(var(--size) * 1.32) }
.ek img { clip-path: inset(25% 0 15%); transform: translateY(-5%) }
.gadget { --light: 2.7 }
.gadget img { height: calc(var(--size) * 1.85); transform: translate(-24%, -14%); clip-path: inset(13% 25% 38%) }
.shithilota img { grid-area: 1 / 1; filter: none }
.shithilota .original { opacity: 0; transition: opacity .35s ease }
.mark:not(.ek,.gadget,.shithilota) { --light: 1.55 }
@media(hover:hover) {
  li:hover .original { opacity: 1 }
  li:hover { color: var(--agency-white) }
  li:hover .mark, li:hover::after { opacity: 1 }
  li:hover .mark:not(.shithilota) img { filter: grayscale(0%) brightness(1) }
}
li:active .original { opacity: 1 }
li:active { color: var(--agency-white) }
li:active .mark, li:active::after { opacity: 1 }
li:active .mark:not(.shithilota) img { filter: grayscale(0%) brightness(1) }
.brand-window:focus-visible { outline: 2px solid var(--agency-lime); outline-offset: 3px }
@media(max-width:1024px) {
  .trusted-brands { --size: 36px; --space: 20px }
  li { gap: 12px }
}
@media(max-width:700px) {
  .trusted-brands { --size: 30px; --space: 12px }
  h2 { font-size: 12px; gap: 0 }
  h2::before, h2::after { display: none }
  li { font-size: 14px; gap: 10px }
}
@media(prefers-reduced-motion:reduce) {
  .brand-window { overflow-x: auto; mask-image: none }
  ul { animation: none; margin-inline: auto }
  ul[aria-hidden="true"] { display: none }
  li, li::after, img, .mark { transition: none }
}
</style>
