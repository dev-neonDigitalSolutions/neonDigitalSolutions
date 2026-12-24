<script setup>
import neonIcon from '../assets/neon_icon_dark_background.png'

defineProps({
  items: { type: Array, required: true },
  activeIndex: { type: Number, required: true },
  compact: { type: Boolean, default: false },
})
</script>

<template>
  <div class="service-orbit" :class="{ 'service-orbit-compact': compact }" role="img" :aria-label="`Digital service ecosystem. Active service: ${items[activeIndex].title}.`">
    <span class="service-orbit-ring service-orbit-ring-outer" aria-hidden="true"></span>
    <span class="service-orbit-ring service-orbit-ring-middle" aria-hidden="true"></span>
    <span class="service-orbit-ring service-orbit-ring-inner" aria-hidden="true"></span>
    <span class="service-orbit-halo" aria-hidden="true"></span>
    <span
      v-for="(item, index) in items"
      :key="item.number"
      class="service-orbit-node"
      :class="[`service-orbit-node-${index + 1}`, { 'is-active': activeIndex === index }]"
      aria-hidden="true"
    >
      <svg v-if="item.icon === 'trend'" viewBox="0 0 24 24"><path d="m3 17 7-7 4 4 7-8M15 6h6v6" /></svg>
      <svg v-else-if="item.icon === 'code'" viewBox="0 0 24 24"><path d="m8 7-5 5 5 5M16 7l5 5-5 5M14 4l-4 16" /></svg>
      <svg v-else-if="item.icon === 'layers'" viewBox="0 0 24 24"><path d="m12 3 9 5-9 5-9-5 9-5ZM3 12l9 5 9-5M3 16l9 5 9-5" /></svg>
      <svg v-else-if="item.icon === 'screen'" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="13" rx="2" /><path d="M8 21h8M12 17v4" /></svg>
      <svg v-else viewBox="0 0 24 24"><rect x="4" y="3" width="16" height="6" rx="1.5" /><rect x="4" y="10" width="16" height="5" rx="1.5" /><rect x="4" y="16" width="16" height="5" rx="1.5" /></svg>
    </span>
    <span class="service-orbit-center" aria-hidden="true"><img :src="neonIcon" alt="" /></span>
    <span v-if="compact" class="service-orbit-caption">SCROLL TO EXPLORE <i aria-hidden="true">↓</i></span>
  </div>
</template>
