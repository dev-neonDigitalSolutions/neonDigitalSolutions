<script setup>
defineProps({
  service: { type: Object, required: true },
})
</script>

<template>
  <div class="service-showcase-art" :class="`service-showcase-art-${service.icon}`" aria-hidden="true">
    <span class="service-art-grid"></span>
    <span class="service-art-glow"></span>
    <span class="service-art-badge">
      <svg v-if="service.icon === 'trend'" viewBox="0 0 24 24"><path d="m3 17 7-7 4 4 7-8M15 6h6v6" /></svg>
      <svg v-else-if="service.icon === 'code'" viewBox="0 0 24 24"><path d="m8 7-5 5 5 5M16 7l5 5-5 5M14 4l-4 16" /></svg>
      <svg v-else-if="service.icon === 'layers'" viewBox="0 0 24 24"><path d="m12 3 9 5-9 5-9-5 9-5ZM3 12l9 5 9-5M3 16l9 5 9-5" /></svg>
      <svg v-else-if="service.icon === 'screen'" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="13" rx="2" /><path d="M8 21h8M12 17v4" /></svg>
      <svg v-else viewBox="0 0 24 24"><rect x="4" y="3" width="16" height="6" rx="1.5" /><rect x="4" y="10" width="16" height="5" rx="1.5" /><rect x="4" y="16" width="16" height="5" rx="1.5" /></svg>
    </span>
    <span class="service-art-counter">{{ service.number }} / 05</span>

    <svg v-if="service.icon === 'trend'" class="service-art-illustration" viewBox="0 0 420 240">
      <rect x="67" y="36" width="286" height="168" rx="17" fill="#041B12" stroke="#B5E600" stroke-opacity=".38" />
      <rect x="84" y="51" width="131" height="137" rx="11" fill="#003D25" />
      <circle cx="149" cy="108" r="33" fill="#B5E600" fill-opacity=".18" />
      <path d="m132 118 13-22 12 13 12-25" fill="none" stroke="#B5E600" stroke-width="5" stroke-linecap="round" stroke-linejoin="round" />
      <rect x="230" y="58" width="95" height="10" rx="5" fill="#F5F7F2" fill-opacity=".8" />
      <rect x="230" y="80" width="72" height="7" rx="3.5" fill="#A8B5AA" fill-opacity=".6" />
      <rect x="230" y="103" width="83" height="27" rx="13.5" fill="#B5E600" />
      <rect x="230" y="147" width="85" height="7" rx="3.5" fill="#A8B5AA" fill-opacity=".42" />
      <rect x="230" y="163" width="64" height="7" rx="3.5" fill="#A8B5AA" fill-opacity=".28" />
      <circle cx="336" cy="54" r="21" fill="#003D25" stroke="#B5E600" stroke-opacity=".5" />
      <path d="m330 54 5 5 9-11" fill="none" stroke="#B5E600" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" />
    </svg>

    <svg v-else-if="service.icon === 'code'" class="service-art-illustration" viewBox="0 0 420 240">
      <rect x="61" y="42" width="268" height="158" rx="15" fill="#041B12" stroke="#B5E600" stroke-opacity=".38" />
      <path d="M61 69h268" stroke="#A8B5AA" stroke-opacity=".2" />
      <circle cx="82" cy="56" r="4" fill="#B5E600" /><circle cx="96" cy="56" r="4" fill="#A8B5AA" fill-opacity=".48" /><circle cx="110" cy="56" r="4" fill="#A8B5AA" fill-opacity=".3" />
      <path d="m103 106-18 14 18 14m58-28 18 14-18 14m-13-47-21 78" fill="none" stroke="#B5E600" stroke-width="5" stroke-linecap="round" stroke-linejoin="round" />
      <rect x="197" y="91" width="102" height="8" rx="4" fill="#F5F7F2" fill-opacity=".8" />
      <rect x="197" y="111" width="76" height="7" rx="3.5" fill="#A8B5AA" fill-opacity=".45" />
      <rect x="197" y="130" width="89" height="7" rx="3.5" fill="#B5E600" fill-opacity=".68" />
      <rect x="197" y="149" width="65" height="7" rx="3.5" fill="#A8B5AA" fill-opacity=".35" />
      <rect x="197" y="168" width="86" height="7" rx="3.5" fill="#A8B5AA" fill-opacity=".5" />
      <rect x="305" y="95" width="54" height="99" rx="11" fill="#003D25" stroke="#A8B5AA" stroke-opacity=".28" />
      <rect x="313" y="106" width="38" height="61" rx="5" fill="#B5E600" fill-opacity=".1" />
      <circle cx="332" cy="181" r="3" fill="#B5E600" />
    </svg>

    <svg v-else-if="service.icon === 'layers'" class="service-art-illustration" viewBox="0 0 420 240">
      <rect x="85" y="45" width="227" height="151" rx="16" fill="#041B12" stroke="#B5E600" stroke-opacity=".34" transform="rotate(-7 85 45)" />
      <rect x="108" y="60" width="227" height="151" rx="16" fill="#003D25" stroke="#A8B5AA" stroke-opacity=".26" transform="rotate(5 108 60)" />
      <path d="M153 157c-10-24 7-59 34-67 24-8 45 7 55 27 12 23-3 56-31 66-24 9-49-3-58-26Z" fill="#B5E600" fill-opacity=".8" />
      <path d="M157 145c15-16 29-27 51-31 15-3 28 0 39 7" fill="none" stroke="#F5F7F2" stroke-width="5" stroke-linecap="round" />
      <rect x="257" y="84" width="42" height="42" rx="10" fill="#B5E600" />
      <rect x="306" y="93" width="24" height="24" rx="7" fill="#A8B5AA" fill-opacity=".78" />
      <rect x="257" y="136" width="24" height="24" rx="7" fill="#F5F7F2" fill-opacity=".9" />
      <rect x="288" y="136" width="42" height="24" rx="7" fill="#B5E600" fill-opacity=".33" />
    </svg>

    <svg v-else-if="service.icon === 'screen'" class="service-art-illustration" viewBox="0 0 420 240">
      <rect x="58" y="40" width="304" height="166" rx="15" fill="#041B12" stroke="#B5E600" stroke-opacity=".35" />
      <path d="M58 69h304" stroke="#A8B5AA" stroke-opacity=".2" />
      <circle cx="79" cy="55" r="4" fill="#B5E600" /><circle cx="93" cy="55" r="4" fill="#A8B5AA" fill-opacity=".4" />
      <path d="m110 106-18 14 18 14m48-28 18 14-18 14m-10-43-20 87" fill="none" stroke="#B5E600" stroke-width="5" stroke-linecap="round" stroke-linejoin="round" />
      <rect x="206" y="92" width="111" height="8" rx="4" fill="#B5E600" fill-opacity=".76" />
      <rect x="206" y="111" width="84" height="7" rx="3.5" fill="#A8B5AA" fill-opacity=".52" />
      <rect x="206" y="130" width="98" height="7" rx="3.5" fill="#F5F7F2" fill-opacity=".76" />
      <rect x="206" y="149" width="65" height="7" rx="3.5" fill="#A8B5AA" fill-opacity=".38" />
      <rect x="206" y="168" width="92" height="7" rx="3.5" fill="#B5E600" fill-opacity=".42" />
    </svg>

    <svg v-else class="service-art-illustration" viewBox="0 0 420 240">
      <circle cx="180" cy="122" r="83" fill="#003D25" stroke="#B5E600" stroke-opacity=".48" />
      <ellipse cx="180" cy="122" rx="38" ry="83" fill="none" stroke="#A8B5AA" stroke-opacity=".4" />
      <path d="M98 122h164M112 86h136M112 158h136" fill="none" stroke="#A8B5AA" stroke-opacity=".38" />
      <path d="M122 67c28 20 88 20 116 0m-116 110c28-20 88-20 116 0" fill="none" stroke="#B5E600" stroke-opacity=".72" stroke-width="2" />
      <circle cx="116" cy="89" r="5" fill="#B5E600" /><circle cx="241" cy="151" r="5" fill="#B5E600" />
      <rect x="293" y="61" width="66" height="121" rx="12" fill="#041B12" stroke="#B5E600" stroke-opacity=".48" />
      <rect x="303" y="73" width="46" height="27" rx="6" fill="#003D25" />
      <rect x="303" y="108" width="46" height="27" rx="6" fill="#003D25" />
      <rect x="303" y="143" width="46" height="27" rx="6" fill="#003D25" />
      <circle cx="312" cy="86" r="3" fill="#B5E600" /><circle cx="312" cy="121" r="3" fill="#B5E600" /><circle cx="312" cy="156" r="3" fill="#B5E600" />
    </svg>
  </div>
</template>
