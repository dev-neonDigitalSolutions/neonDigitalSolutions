<script setup>
import FaqAccordion from './FaqAccordion.vue'
import { frequentlyAskedQuestions } from '../data/faq.js'
import './FAQSection.css'

const emit = defineEmits(['contact'])
</script>

<template>
  <section id="faq" class="faq-section" aria-labelledby="faq-section-title">
    <div class="faq-layout">
      <div class="faq-intro">
        <span class="home-section-label">FAQ</span>
        <h2 id="faq-section-title">Questions, <em>answered.</em></h2>
        <p>Everything you need to know about working with us. Can’t find your answer? Just ask.</p>
        <div class="faq-help-card">
          <strong>Still have a question?</strong>
          <span>Tell us what you’re working on and we’ll help you find the next step.</span>
          <a href="/contact" @click.prevent="emit('contact')">Contact our team <span aria-hidden="true">→</span></a>
        </div>
      </div>
      <FaqAccordion :questions="frequentlyAskedQuestions" />
    </div>
  </section>
</template>
