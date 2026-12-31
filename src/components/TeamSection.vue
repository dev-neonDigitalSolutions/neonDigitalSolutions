<script setup>
import './TeamSection.css'

const members = [
  {
    name: 'Shamim Ahmed',
    role: 'Founder & CEO',
    image: '/images/team/shamim_ahmed_founder_&_CEO.jpg',
  },
  {
    name: 'Aulad Hossen',
    role: 'Technical Director & Full-Stack Engineer',
    image: '/images/team/aulad_hossen_Technical_Director_& _Full-Stack _Engineer.jpg',
  },
  {
    name: 'Nayan Dey',
    role: 'Technical & Solution Architect',
    image: '/images/team/nayan_dey_technical_&_solution_architect.jpg',
  },
  {
    name: 'Selim Ahmed',
    role: 'Project Coordinator',
    image: '/images/team/selim_ahmed_project_coordinator.jpg',
  },
  {
    name: 'Atiqur Rahman',
    role: 'UI/UX Expert',
    image: '/images/team/atiqur_rahman_ui_ux_expert.jpg',
  },
]
</script>

<template>
  <section id="our-team" class="team-section" aria-labelledby="team-title">
    <div class="team-heading">
      <span class="team-kicker"><i aria-hidden="true"></i> Our Team</span>
      <h2 id="team-title">Meet the <em>Minds.</em></h2>
      <p>A passionate team of strategists, creators and developers<br class="team-heading-break" /> working together to bring your vision to life.</p>
    </div>

    <div class="team-grid">
      <article v-for="(member, index) in members" :key="member.name" class="team-card">
        <img class="team-card-photo" :src="member.image" :alt="member.name" :loading="index > 1 ? 'lazy' : 'eager'" />
        <div class="team-card-shade" aria-hidden="true"></div>
        <div class="team-card-copy">
          <span class="team-card-index">0{{ index + 1 }}</span>
          <h3>{{ member.name }}</h3>
          <p>{{ member.role }}</p>
        </div>
      </article>
    </div>

    <div class="team-pagination" aria-hidden="true">
      <span class="team-pagination-line"></span>
      <div><i class="is-active"></i><i></i><i></i><i></i><i></i></div>
      <span class="team-pagination-line"></span>
    </div>
  </section>
</template>
