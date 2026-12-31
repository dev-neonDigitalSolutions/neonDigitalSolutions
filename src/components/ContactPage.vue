<script setup>
import { computed, ref } from 'vue'
import './ContactPage.css'

const projectTypes = ['Web design & development', 'Digital marketing', 'Creative design & content', 'Software development', 'Domain & hosting', 'Something else']
const locations = [
  { name: 'Dhaka Office', area: 'Dhaka, Bangladesh', address: 'Sample address, Dhaka, Bangladesh', phone: '+880 1XXX-XXXXXX', tel: '+8801000000000', query: 'Dhaka, Bangladesh' },
  { name: 'Gaibandha Office', area: 'Gaibandha, Bangladesh', address: 'Sample address, Gaibandha, Bangladesh', phone: '+880 1XXX-XXXXXX', tel: '+8801000000000', query: 'Gaibandha, Bangladesh' },
  { name: 'USA Office', area: 'Austin, Texas, USA', address: 'Sample address, Austin, TX, USA', phone: '+1 (555) 010-2000', tel: '+15550102000', query: 'Austin, Texas, USA' },
]
const activeLocation = ref(0)
const activePlace = computed(() => locations[activeLocation.value])
const mapUrl = computed(() => `https://maps.google.com/maps?q=${encodeURIComponent(activePlace.value.query)}&z=12&output=embed`)
const directionsUrl = computed(() => `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(activePlace.value.query)}`)
const copiedAddress = ref(false)

function startProject() {
  document.querySelector('#contact-project-form')?.scrollIntoView({ behavior: 'smooth', block: 'start' })
  window.setTimeout(() => document.querySelector('#contact-name')?.focus({ preventScroll: true }), 350)
}

async function copyAddress() {
  try {
    await navigator.clipboard.writeText(activePlace.value.address)
    copiedAddress.value = true
    window.setTimeout(() => { copiedAddress.value = false }, 1800)
  } catch {
    copiedAddress.value = false
  }
}

function prepareEmail(event) {
  const formData = new FormData(event.currentTarget)
  const body = [
    `Name: ${formData.get('name')}`,
    `Email: ${formData.get('email')}`,
    `Phone: ${formData.get('phone')}`,
    `Company: ${formData.get('company') || 'Not provided'}`,
    `Service: ${formData.get('project')}`,
    '',
    formData.get('message'),
  ].join('\n')
  window.location.href = `mailto:info@example.com?subject=${encodeURIComponent('Project enquiry for Neon Digital Solutions')}&body=${encodeURIComponent(body)}`
}

const questions = [
  { question: 'What services does Neon Digital Solutions offer?', answer: 'We help growing businesses with web design and development, digital marketing, creative design and content, software development, domain registration, and web hosting.' },
  { question: 'Do you provide hosting services?', answer: 'Yes. We can help with domain registration, hosting setup, website deployment, and ongoing technical support.' },
  { question: 'How long does a typical project take?', answer: 'Timing depends on the project scope, content, and feedback cycles. After an initial conversation, we’ll outline a practical timeline and milestones.' },
  { question: 'How do you handle revisions during the process?', answer: 'We agree on the scope and review points before work begins, then share progress so feedback can be folded into the project at clear stages.' },
  { question: 'Do you offer ongoing support after launch?', answer: 'Yes. We can help your team after launch with questions, improvements, maintenance, and continued digital work.' },
  { question: 'Can you help with content creation for my website?', answer: 'Yes. Our creative services can include brand assets, graphics, and content shaped around your audience and goals.' },
  { question: 'Can I see examples of your previous work?', answer: 'Visit the Work section to explore project concepts and the kinds of digital experiences our team can create.' },
  { question: 'Is SEO included in your web design packages?', answer: 'We build with sound page structure and search fundamentals in mind. The exact SEO work depends on your goals and project scope.' },
  { question: 'What is your pricing structure like?', answer: 'Pricing depends on the work involved. We discuss your goals, agree on a clear scope, and share an estimate before the project starts.' },
  { question: 'What makes Neon different from other agencies?', answer: 'Strategy, design, development, and marketing work together as one team, with a plan shaped around your business and customers.' },
]
</script>

<template>
  <div class="contact-page">
    <section class="contact-start" aria-labelledby="contact-title">
      <div class="contact-start-grid">
        <div class="contact-intro">
          <span class="contact-kicker"><i></i> CONTACT</span>
          <h1 id="contact-title">Let’s start the<br /><em>conversation.</em></h1>
          <p>Tell us about your project. We’ll come back with questions, a rough scope, and an honest estimate.</p>
          <ul class="contact-promises" aria-label="What to expect">
            <li><i>✓</i> Reply within one business day</li>
            <li><i>✓</i> Written scope &amp; estimate</li>
            <li><i>✓</i> No commitment to talk</li>
            <li><i>✓</i> NDA on request</li>
          </ul>
          <div class="contact-quick-list" aria-label="Placeholder contact details">
            <a class="contact-quick" href="mailto:info@example.com"><span class="contact-quick-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m4 7 8 6 8-6"/></svg></span><span><small>EMAIL US · PLACEHOLDER</small><strong>info@example.com</strong></span></a>
            <a class="contact-quick" href="tel:+8801000000000"><span class="contact-quick-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="m7.2 3.8 3 3.1-1.8 2.4a14 14 0 0 0 6.3 6.3l2.4-1.8 3.1 3-1.5 3a2 2 0 0 1-2.2 1.1A18 18 0 0 1 3.9 8.4 2 2 0 0 1 5 6.2l2.2-2.4Z"/></svg></span><span><small>CALL BANGLADESH · PLACEHOLDER</small><strong>+880 1XXX-XXXXXX</strong></span></a>
            <a class="contact-quick" href="tel:+15550102000"><span class="contact-quick-icon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="m7.2 3.8 3 3.1-1.8 2.4a14 14 0 0 0 6.3 6.3l2.4-1.8 3.1 3-1.5 3a2 2 0 0 1-2.2 1.1A18 18 0 0 1 3.9 8.4 2 2 0 0 1 5 6.2l2.2-2.4Z"/></svg></span><span><small>CALL USA · PLACEHOLDER</small><strong>+1 (555) 010-2000</strong></span></a>
          </div>
          <a class="contact-consult-link" href="#contact-project-form" @click.prevent="startProject"><span aria-hidden="true">▣</span> Prefer to talk first? Book a free consultation <b aria-hidden="true">→</b></a>
        </div>

        <section id="contact-project-form" class="contact-form-card" aria-labelledby="contact-form-title">
          <h2 id="contact-form-title">Tell us what you’re building</h2>
          <p class="contact-form-note">Fields marked <i>*</i> are required. Contact destination is a placeholder.</p>
          <form class="contact-form" @submit.prevent="prepareEmail">
            <label for="contact-name">Full name <i>*</i><input id="contact-name" name="name" autocomplete="name" required placeholder="Your name" /></label>
            <label for="contact-email">Email <i>*</i><input id="contact-email" name="email" type="email" autocomplete="email" required placeholder="you@company.com" /></label>
            <label for="contact-phone">Phone <i>*</i><input id="contact-phone" name="phone" type="tel" autocomplete="tel" required placeholder="+880 1XXX-XXXXXX" /></label>
            <label for="contact-company">Company<input id="contact-company" name="company" autocomplete="organization" placeholder="Business name" /></label>
            <label class="contact-service-field" for="contact-project">What do you need? <i>*</i><select id="contact-project" name="project" required><option value="" disabled selected>Select a service</option><option v-for="type in projectTypes" :key="type">{{ type }}</option></select></label>
            <label class="contact-message-field" for="contact-message">Tell us about your project <i>*</i><textarea id="contact-message" name="message" rows="5" required placeholder="What are you building, and what would success look like?"></textarea></label>
            <div class="contact-form-submit"><button type="submit">Send my query <span aria-hidden="true">↗</span></button><small>We reply within one business day.</small></div>
          </form>
        </section>
      </div>
    </section>

    <section class="contact-locations" aria-labelledby="locations-title">
      <header class="contact-section-heading">
        <div><span class="contact-kicker"><i></i> FIND US · SAMPLE LOCATIONS</span><h2 id="locations-title">Come and <em>say hello.</em></h2><p>Drop by for a coffee and a chat about your project. These sample locations can be replaced with your confirmed office details.</p></div>
      </header>
      <div class="location-tabs" role="tablist" aria-label="Sample office locations">
        <button v-for="(location, index) in locations" :key="location.name" type="button" role="tab" :aria-selected="activeLocation === index" :class="{ 'is-active': activeLocation === index }" @click="activeLocation = index">{{ location.name }}</button>
      </div>
      <div class="location-map-wrap">
        <iframe class="location-map" :src="mapUrl" :title="`Map showing sample location near ${activePlace.area}`" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
        <article class="location-info-card" role="tabpanel">
          <span class="location-card-kicker">SAMPLE LOCATION</span><h3>{{ activePlace.name }}</h3><p>{{ activePlace.address }}</p><a class="location-phone" :href="`tel:${activePlace.tel}`">{{ activePlace.phone }}</a>
          <div class="location-actions"><a class="location-directions" :href="directionsUrl" target="_blank" rel="noreferrer">↗ Get directions</a><a :href="directionsUrl" target="_blank" rel="noreferrer">Open in Maps ↗</a><button type="button" @click="copyAddress">{{ copiedAddress ? 'Copied ✓' : 'Copy address' }}</button></div>
        </article>
      </div>
    </section>

    <section class="contact-faq" aria-labelledby="faq-title">
      <div class="contact-faq-intro"><span class="contact-kicker"><i></i> FAQ</span><h2 id="faq-title">Questions, <em>answered.</em></h2><p>Everything you need to know about working with us. Can’t find your answer? Just ask.</p><div class="faq-contact-card"><strong>Still have a question?</strong><span>We reply within one business day.</span><a href="mailto:info@example.com">✉ &nbsp;info@example.com</a><a href="tel:+8801000000000">⌕ &nbsp;+880 1XXX-XXXXXX</a></div></div>
      <div class="contact-faq-list"><details v-for="item in questions" :key="item.question"><summary>{{ item.question }}<span aria-hidden="true"></span></summary><p>{{ item.answer }}</p></details></div>
    </section>
  </div>
</template>
