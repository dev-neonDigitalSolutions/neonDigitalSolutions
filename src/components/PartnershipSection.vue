<script setup>
import './PartnershipSection.css'

const reviews = [
  {
    quote: 'Working with Neon Digital Solutions made our website project feel clear from day one. The team listened to what we needed, shared helpful updates, and delivered a polished result that is easy for our customers to use.',
    name: 'Sample client', business: 'Website project', initials: 'SC',
  },
  {
    quote: 'Neon brought our ideas together with thoughtful design and reliable development. Communication was smooth throughout, and the finished digital experience feels true to our business.',
    name: 'Sample client', business: 'Digital growth project', initials: 'SC',
  },
]
</script>

<template>
  <section id="testimonials" class="partnership-section" aria-labelledby="partnership-title">
    <header class="partnership-heading reveal" data-reveal>
      <span class="partnership-kicker">Testimonials</span>
      <h2 id="partnership-title">What our <em>clients say</em></h2>
      <p>A look at the care, collaboration, and thoughtful work we bring to every project.</p>
      <div class="partnership-summary" aria-label="Sample testimonials for layout preview">
        <span class="summary-mark" aria-hidden="true">N</span>
        <strong>CLIENT FEEDBACK</strong>
        <span class="summary-divider" aria-hidden="true"></span>
        <span>Sample copy for layout preview</span>
      </div>
    </header>

    <div class="partnership-cards">
      <article v-for="(review, index) in reviews" :key="review.business" class="partnership-card reveal" data-reveal :style="{ '--partnership-delay': `${index * 100}ms` }">
        <div class="review-topline">
          <span class="review-stars" aria-label="Sample star rating">★★★★★</span>
          <span class="review-source"><span class="review-source-dot"></span> SAMPLE REVIEW</span>
        </div>
        <blockquote>“{{ review.quote }}”</blockquote>
        <div class="review-author">
          <span class="review-avatar" aria-hidden="true">{{ review.initials }}</span>
          <span class="review-author-copy"><strong>{{ review.name }}</strong><small>{{ review.business }}</small></span>
        </div>
      </article>
    </div>

    <footer class="partnership-footer reveal" data-reveal>
      <p>Sample copy shown for layout preview. Replace with approved client reviews.</p>
      <a href="#quick-links">Explore our services <span aria-hidden="true">→</span></a>
    </footer>
  </section>
</template>
