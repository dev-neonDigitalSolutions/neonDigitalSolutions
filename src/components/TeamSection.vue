<script setup>
import { ref } from 'vue'
import './TeamSection.css'

const members = [
  {
    name: 'Shamim Ahmed',
    role: 'Founder & CEO',
    image: '/images/team/shamim_ahmed_founder_&_CEO.jpg',
  },
  {
    name: 'Aulad Hossen',
    role: 'Lead Full-Stack Engineer',
    image: '/images/team/aulad_hossen_Technical_Director_& _Full-Stack _Engineer.jpg',
  },
  {
    name: 'Nayan Dey',
    role: 'Senior System Architect',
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

function linkedInLink(member) {
  return member.linkedin || 'https://www.linkedin.com/search/results/people/?keywords=' +
    encodeURIComponent(member.name + ' Neon Digital Solutions')
}

const roster = ref(null)
function browse(direction) {
  const row = roster.value
  const stride = row.children[1].offsetLeft - row.children[0].offsetLeft
  const end = row.scrollWidth - row.clientWidth
  let left = row.scrollLeft + direction * stride
  if (direction > 0 && row.scrollLeft >= end - 1) left = 0
  if (direction < 0 && row.scrollLeft <= 1) left = end
  row.scrollTo({ left })
}
</script>

<template>
  <section id="our-team" class="team-section" aria-labelledby="agency-title">
    <div class="team-intro">
      <div class="reveal" data-reveal>
        <span class="home-section-label">About Our Agency</span>
        <h2 id="agency-title">The Team Behind <em>the Work.</em></h2>
        <p>We’re a team of strategists, designers, marketers and developers who are passionate about solving real business problems and creating meaningful digital experiences.</p>
        <ul class="team-skills">
          <li>
            <svg viewBox="0 0 32 32" aria-hidden="true"><circle cx="15" cy="17" r="12"/><circle cx="15" cy="17" r="5"/><path d="M19 13 28 4m-5 1 5-1-1 5"/></svg>
            Strategy<br /> &amp; Growth
          </li>
          <li>
            <svg viewBox="0 0 32 32" aria-hidden="true"><path d="m2 9 14-6 14 6-14 6zM6 14l-4 2 14 6 14-6-4-2M6 21l-4 2 14 6 14-6-4-2"/></svg>
            Creative<br /> &amp; Design
          </li>
          <li>
            <svg viewBox="0 0 36 32" aria-hidden="true"><path d="m10 9-8 7 8 7M26 9l8 7-8 7M21 4l-6 24"/></svg>
            Technology<br /> &amp; Development
          </li>
        </ul>
        <a class="team-cta" href="#meet-the-team">Learn More About Us <span aria-hidden="true">&rarr;</span></a>
      </div>
      <div class="team-picture reveal" data-reveal>
        <div><img src="/images/team/agency-collaboration.png" alt="Illustration of colleagues collaborating around a laptop" loading="lazy" decoding="async" /></div>
      </div>
    </div>

    <header id="meet-the-team" class="team-heading reveal" data-reveal>
      <span>Meet the Team</span>
      <h2>The People Who <em>Make It Happen</em></h2>
    </header>
    <div class="team-carousel">
      <div ref="roster" class="team-grid" tabindex="0" role="group" aria-label="Team members">
        <article v-for="member in members" :key="member.name" class="team-card">
          <img :src="member.image" :alt="member.name" loading="lazy" decoding="async" />
          <div>
            <h3>{{ member.name }}</h3>
            <p>{{ member.role }}</p>
          </div>
          <a class="team-linkedin" :href="linkedInLink(member)" target="_blank" rel="noopener noreferrer"
            :aria-label="member.linkedin ? member.name + ' on LinkedIn' : 'Search LinkedIn for ' + member.name"
            :title="member.linkedin ? 'View LinkedIn profile' : 'Search LinkedIn for ' + member.name">
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <circle cx="4.5" cy="4.5" r="2.4"/>
              <path d="M2.4 8.4h4.2V22H2.4zM9.4 8.4h4v1.9h.1c.6-1.1 2-2.3 4.1-2.3 4.4 0 5.2 2.8 5.2 6.5V22h-4.2v-6.7c0-1.6 0-3.7-2.3-3.7s-2.7 1.8-2.7 3.6V22H9.4z"/>
            </svg>
          </a>
        </article>
      </div>
      <button v-for="direction in [-1,1]" :key="direction" type="button"
        :aria-label="direction === 1 ? 'Next team member' : 'Previous team member'" @click="browse(direction)">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="m9 5 7 7-7 7"/></svg>
      </button>
    </div>

    <div class="team-mission reveal" data-reveal>
      <svg viewBox="0 0 48 36" aria-hidden="true">
        <circle cx="24" cy="11" r="6"/><circle cx="8" cy="14" r="4"/><circle cx="40" cy="14" r="4"/>
        <path d="M13 30a11 10 0 0 1 22 0M2 29q0-10 10-8m34 8q0-10-10-8"/>
      </svg>
      <h3>A collaborative team.<br />A shared mission.</h3>
      <p>To help businesses grow through strategy, creativity and technology.</p>
    </div>
  </section>
</template>
