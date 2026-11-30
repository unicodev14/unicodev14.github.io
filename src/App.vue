<template>
  <div class="app" :class="`${theme}-theme`">
    <div
      v-if="showSpotlight"
      class="cursor-spotlight"
      :style="{
        '--mouse-x': `${mouseX}px`,
        '--mouse-y': `${mouseY}px`
      }"
    ></div>
    <div class="ambient-glow-top"></div>
    <Navbar :theme="theme" @toggle-theme="toggleTheme" />
    <main>
      <Header />
      <Projects />
      <Skill />
      <Footer />
    </main>
    <Sosmed />
  </div>
</template>

<script>
import Navbar from './components/Navbar.vue';
import Header from './components/Header.vue';
import Projects from './components/Projects.vue';
import Skill from './components/Skill.vue';
import Footer from './components/Footer.vue';
import Sosmed from './components/Sosmed.vue';

export default {
  name: 'App',
  components: {
    Navbar,
    Header,
    Projects,
    Skill,
    Footer,
    Sosmed,
  },
  data() {
    return {
      mouseX: -9999,
      mouseY: -9999,
      showSpotlight: false,
      theme: 'dark',
    };
  },
  created() {
    const savedTheme = localStorage.getItem('theme');
    if (savedTheme === 'light' || savedTheme === 'dark') {
      this.theme = savedTheme;
    } else if (
      window.matchMedia &&
      window.matchMedia('(prefers-color-scheme: light)').matches
    ) {
      this.theme = 'light';
    } else {
      this.theme = 'dark';
    }
  },
  mounted() {
    const prefersReducedMotion = window.matchMedia(
      '(prefers-reduced-motion: reduce)'
    ).matches;
    const isTouchDevice =
      'ontouchstart' in window ||
      navigator.maxTouchPoints > 0 ||
      window.matchMedia('(pointer: coarse)').matches;

    if (!prefersReducedMotion && !isTouchDevice) {
      this.showSpotlight = true;
      window.addEventListener('mousemove', this.handleMouseMove, { passive: true });
    }
  },
  beforeDestroy() {
    window.removeEventListener('mousemove', this.handleMouseMove);
  },
  methods: {
    handleMouseMove(event) {
      this.mouseX = event.clientX;
      this.mouseY = event.clientY;
    },
    toggleTheme() {
      this.theme = this.theme === 'dark' ? 'light' : 'dark';
      localStorage.setItem('theme', this.theme);
    },
  },
};
</script>
