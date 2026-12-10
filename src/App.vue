<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import logo from './assets/neon_logo_dark_bg_exact_icon.png'

const menuOpen = ref(false)
const servicesOpen = ref(false)
const isScrolled = ref(false)
const activeNav = ref('Home')
const navLinksEl = ref(null)
const hoveredNav = ref(null)
const navLayoutVersion = ref(0)
let observer
const indicatorStyle = computed(() => {
  navLayoutVersion.value
  const current = hoveredNav.value || activeNav.value
  const item = navLinksEl.value?.querySelector(`[data-nav-item="${current}"]`)
  if (!item) return { opacity: 0 }
  const width = Math.min(20, Math.max(12, item.offsetWidth - 16))
  return { width: `${width}px`, transform: `translateX(${item.offsetLeft + (item.offsetWidth - width) / 2}px)`, opacity: 1 }
})
function updateScrollState() {
  isScrolled.value = window.scrollY > 36
}
function scrollToTop() {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function closeMenu() {
  menuOpen.value = false
  servicesOpen.value = false
}
function navigateTo(item) {
  activeNav.value = item
  closeMenu()
}
function setHoveredNav(item) {
  hoveredNav.value = item
}
function clearHoveredNav() {
  hoveredNav.value = null
}
function updateNavLayout() {
  navLayoutVersion.value += 1
}

onMounted(() => {
  updateScrollState()
  window.addEventListener('scroll', updateScrollState, { passive: true })
  window.addEventListener('resize', updateNavLayout)
  observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible')
        observer.unobserve(entry.target)
      }
    })
  }, { threshold: 0.12 })
  document.querySelectorAll('[data-reveal]').forEach((element) => observer.observe(element))
})

onUnmounted(() => {
  observer?.disconnect()
  window.removeEventListener('scroll', updateScrollState)
  window.removeEventListener('resize', updateNavLayout)
})
</script>

<template>
  <main>
    <div class="ambient ambient-one" aria-hidden="true"></div>
    <div class="ambient ambient-two" aria-hidden="true"></div>
    <header class="site-header">
      <nav class="navbar" :class="{ 'navbar-scrolled': isScrolled }" aria-label="Main navigation">
        <a class="brand" href="#home" aria-label="Neon Digital Solutions home" @click="closeMenu">
          <img :src="logo" alt="Neon Digital Solutions" />
        </a>
        <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="Toggle navigation" @click="menuOpen = !menuOpen">
          <span></span><span></span><span></span>
        </button>
        <div ref="navLinksEl" class="nav-links" :class="{ 'menu-open': menuOpen }" @mouseleave="clearHoveredNav">
          <a class="nav-link" :class="{ active: activeNav === 'Home' }" data-nav-item="Home" href="#home" @mouseenter="setHoveredNav('Home')" @click="navigateTo('Home')">Home</a>
          <div class="services-menu" @mouseenter="servicesOpen = true; setHoveredNav('Services')" @mouseleave="servicesOpen = false">
            <button class="nav-link services-trigger" :class="{ active: activeNav === 'Services' || servicesOpen }" data-nav-item="Services" type="button" :aria-expanded="servicesOpen" @click="activeNav = 'Services'; servicesOpen = !servicesOpen">
              Services <svg viewBox="0 0 16 16" aria-hidden="true"><path d="m4 6 4 4 4-4" /></svg>
            </button>
            <div class="dropdown" :class="{ 'dropdown-open': servicesOpen }">
              <a href="#quick-links" @click="navigateTo('Services')">Website Development</a>
              <a href="#quick-links" @click="navigateTo('Services')">Custom Software</a>
              <a href="#quick-links" @click="navigateTo('Services')">Digital Marketing</a>
              <a href="#quick-links" @click="navigateTo('Services')">Web Analytics</a>
            </div>
          </div>
          <a class="nav-link" :class="{ active: activeNav === 'Work' }" data-nav-item="Work" href="#quick-links" @mouseenter="setHoveredNav('Work')" @click="navigateTo('Work')">Work</a>
          <a class="nav-link" :class="{ active: activeNav === 'About' }" data-nav-item="About" href="#quick-links" @mouseenter="setHoveredNav('About')" @click="navigateTo('About')">About</a>
          <a class="nav-link" :class="{ active: activeNav === 'Blog' }" data-nav-item="Blog" href="#quick-links" @mouseenter="setHoveredNav('Blog')" @click="navigateTo('Blog')">Blog</a>
          <a class="nav-link" :class="{ active: activeNav === 'Contact' }" data-nav-item="Contact" href="#quick-links" @mouseenter="setHoveredNav('Contact')" @click="navigateTo('Contact')">Contact</a>
          <span class="nav-indicator" :style="indicatorStyle" aria-hidden="true"></span>
        </div>
        <a class="nav-cta" href="#quick-links" @click="navigateTo('Contact')">Get in Touch <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></a>
      </nav>
    </header>

    <section id="home" class="hero" aria-labelledby="hero-title">
      <div class="hero-content">
        <div class="eyebrow reveal" data-reveal><span></span> Digital Growth &amp; Creative Agency</div>
        <h1 id="hero-title" class="reveal" data-reveal><span>Digital Marketing. Websites.</span><br /><em>Creative That Grows</em><br /><span>Your Business.</span></h1>
        <p class="hero-copy reveal" data-reveal>We help businesses grow through strategic digital marketing, professional web design and development, engaging creative content, and impactful graphic design.</p>
        <div class="hero-actions reveal" data-reveal>
          <a class="button button-primary" href="#quick-links">Explore Our Services <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></a>
          <a class="button button-secondary" href="#quick-links">View Our Work</a>
        </div>
        <div class="hero-note reveal" data-reveal><span class="note-line"></span> Strategy · Design · Marketing · Growth <span class="note-line"></span></div>
      </div>
      <div id="quick-links" class="quick-links" aria-label="Our services">
        <a class="quick-card quick-card-featured reveal" data-reveal href="#quick-links">
          <span class="card-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="m3 11 18-7-7 18-3-8-8-3Z"/><path d="m11 14 5-5"/></svg></span>
          <span class="card-copy"><strong>Digital Marketing</strong><small>Reach the right audience and grow your business.</small></span>
          <span class="card-arrow"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></span>
        </a>
        <a class="quick-card reveal" data-reveal href="#quick-links">
          <span class="card-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="m8 7-5 5 5 5M16 7l5 5-5 5M14 4l-4 16"/></svg></span>
          <span class="card-copy"><strong>Web Design &amp; Development</strong><small>Modern, fast and business-focused websites.</small></span>
          <span class="card-arrow card-arrow-light"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></span>
        </a>
        <a class="quick-card reveal" data-reveal href="#quick-links">
          <span class="card-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M10 9.5a2.2 2.2 0 1 1 3.7 1.6c-1.2 1.1-1.7 1.4-1.7 2.9M12 17.5h.01"/></svg></span>
          <span class="card-copy"><strong>Creative Content</strong><small>Engaging content that connects and converts.</small></span>
          <span class="card-arrow card-arrow-light"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></span>
        </a>
        <a class="quick-card reveal" data-reveal href="#quick-links">
          <span class="card-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="m12 3 9 5-9 5-9-5 9-5Z"/><path d="m3 12 9 5 9-5M3 16l9 5 9-5"/></svg></span>
          <span class="card-copy"><strong>Creative Design</strong><small>Visuals that strengthen your brand.</small></span>
          <span class="card-arrow card-arrow-light"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></span>
        </a>
      </div>
      <div class="hero-bottom"><span>Digital solutions for growing businesses.</span><span class="bottom-mark"><i></i><i></i><i></i></span><span>Dhaka · Working globally</span></div>
    </section>
    <aside class="floating-actions" aria-label="Quick actions">
      <a class="float-action float-contact" href="#quick-links" aria-label="Contact Neon Digital Solutions" title="Contact us">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 5.5A2.5 2.5 0 0 1 6.5 3h11A2.5 2.5 0 0 1 20 5.5v8a2.5 2.5 0 0 1-2.5 2.5H11l-5.5 4v-4.3A2.5 2.5 0 0 1 4 13.5Z"/><path d="M8 8h8M8 11.5h5"/></svg>
      </a>
      <button class="float-action float-top" type="button" aria-label="Back to top" title="Back to top" @click="scrollToTop">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 19V5M6 11l6-6 6 6"/></svg>
      </button>
    </aside>
  </main>
</template>
