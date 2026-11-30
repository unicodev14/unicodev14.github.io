<template>
  <header class="section max-w-5xl mx-auto px-6 pt-24 pb-20 md:pt-32 md:pb-28">
    <div class="space-y-6">
      <!-- Main Headline -->
      <div class="space-y-2">
        <p class="hero-anim text-sm md:text-base font-mono-code text-blue-400">
          Hi, my name is
        </p>
        <h1
          class="hero-anim text-4xl sm:text-6xl md:text-7xl font-extrabold text-light tracking-tight"
        >
          Tommy Alhamra.
        </h1>
        <h2
          class="hero-anim text-3xl sm:text-5xl md:text-6xl font-extrabold text-gray-400 tracking-tight"
        >
          I build high-impact web interfaces.
        </h2>
      </div>

      <!-- Bio / Description -->
      <p
        class="hero-anim max-w-2xl text-base md:text-lg text-gray-300 leading-relaxed"
      >
        Frontend-focused Fullstack Developer with 7+ years of experience
        building enterprise banking applications, customer-facing web platforms,
        and internal operational systems across Fintech and Supply Chain
        industries.
      </p>

      <!-- CTA Buttons -->
      <div class="hero-anim flex flex-wrap items-center gap-4 pt-4">
        <a
          :href="email"
          class="inline-flex items-center space-x-2 px-6 py-3 rounded-lg bg-blue-600 hover:bg-blue-500 text-white font-medium text-sm transition-all duration-200 shadow-lg shadow-blue-500/20"
        >
          <span
            class="iconify"
            data-icon="mdi:email-outline"
            data-width="18"
          ></span>
          <span>Get in Touch</span>
        </a>
        <a
          href="#projects"
          class="inline-flex items-center space-x-2 px-6 py-3 rounded-lg border border-gray-700 bg-gray-800/40 hover:bg-gray-800 text-gray-200 font-medium text-sm transition-all duration-200"
        >
          <span>View Projects</span>
          <span
            class="iconify"
            data-icon="mdi:arrow-down"
            data-width="18"
          ></span>
        </a>
      </div>
    </div>
  </header>
</template>

<script>
import gsap from 'gsap';

export default {
  name: 'Header',
  data() {
    return {
      email: 'mailto:tommy.alhamra@gmail.com',
    };
  },
  mounted() {
    if (!window.matchMedia('(prefers-reduced-motion: no-preference)').matches) {
      return;
    }

    gsap.from('.hero-anim', {
      opacity: 0,
      y: 20,
      duration: 0.7,
      stagger: 0.1,
      ease: 'power3.out',
    });
  },
};
</script>
