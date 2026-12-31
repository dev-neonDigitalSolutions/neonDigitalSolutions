<script setup>
import { ref } from 'vue'
import './SiteFooter.css'
defineProps({ services: { type: Array, required: true }, projects: { type: Array, required: true } })
const emit = defineEmits(['home', 'section', 'portfolio', 'service', 'project', 'contact'])
const year = new Date().getFullYear()
const newsletterEmail = ref('')
const newsletterMessage = ref('')
const socials = [
  { name: 'X', href: 'https://x.com/' },
  { name: 'Facebook', href: 'https://www.facebook.com/' },
  { name: 'Instagram', href: 'https://www.instagram.com/' },
  { name: 'LinkedIn', href: 'https://www.linkedin.com/' },
]

function subscribe() {
  const email = newsletterEmail.value.trim()
  if (!email) return
  newsletterMessage.value = 'Your email app will open to complete the signup.'
  window.location.href = `mailto:info@example.com?subject=${encodeURIComponent('Newsletter subscription')}&body=${encodeURIComponent(`Please add ${email} to the Neon Digital Solutions newsletter.`)}`
}
</script>

<template>
  <footer id="site-footer" class="site-footer">
    <div class="footer-main">
      <div class="footer-brand-column">
        <a class="footer-brand" href="/" @click.prevent="emit('home')">Neon<span> Digital Solutions</span></a>
        <p>Transforming ideas into digital growth. We bring strategy, design, technology, and marketing together to build what’s next.</p>
        <div class="footer-socials" aria-label="Social links">
          <a v-for="social in socials" :key="social.name" :href="social.href" :aria-label="social.name" target="_blank" rel="noreferrer">
            <svg v-if="social.name === 'X'" viewBox="0 0 24 24" aria-hidden="true"><path d="M18.9 3H22l-6.8 7.8L23.2 21h-6.3L12 14.5 6.3 21H3.1l7.3-8.4L2.8 3h6.5l4.5 6 5.1-6Zm-1.1 16h1.7L8.3 4.9H6.5L17.8 19Z"/></svg>
            <svg v-else-if="social.name === 'Facebook'" viewBox="0 0 24 24" aria-hidden="true"><path d="M13.4 21v-8h2.7l.4-3.1h-3.1V8c0-.9.3-1.5 1.6-1.5h1.7V3.7c-.8-.1-1.6-.2-2.4-.2-2.4 0-4 1.5-4 4.2v2.2H7.6V13h2.7v8h3.1Z"/></svg>
            <svg v-else-if="social.name === 'Instagram'" viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4.2"/><circle cx="17.7" cy="6.5" r=".8" class="footer-icon-fill"/></svg>
            <svg v-else viewBox="0 0 24 24" aria-hidden="true"><path d="M5.2 8.7a1.8 1.8 0 1 0 0-3.6 1.8 1.8 0 0 0 0 3.6ZM3.6 10h3.2v10H3.6zM9 10h3.1v1.4h.1a3.4 3.4 0 0 1 3.1-1.7c3.3 0 3.9 2.2 3.9 5V20H16v-4.7c0-1.1 0-2.6-1.6-2.6s-1.9 1.2-1.9 2.5V20H9z"/></svg>
          </a>
        </div>
      </div>

      <nav class="footer-column" aria-label="Quick links">
        <h2>Quick Links</h2>
        <a href="/" @click.prevent="emit('home')">Home</a>
        <a href="/#our-services" @click.prevent="emit('section', 'our-services', 'Our Services')">Our Services</a>
        <a href="/portfolio" @click.prevent="emit('portfolio')">Works</a>
        <a href="/#our-team" @click.prevent="emit('section', 'our-team', 'Our Team')">Our Team</a>
        <a href="/#testimonials" @click.prevent="emit('section', 'testimonials', 'Testimonial')">Testimonial</a>
        <a href="/#faq" @click.prevent="emit('section', 'faq', 'FAQ')">FAQ</a>
        <a href="/contact" @click.prevent="emit('contact')">Contact</a>
      </nav>

      <nav class="footer-column" aria-label="Services">
        <h2>Services</h2>
        <a href="/#our-services" @click.prevent="emit('section', 'our-services', 'Our Services')">All Services</a>
        <a v-for="service in services" :key="service.slug" :href="`/services/${service.slug}`" @click.prevent="emit('service', service)">{{ service.title }}</a>
      </nav>

      <div class="footer-newsletter">
        <h2>Newsletter</h2>
        <p>Subscribe to our newsletter for latest updates and news.</p>
        <form @submit.prevent="subscribe">
          <label class="visually-hidden" for="footer-newsletter-email">Enter your email</label>
          <input id="footer-newsletter-email" v-model="newsletterEmail" type="email" autocomplete="email" required placeholder="Enter your email" />
          <button type="submit">Subscribe</button>
        </form>
        <p v-if="newsletterMessage" class="footer-newsletter-message" role="status">{{ newsletterMessage }}</p>
      </div>
    </div>

    <div class="footer-bottom">
      <p>© {{ year }} Neon Digital Solutions. All rights reserved.</p>
      <nav class="footer-legal" aria-label="Policies">
        <a href="/privacy-policy">Privacy Policy</a>
        <a href="/terms-and-conditions">Terms &amp; Conditions</a>
        <a href="/delivery-policy">Delivery Policy</a>
        <a href="/return-and-refund">Return &amp; Refund</a>
      </nav>
      <a class="footer-top" href="#home" aria-label="Back to top" @click.prevent="emit('home')">↑</a>
    </div>
  </footer>
</template>
