<script setup>
import { useId } from 'vue'
defineProps({ icon: { type: String, required: true } })
const id = useId()
const surface = 'url(#' + id + ')'
const rim = 'url(#' + id + '-rim)'
</script>

<template>
  <svg class="service-illustration" viewBox="0 0 200 170" aria-hidden="true" fill="currentColor">
    <defs>
      <linearGradient :id="id" x2=".55" y2="1">
        <stop stop-color="#92b93b"/><stop offset=".38" stop-color="#214d16"/><stop offset="1" stop-color="#041e10"/>
      </linearGradient>
      <linearGradient :id="id + '-rim'" x2=".3" y2="1">
        <stop stop-color="#fcff98"/><stop offset=".5" stop-color="#9abd28"/><stop offset="1" stop-color="#366012"/>
      </linearGradient>
    </defs>
    <g v-if="icon === 'server'">
      <g v-for="n in 3" :key="n" :transform="'translate(0 ' + (n - 1) * 39 + ')'">
        <path d="M28 34 114 21 164 38v33l-50-13-86 9q-5 0-5-5V41q0-6 5-7" :fill="surface" :stroke="rim" stroke-width="2"/>
        <path d="M114 22 164 38v33l-50-13" fill="#00170d" opacity=".7"/>
        <circle v-for="i in 3" :key="i" :cx="78+i*8" :cy="41-i" r="2"/>
      </g>
      <path d="M126 151a14 14 0 0 1-1-28 22 22 0 0 1 43-2 15 15 0 0 1 1 30Z" fill="#102610" stroke="currentColor" stroke-width="5"/>
    </g>
    <g v-else>
      <g :transform="icon === 'code' ? 'matrix(1 -.12 -.1 1 44 36)' : 'matrix(1 -.24 0 1 25 52)'">
        <rect width="139" height="106" rx="7" :fill="surface" :stroke="rim" stroke-width="2"/>
        <template v-if="icon === 'screen'">
          <path d="M2 24H137V99Q137 104 132 104H8Q2 104 2 99Z" fill="#002012" opacity=".7"/>
          <circle v-for="i in 3" :key="i" :cx="i*9" cy="12" r="2.5"/>
          <path d="m56 54-12 11 12 11m26-22 12 11-12 11M75 46 63 84" fill="none" stroke="currentColor" stroke-width="5"/>
        </template>
        <g v-else>
          <path v-if="icon === 'code'" d="M15 18H119M78 51h40M78 64h32M78 77h23" stroke="#c9ed72" stroke-width="4"/>
          <g :transform="icon === 'code' ? 'translate(18 36) scale(.72)' : 'translate(19 20)'">
            <rect width="68" height="62" rx="5" :fill="surface" stroke="#a2cf24" stroke-width="1.6"/>
            <circle cx="49" cy="18" r="6"/><path d="m9 50 17-28 12 17 9-9 12 20Z"/>
          </g>
        </g>
      </g>
      <path v-if="icon === 'code'" d="m34 142 133-16-32 22L2 154v-4Z" :fill="rim" stroke="#92b93b"/>
      <path v-if="icon === 'layers'" d="m125 103 32 12-12 6 14 14-5 5-14-14-5 12Z"/>
      <g v-if="icon === 'screen'" transform="translate(153 117)">
        <circle r="20" stroke="currentColor" stroke-width="13" stroke-dasharray="9 6.71" fill="none"/>
        <circle r="15" fill="#102510" stroke="currentColor" stroke-width="9"/>
      </g>
    </g>
  </svg>
</template>
