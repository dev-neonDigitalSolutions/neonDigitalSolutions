<script setup>
import { computed, nextTick, onMounted, onUnmounted, ref, watch } from 'vue'
import logo from './assets/neon_logo_dark_bg_exact_icon.png'
import ServicesOverview from './components/ServicesOverview.vue'
import WhyChooseUs from './components/WhyChooseUs.vue'
import WorkShowcase from './components/WorkShowcase.vue'
import TeamSection from './components/TeamSection.vue'
import FAQSection from './components/FAQSection.vue'
import SiteFooter from './components/SiteFooter.vue'
import PortfolioPage from './components/PortfolioPage.vue'
import PortfolioDetailPage from './components/PortfolioDetailPage.vue'
import ProcessSection from './components/ProcessSection.vue'
import PartnershipSection from './components/PartnershipSection.vue'
import ContactPage from './components/ContactPage.vue'
import { portfolioProjects } from './data/portfolio.js'

const menuOpen = ref(false)
const servicesOpen = ref(false)
const isScrolled = ref(false)
const showBackToTop = ref(false)
const activeNav = ref('Home')
const navLinksEl = ref(null)
const hoveredNav = ref(null)
const navLayoutVersion = ref(0)
const services = [
  {
    slug: 'web-design-development', title: 'Web Design & Development', icon: 'code', group: 'Build & Sell',
    summary: 'Websites and web apps, built to load fast.',
    tags: ['Company websites', 'Web applications', 'UI/UX design'],
    heroLead: 'Websites that turn visitors into', heroHighlight: 'customers',
    heroCopy: 'If your website looks dated, loads slowly or confuses people, they leave and buy somewhere else. We design and build fast, clear websites and web apps that earn trust and bring in enquiries and sales.',
    features: ['Responsive design for every screen', 'Fast, optimized pages', 'Clear calls to action', 'Easy to update and manage'],
  },
  {
    slug: 'digital-marketing', title: 'Digital Marketing', icon: 'trend', group: 'Grow',
    summary: 'Ads and campaigns that grow your business.',
    tags: ['Google & Meta Ads', 'Social media', 'SEO & analytics'],
    heroLead: 'Digital marketing that helps your business', heroHighlight: 'grow',
    heroCopy: 'Reach the right people with thoughtful campaigns, useful content, and clear performance insights built around your goals.',
    features: ['Google and Meta Ads', 'Social media marketing', 'Conversion optimization', 'Web analytics and SEO'],
  },
  {
    slug: 'creative-design-content', title: 'Creative Design & Content', icon: 'layers', group: 'Create',
    summary: 'Creative that makes your brand memorable.',
    tags: ['Graphic design', 'Video production', 'Brand identity'],
    heroLead: 'Creative design that makes your brand', heroHighlight: 'memorable',
    heroCopy: 'Build a consistent brand experience with purposeful design, engaging content, and creative made for the people you want to reach.',
    features: ['Brand identity and visual systems', 'UI/UX design', 'Creative content', 'Graphic and video production'],
  },
  {
    slug: 'software-development', title: 'Software Development', icon: 'screen', group: 'Build & Sell',
    summary: 'Custom tools shaped around your workflow.',
    tags: ['Business software', 'CMS', 'Dashboards'],
    heroLead: 'Custom software built around', heroHighlight: 'your business',
    heroCopy: 'Simplify complex work with dependable software, dashboards, and management systems designed around how your team operates.',
    features: ['Custom business software', 'Content management systems', 'E-commerce dashboards', 'Workflow management tools'],
  },
  {
    slug: 'domain-web-hosting', title: 'Domain & Web Hosting', icon: 'server', group: 'Build & Sell',
    summary: 'A dependable home for your website.',
    tags: ['Domain registration', 'Hosting', 'Deployment'],
    heroLead: 'A reliable home for', heroHighlight: 'your website',
    heroCopy: 'Get the essentials in place with domain registration, dependable hosting, and a smooth website deployment process.',
    features: ['Domain registration', 'Hosting setup', 'Website deployment', 'Ongoing technical support'],
  },
]
const overviewServices = [
  { number: '01', title: 'Digital Marketing', description: 'Strategic marketing that helps your business reach the right audience and generate growth.', features: ['Social Media Marketing', 'Google Ads', 'SEO'], icon: 'trend', destination: services[1] },
  { number: '02', title: 'Web Design & Development', description: 'Modern, responsive websites designed to strengthen your online presence.', features: ['Website Design', 'Web Development', 'CMS Integration'], icon: 'code', destination: services[0] },
  { number: '03', title: 'Creative Design & Content', description: 'Creative visuals and engaging content that build a recognizable brand.', features: ['Branding', 'Graphic Design', 'Video Content'], icon: 'layers', destination: services[2] },
  { number: '04', title: 'Software Development', description: 'Custom digital solutions that simplify business operations and workflows.', features: ['Business Software', 'Web Applications', 'E-commerce Solutions'], icon: 'screen', destination: services[3] },
  { number: '05', title: 'Domain & Web Hosting', description: 'Reliable domain registration and hosting solutions for your online presence.', features: ['Domain Registration', 'Web Hosting', 'Website Deployment'], icon: 'server', destination: services[4] },
]
const activePortfolio = ref(readPortfolioFromPath())
const activePortfolioProject = ref(readPortfolioProjectFromPath())
const activeService = ref(readServiceFromPath())
const activeContact = ref(readContactFromPath())
watch([activeService, activePortfolio, activeContact], async ([service, portfolio, contact]) => {
  if (service || portfolio || contact) return
  await nextTick()
  document.querySelectorAll('[data-reveal]:not(.is-visible)').forEach((element) => observer?.observe(element))
}, { flush: 'post' })
const serviceGroups = ['Build & Sell', 'Grow', 'Create']
const groupedServices = computed(() => serviceGroups.map((group) => ({
  name: group,
  items: services.filter((service) => service.group === group),
})))
let observer
let servicesCloseTimer
const indicatorStyle = computed(() => {
  navLayoutVersion.value
  const current = hoveredNav.value || activeNav.value
  const item = navLinksEl.value?.querySelector(`[data-nav-item="${current}"]`)
  const nav = navLinksEl.value
  if (!item || !nav) return { opacity: 0 }
  const itemRect = item.getBoundingClientRect()
  const navRect = nav.getBoundingClientRect()
  const width = Math.min(20, Math.max(12, itemRect.width - 16))
  const left = itemRect.left - navRect.left + (itemRect.width - width) / 2
  return { width: `${width}px`, transform: `translateX(${left}px)`, opacity: 1 }
})
function updateScrollState() {
  isScrolled.value = window.scrollY > 36
  const hero = document.querySelector('.home-page .hero')
  showBackToTop.value = hero
    ? hero.getBoundingClientRect().bottom <= Math.min(120, window.innerHeight * 0.2)
    : isScrolled.value
}
function scrollToTop() {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function closeMenu() {
  cancelServicesClose()
  menuOpen.value = false
  servicesOpen.value = false
  hoveredNav.value = null
}
async function waitForHomeRender() {
  await nextTick()
  await new Promise((resolve) => window.requestAnimationFrame(() => window.requestAnimationFrame(resolve)))
}
async function navigateTo(item) {
  if (item === 'Home' && (activeService.value || activePortfolio.value || activeContact.value)) {
    window.history.pushState({}, '', '/')
    activeService.value = null
    activePortfolio.value = false
    activePortfolioProject.value = null
    activeContact.value = false
    document.title = 'Neon Digital Solutions | Build. Grow. Scale.'
  }
  activeNav.value = item
  closeMenu()
  if (item === 'Home') {
    await waitForHomeRender()
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
}
async function navigateToSection(id, item) {
  if (activeService.value || activePortfolio.value || activeContact.value) {
    window.history.pushState({}, '', '/')
    activeService.value = null
    activePortfolio.value = false
    activePortfolioProject.value = null
    activeContact.value = false
    document.title = 'Neon Digital Solutions | Build. Grow. Scale.'
  }
  activeNav.value = item
  closeMenu()
  await waitForHomeRender()
  const destination = document.getElementById(id)
  if (destination) destination.scrollIntoView({ behavior: 'smooth', block: 'start' })
  else window.scrollTo({ top: 0, behavior: 'smooth' })
}
function readServiceFromPath() {
  if (typeof window === 'undefined') return null
  const slug = window.location.pathname.match(/^\/services\/([^/]+)/)?.[1]
  return services.find((service) => service.slug === slug) ?? null
}
function readContactFromPath() {
  if (typeof window === 'undefined') return false
  return /^\/contact\/?$/.test(window.location.pathname)
}
function readPortfolioFromPath() {
  if (typeof window === 'undefined') return false
  return /^\/portfolio(?:\/|$)/.test(window.location.pathname)
}
function readPortfolioProjectFromPath() {
  if (typeof window === 'undefined') return null
  const slug = window.location.pathname.match(/^\/portfolio\/([^/]+)/)?.[1]
  return portfolioProjects.find((project) => project.slug === slug) ?? null
}
function openPortfolio(project = null) {
  window.history.pushState({}, '', project ? `/portfolio/${project.slug}` : '/portfolio')
  activeService.value = null
  activePortfolio.value = true
  activePortfolioProject.value = project
  activeContact.value = false
  activeNav.value = 'Works'
  closeMenu()
  document.title = project ? `${project.title} | Neon Digital Solutions` : 'Portfolio | Neon Digital Solutions'
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
function openContact() {
  window.history.pushState({}, '', '/contact')
  activeService.value = null
  activePortfolio.value = false
  activePortfolioProject.value = null
  activeContact.value = true
  activeNav.value = 'Contact'
  closeMenu()
  document.title = 'Contact | Neon Digital Solutions'
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
function openPortfolioProject(project) {
  openPortfolio(project)
}
function returnFromPortfolio(destination) {
  if (destination === 'home') {
    navigateTo('Home')
    return
  }
  openPortfolio()
}
function openService(service) {
  window.history.pushState({}, '', `/services/${service.slug}`)
  activeService.value = service
  activePortfolio.value = false
  activePortfolioProject.value = null
  activeContact.value = false
  activeNav.value = 'Our Services'
  closeMenu()
  document.title = `${service.title} | Neon Digital Solutions`
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
function syncRoute() {
  activeService.value = readServiceFromPath()
  activePortfolio.value = readPortfolioFromPath()
  activePortfolioProject.value = readPortfolioProjectFromPath()
  activeContact.value = readContactFromPath()
  activeNav.value = activeService.value ? 'Our Services' : activePortfolio.value ? 'Works' : activeContact.value ? 'Contact' : ''
  document.title = activeService.value
    ? `${activeService.value.title} | Neon Digital Solutions`
    : activePortfolioProject.value
      ? `${activePortfolioProject.value.title} | Neon Digital Solutions`
      : activePortfolio.value
        ? 'Portfolio | Neon Digital Solutions'
        : activeContact.value
          ? 'Contact | Neon Digital Solutions'
      : 'Neon Digital Solutions | Build. Grow. Scale.'
}
function closeServices() {
  window.clearTimeout(servicesCloseTimer)
  servicesCloseTimer = undefined
  servicesOpen.value = false
  hoveredNav.value = null
}
function cancelServicesClose() {
  window.clearTimeout(servicesCloseTimer)
  servicesCloseTimer = undefined
}
function scheduleServicesClose() {
  cancelServicesClose()
  servicesCloseTimer = window.setTimeout(closeServices, 220)
}
function hoverServices() {
  cancelServicesClose()
  if (window.matchMedia('(hover: hover)').matches) {
    servicesOpen.value = true
    setHoveredNav('Our Services')
  }
}
function toggleServices() {
  if (servicesOpen.value) {
    closeServices()
    return
  }
  activeNav.value = 'Our Services'
  servicesOpen.value = true
}
function setHoveredNav(item) {
  if (item !== 'Our Services' && servicesOpen.value) closeServices()
  hoveredNav.value = item
}
function clearHoveredNav() {
  if (!servicesOpen.value) hoveredNav.value = null
}
function updateNavLayout() {
  navLayoutVersion.value += 1
}

onMounted(() => {
  if (activeService.value) document.title = `${activeService.value.title} | Neon Digital Solutions`
  else if (activePortfolioProject.value) document.title = `${activePortfolioProject.value.title} | Neon Digital Solutions`
  else if (activePortfolio.value) document.title = 'Portfolio | Neon Digital Solutions'
  else if (activeContact.value) document.title = 'Contact | Neon Digital Solutions'
  updateScrollState()
  window.addEventListener('scroll', updateScrollState, { passive: true })
  window.addEventListener('resize', updateNavLayout)
  window.addEventListener('popstate', syncRoute)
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
  window.removeEventListener('popstate', syncRoute)
  cancelServicesClose()
})
</script>

<template>
  <main :class="{ 'home-page': !activeService && !activePortfolio && !activeContact }">
    <div class="ambient ambient-one" aria-hidden="true"></div>
    <div class="ambient ambient-two" aria-hidden="true"></div>
    <header class="site-header" :class="{ 'mega-open': servicesOpen }" @keydown.esc="closeServices">
      <nav class="navbar" :class="{ 'navbar-scrolled': isScrolled }" aria-label="Main navigation">
        <a class="brand" href="/" aria-label="Neon Digital Solutions home" @click.prevent="navigateTo('Home')">
          <img :src="logo" alt="Neon Digital Solutions" />
        </a>
        <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="Toggle navigation" @click="menuOpen = !menuOpen">
          <span></span><span></span><span></span>
        </button>
        <div ref="navLinksEl" class="nav-links" :class="{ 'menu-open': menuOpen }" @mouseleave="clearHoveredNav">
          <a class="nav-link" :class="{ active: activeNav === 'Our Services' }" data-nav-item="Our Services" href="#our-services" @mouseenter="setHoveredNav('Our Services')" @click.prevent="navigateToSection('our-services', 'Our Services')">Our Services</a>
          <a class="nav-link" :class="{ active: activeNav === 'Works' }" data-nav-item="Works" href="/portfolio" @mouseenter="setHoveredNav('Works')" @click.prevent="openPortfolio">Works</a>
          <a class="nav-link" :class="{ active: activeNav === 'Testimonial' }" data-nav-item="Testimonial" href="#testimonials" @mouseenter="setHoveredNav('Testimonial')" @click.prevent="navigateToSection('testimonials', 'Testimonial')">Testimonial</a>
          <a class="nav-link" :class="{ active: activeNav === 'Contact' }" data-nav-item="Contact" href="/contact" @mouseenter="setHoveredNav('Contact')" @click.prevent="openContact">Contact</a>
          <a class="nav-link" :class="{ active: activeNav === 'FAQ' }" data-nav-item="FAQ" href="#faq" @mouseenter="setHoveredNav('FAQ')" @click.prevent="navigateToSection('faq', 'FAQ')">FAQ</a>
          <span class="nav-indicator" :style="indicatorStyle" aria-hidden="true"></span>
        </div>
        <a class="nav-cta" href="/contact" @click.prevent="openContact">Get in Touch <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></a>
      </nav>
      <div v-if="servicesOpen" class="services-backdrop" @click="closeServices"></div>
      <section v-if="servicesOpen" class="services-panel" aria-label="Explore services" @mouseenter="cancelServicesClose" @mouseleave="scheduleServicesClose" @click.stop>
        <div v-for="group in groupedServices" :key="group.name" class="service-group">
          <h2>{{ group.name }}</h2>
          <a v-for="service in group.items" :key="service.slug" class="service-option" :href="`/services/${service.slug}`" @click.prevent="openService(service)">
            <span class="service-option-icon">
              <svg v-if="service.icon === 'code'" viewBox="0 0 24 24" aria-hidden="true"><path d="m8 7-5 5 5 5M16 7l5 5-5 5M14 4l-4 16"/></svg>
              <svg v-else-if="service.icon === 'trend'" viewBox="0 0 24 24" aria-hidden="true"><path d="m3 17 7-7 4 4 7-8M15 6h6v6"/></svg>
              <svg v-else-if="service.icon === 'layers'" viewBox="0 0 24 24" aria-hidden="true"><path d="m12 3 9 5-9 5-9-5 9-5ZM3 12l9 5 9-5M3 16l9 5 9-5"/></svg>
              <svg v-else-if="service.icon === 'screen'" viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="4" width="18" height="13" rx="2"/><path d="M8 21h8M12 17v4m-3-8 2-2-2-2m6 4-2-2 2-2"/></svg>
              <svg v-else viewBox="0 0 24 24" aria-hidden="true"><rect x="4" y="3" width="16" height="6" rx="1.5"/><rect x="4" y="10" width="16" height="5" rx="1.5"/><rect x="4" y="16" width="16" height="5" rx="1.5"/></svg>
            </span>
            <span class="service-option-copy"><strong>{{ service.title }}</strong><small>{{ service.summary }}</small><span class="service-tags"><i v-for="tag in service.tags" :key="tag">{{ tag }}</i></span></span>
            <span class="service-option-arrow" aria-hidden="true">↗</span>
          </a>
        </div>
        <aside class="services-promo">
          <span class="promo-icon" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="m15.5 8.5-2 5-5 2 2-5 5-2Z"/></svg></span>
          <h2>Not sure what you need?</h2>
          <p>Tell us what you want to achieve and we’ll help you find the right services.</p>
          <a class="promo-primary" href="/#quick-links" @click="closeMenu">Explore our services <span aria-hidden="true">→</span></a>
          <a class="promo-secondary" href="/#quick-links" @click="closeMenu">Get in touch</a>
        </aside>
      </section>
    </header>

    <section v-if="!activeService && !activePortfolio && !activeContact" id="home" class="hero" aria-labelledby="hero-title">
      <div class="hero-content">
        <div class="eyebrow reveal" data-reveal><span></span> Your Digital Growth Partner</div>
        <h1 id="hero-title" class="reveal" data-reveal><span>Digital Solutions That Drive</span><em>Business Growth.</em></h1>
        <p class="hero-copy reveal" data-reveal>We help businesses grow with strategic marketing, modern websites,<br class="hero-copy-break" /> creative content, and custom digital solutions.</p>
        <div class="hero-actions reveal" data-reveal>
          <a class="button button-primary" href="/contact" @click.prevent="openContact">Let’s Work Together <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></a>
          <a class="button button-secondary" href="#our-services">Explore Our Services</a>
        </div>
        <div class="hero-note reveal" data-reveal aria-label="Strategy, technology, marketing, creativity">
          <span class="note-line"></span><span>STRATEGY</span><i>•</i><span>TECHNOLOGY</span><i>•</i><span>MARKETING</span><i>•</i><span>CREATIVITY</span><span class="note-line"></span>
        </div>
      </div>
      <div id="quick-links" class="quick-links" aria-label="Our services">
        <header class="quick-links-heading reveal" data-reveal>
          <span>WHAT WE DO</span>
        </header>
        <a class="quick-card reveal" data-reveal :href="`/services/${services[1].slug}`" @click.prevent="openService(services[1])">
          <span class="card-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="m3 10 13-5v14L3 14v-4Z"/><path d="M7 15l2 5h4l-2-4M19 9a4 4 0 0 0 0 6"/></svg></span>
          <span class="card-copy"><strong>Digital Marketing</strong><small class="card-description">Grow your brand with strategic marketing solutions.</small></span>
          <span class="card-arrow card-arrow-light"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></span>
        </a>
        <a class="quick-card reveal" data-reveal :href="`/services/${services[0].slug}`" @click.prevent="openService(services[0])">
          <span class="card-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="m8 7-5 5 5 5M16 7l5 5-5 5M14 4l-4 16"/></svg></span>
          <span class="card-copy"><strong>Web Design &amp; Development</strong><small class="card-description">Build fast, modern and conversion-focused websites.</small></span>
          <span class="card-arrow card-arrow-light"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></span>
        </a>
        <a class="quick-card reveal" data-reveal :href="`/services/${services[2].slug}`" @click.prevent="openService(services[2])">
          <span class="card-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="m12 3 9 5-9 5-9-5 9-5Z"/><path d="m3 12 9 5 9-5M3 16l9 5 9-5"/></svg></span>
          <span class="card-copy"><strong>Creative Design &amp; Content</strong><small class="card-description">Stand out with compelling designs and content.</small></span>
          <span class="card-arrow card-arrow-light"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></span>
        </a>
        <a class="quick-card reveal" data-reveal :href="`/services/${services[3].slug}`" @click.prevent="openService(services[3])">
          <span class="card-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="m12 3 9 5-9 5-9-5 9-5Z"/><path d="m3 12 9 5 9-5M3 16l9 5 9-5"/></svg></span>
          <span class="card-copy"><strong>Software Development</strong><small class="card-description">Turn ideas into powerful digital products.</small></span>
          <span class="card-arrow card-arrow-light"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></span>
        </a>
        <a class="quick-card reveal" data-reveal :href="`/services/${services[4].slug}`" @click.prevent="openService(services[4])">
          <span class="card-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="4" y="3" width="16" height="6" rx="1.5"/><rect x="4" y="10" width="16" height="5" rx="1.5"/><rect x="4" y="16" width="16" height="5" rx="1.5"/><path d="M7 6h.01M7 12.5h.01M7 18.5h.01M10 6h7M10 12.5h7M10 18.5h7"/></svg></span>
          <span class="card-copy"><strong>Domain &amp; Web Hosting</strong><small class="card-description">Get reliable hosting and domain services.</small></span>
          <span class="card-arrow card-arrow-light"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></span>
        </a>
      </div>
      <div class="hero-bottom"><span>Digital solutions for growing businesses.</span><span class="bottom-mark"><i></i><i></i><i></i></span><span>Dhaka · Working globally</span></div>
    </section>
    <section v-else-if="activeService" class="service-detail-hero" aria-labelledby="service-title">
      <div class="service-detail-grid">
        <div class="service-detail-copy">
          <nav class="service-breadcrumb" aria-label="Breadcrumb">
            <a href="/" @click.prevent="navigateTo('Home')">Home</a><span>/</span>
            <button type="button" @click="servicesOpen = true">Services</button><span>/</span>
            <span aria-current="page">{{ activeService.title }}</span>
          </nav>
          <div class="eyebrow"><span></span>{{ activeService.group }} service</div>
          <h1 id="service-title"><span>{{ activeService.heroLead }}</span> <span class="service-heading-accent">{{ activeService.heroHighlight }}</span></h1>
          <p class="service-detail-description">{{ activeService.heroCopy }}</p>
          <div class="service-detail-actions">
            <a class="button button-primary" href="/#quick-links">Explore all services <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10h11M10 5l5 5-5 5" /></svg></a>
            <a class="button button-secondary" href="/" @click="navigateTo('Home')">Back to home</a>
          </div>
          <ul class="service-proof-list" aria-label="Service benefits">
            <li v-for="feature in activeService.features.slice(0, 3)" :key="feature"><span aria-hidden="true">✓</span>{{ feature }}</li>
          </ul>
        </div>
        <div class="service-visual" aria-label="Service overview">
          <article class="service-checklist">
            <div class="service-visual-heading"><span class="visual-dots"><i></i><i></i><i></i></span><span>{{ activeService.slug }}.plan</span></div>
            <h2>What we can help with</h2>
            <ul>
              <li v-for="(feature, index) in activeService.features" :key="feature"><span class="check-number">0{{ index + 1 }}</span><span class="check-mark">✓</span>{{ feature }}</li>
            </ul>
            <span class="included-pill"><i></i> Planned around your goals</span>
          </article>
          <div class="service-visual-side">
            <article class="service-team-card">
              <span class="side-card-mark" aria-hidden="true">✳</span>
              <h2>One team, from idea to launch</h2>
              <p>Strategy, development, and ongoing support in one place.</p>
              <div class="service-stage-list"><span>Plan</span><span>Build</span><span>Grow</span></div>
            </article>
            <article class="service-scope-card">
              <span class="scope-icon" aria-hidden="true">↗</span>
              <h2>Built for your goals</h2>
              <div class="scope-tags"><span v-for="tag in activeService.tags" :key="tag">{{ tag }}</span></div>
            </article>
          </div>
        </div>
      </div>
    </section>
    <ContactPage v-else-if="activeContact" />
    <PortfolioDetailPage v-else-if="activePortfolioProject" :project="activePortfolioProject" :services="services" @select="openService" @back="returnFromPortfolio" />
    <PortfolioPage v-else-if="activePortfolio" :services="services" @select="openService" @open-project="openPortfolioProject" @select-home="navigateTo('Home')" />
    <ServicesOverview v-if="!activeService && !activePortfolio && !activeContact" :items="overviewServices" @select="openService" />
    <WorkShowcase v-if="!activeService && !activePortfolio && !activeContact" @open-project="openPortfolioProject" @view-portfolio="openPortfolio" />
    <TeamSection v-if="!activeService && !activePortfolio && !activeContact" />
    <WhyChooseUs v-if="!activeService && !activePortfolio && !activeContact" />
    <ProcessSection v-if="!activeService && !activePortfolio && !activeContact" />
    <PartnershipSection v-if="!activeService && !activePortfolio && !activeContact" />
    <FAQSection v-if="!activeService && !activePortfolio && !activeContact" @contact="openContact" />
    <SiteFooter :services="services" :projects="portfolioProjects" @home="navigateTo('Home')" @section="navigateToSection" @portfolio="openPortfolio" @service="openService" @project="openPortfolioProject" @contact="openContact" />
    <aside class="floating-actions" aria-label="Quick actions">
      <a class="float-action float-contact" href="/contact" aria-label="Contact Neon Digital Solutions" title="Contact us" @click.prevent="openContact">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 5.5A2.5 2.5 0 0 1 6.5 3h11A2.5 2.5 0 0 1 20 5.5v8a2.5 2.5 0 0 1-2.5 2.5H11l-5.5 4v-4.3A2.5 2.5 0 0 1 4 13.5Z"/><path d="M8 8h8M8 11.5h5"/></svg>
      </a>
      <button :class="['float-action', 'float-top', { 'is-visible': showBackToTop }]" :aria-hidden="!showBackToTop" :tabindex="showBackToTop ? 0 : -1" type="button" aria-label="Back to top" title="Back to top" @click="scrollToTop">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 19V5M6 11l6-6 6 6"/></svg>
      </button>
    </aside>
  </main>
</template>
