<template>
  <section id="projects" class="section max-w-5xl mx-auto px-6 py-20">
    <div
      class="mb-10 project-head flex flex-col md:flex-row md:items-end justify-between gap-6"
    >
      <div>
        <div class="flex items-center space-x-3 mb-2">
          <span class="text-blue-400 font-mono-code text-sm">01.</span>
          <h2
            class="text-2xl md:text-3xl font-extrabold text-light tracking-tight"
          >
            Featured Projects
          </h2>
          <div class="h-px bg-gray-800 flex-grow max-w-xs ml-4"></div>
        </div>
        <p class="text-gray-400 text-sm md:text-base max-w-2xl">
          A curated selection of applications highlighting frontend
          architecture, clean state management, and responsive UX.
        </p>
      </div>

      <!-- Carousel Navigation Controls -->
      <div class="flex items-center space-x-3 self-end md:self-auto">
        <button
          type="button"
          @click="slidePrev"
          :disabled="atStart"
          class="p-2.5 rounded-full border border-gray-700/80 bg-gray-800/60 text-gray-300 hover:text-white hover:border-blue-400 hover:bg-gray-800 disabled:opacity-30 disabled:cursor-not-allowed transition-all"
          aria-label="Previous project"
        >
          <span
            class="iconify"
            data-icon="mdi:arrow-left"
            data-width="20"
          ></span>
        </button>
        <button
          type="button"
          @click="slideNext"
          :disabled="atEnd"
          class="p-2.5 rounded-full border border-gray-700/80 bg-gray-800/60 text-gray-300 hover:text-white hover:border-blue-400 hover:bg-gray-800 disabled:opacity-30 disabled:cursor-not-allowed transition-all"
          aria-label="Next project"
        >
          <span
            class="iconify"
            data-icon="mdi:arrow-right"
            data-width="20"
          ></span>
        </button>
      </div>
    </div>

    <!-- Carousel Container with Edge Blur/Fade Mask -->
    <div
      class="relative carousel-mask"
      :class="{ 'fade-left': !atStart, 'fade-right': !atEnd }"
    >
      <div
        ref="track"
        @scroll="handleScroll"
        class="carousel-track flex space-x-6 overflow-x-auto scroll-smooth py-4 px-2 snap-x snap-mandatory"
      >
        <article
          v-for="(project, i) in projects"
          :key="i"
          class="project-card flex-none w-72 sm:w-80 md:w-[320px] min-h-[430px] flex flex-col justify-between group snap-start"
        >
          <div>
            <!-- Thumbnail preview with overlay -->
            <div
              class="relative h-60 overflow-hidden bg-gray-900 border-b border-gray-800"
            >
              <div
                class="w-full h-full bg-cover bg-center transition-transform duration-500 group-hover:scale-105"
                :style="{ backgroundImage: `url(${project.image})` }"
              ></div>
              <div
                class="absolute inset-0 bg-gray-950/40 group-hover:bg-transparent transition-colors duration-300"
              ></div>
            </div>

            <div class="p-6 flex flex-col min-h-[210px]">
              <h3
                class="text-xl font-bold text-light mb-2 group-hover:text-blue-400 transition-colors"
              >
                {{ project.title }}
              </h3>
              <p
                v-if="project.description"
                class="text-sm text-gray-400 leading-relaxed mb-4"
              >
                {{ project.description }}
              </p>

              <!-- Tech Tags -->
              <div class="flex flex-wrap gap-1.5 mb-1">
                <span
                  v-for="(tech, tIdx) in project.tags"
                  :key="tIdx"
                  class="px-2 py-0.5 rounded text-xs font-mono-code bg-gray-800/80 text-blue-300 border border-gray-700/60"
                >
                  {{ tech }}
                </span>
              </div>
            </div>
          </div>

          <div v-if="project.link" class="px-6 pb-6 pt-0">
            <a
              :href="project.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center space-x-2 text-xs font-mono-code text-blue-400 hover:text-blue-300 transition-colors"
            >
              <span>View Source / Demo</span>
              <span
                class="iconify"
                data-icon="mdi:arrow-top-right"
                data-width="16"
              ></span>
            </a>
          </div>
        </article>
      </div>
    </div>

    <!-- Pagination Dots & Status -->
    <div class="mt-6 flex items-center justify-center space-x-2">
      <button
        v-for="idx in pageCount"
        :key="idx"
        type="button"
        @click="scrollToIndex(idx - 1)"
        class="h-2 rounded-full transition-all duration-300 focus:outline-none"
        :class="
          currentIndex === idx - 1
            ? 'w-8 bg-blue-400'
            : 'w-2 bg-gray-700 hover:bg-gray-600'
        "
        :aria-label="`Go to slide ${idx}`"
      ></button>
    </div>

    <!-- GitHub CTA -->
    <div class="mt-12 text-center project-head">
      <a
        href="https://github.com/imotD"
        target="_blank"
        rel="noopener noreferrer"
        class="inline-flex items-center space-x-2 px-5 py-2.5 rounded-lg border border-gray-700 bg-gray-800/40 hover:bg-gray-800 hover:border-gray-600 text-gray-300 text-xs font-mono-code transition-all duration-200"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="16"
          height="16"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
        >
          <path
            d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"
          ></path>
        </svg>
        <span>Explore more repositories on GitHub</span>
      </a>
    </div>
  </section>
</template>

<script>
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
import velloImg from '@/assets/1.png';

gsap.registerPlugin(ScrollTrigger);

export default {
  name: 'Projects',
  data() {
    return {
      currentIndex: 0,
      maxIndex: 0,
      atStart: true,
      atEnd: false,
      projects: [
        {
          title: 'VELLO Portal',
          description: '',
          tags: [
            'Next.js',
            'TypeScript',
            'Spring Boot',
            'OracleDB',
            'Tailwind CSS',
            'Docker',
          ],
          image: velloImg,
          link: '',
        },
        {
          title: 'CMS Juragan Material',
          description: '',
          tags: ['Vue.js', 'JavaScript', 'Quasar', 'Vuex'],
          image:
            'https://ik.imagekit.io/p1ctur9/web/juragan-cms.png?updatedAt=1708748773972',
          link: '',
        },
        {
          title: 'CIMB Portal',
          description: '',
          tags: ['Vue.js', 'Vuex', 'JavaScript', 'Quasar'],
          image:
            'https://ik.imagekit.io/p1ctur9/web/client-bank.png?updatedAt=1708748726312',
          link: '',
        },
        {
          title: 'Modoc.id',
          description: '',
          // 'Mobility Doctor (Modoc) is a #1 community-commerce platform that provides Expert Services for your mobility needs. Mobility Doctor is dedicated to providing users with trusted information and transparent solution. Through our trust-based community platform, we aim to become Indonesias No.1 Mobility as a Service.',
          tags: [
            'Vue.js',
            'Tailwind CSS',
            'Nuxt.js',
            'JavaScript',
            'Vuex',
            'Micro Frontend',
          ],
          image:
            'https://ik.imagekit.io/p1ctur9/web/modoc?updatedAt=1708748613468',
          link: '',
        },
        {
          title: 'Atozpay Web',
          description: '',
          tags: ['JavaScript', 'Vue', 'HTML/SCSS', 'Vuetify'],
          image:
            'https://ik.imagekit.io/imG/project/project_atozpay_web_uU5xWLpA1.jpg',
          link: '',
        },
        {
          title: 'Museum Indonesia',
          description: '',
          tags: ['JavaScript', 'Vue.js', 'Nuxt.js', 'Vuetify'],
          image:
            'https://ik.imagekit.io/imG/project/projcet_songket_3QnnCtRxr.jpg',
          link: '',
        },
      ],
    };
  },
  computed: {
    pageCount() {
      return this.maxIndex + 1;
    },
  },
  mounted() {
    this.$nextTick(() => {
      this.updateCarouselState();
    });
    window.addEventListener('resize', this.updateCarouselState, {
      passive: true,
    });

    if (!window.matchMedia('(prefers-reduced-motion: no-preference)').matches) {
      return;
    }

    gsap.from('.project-head', {
      opacity: 0,
      y: 30,
      duration: 0.7,
      ease: 'power3.out',
      scrollTrigger: {
        trigger: '#projects',
        start: 'top 80%',
      },
    });

    gsap.from('.project-card', {
      opacity: 0,
      y: 40,
      duration: 0.7,
      stagger: 0.15,
      ease: 'power3.out',
      scrollTrigger: {
        trigger: '.project-card',
        start: 'top 85%',
      },
    });
  },
  beforeDestroy() {
    window.removeEventListener('resize', this.updateCarouselState);
  },
  methods: {
    getStepWidth() {
      const track = this.$refs.track;
      if (!track) return 320;
      const card = track.querySelector('.project-card');
      return card ? card.offsetWidth + 24 : 320;
    },
    updateCarouselState() {
      const track = this.$refs.track;
      if (!track) return;
      const maxScroll = Math.max(0, track.scrollWidth - track.clientWidth);
      const step = this.getStepWidth();
      const maxIndex = Math.max(0, Math.round(maxScroll / step));
      const atStart = track.scrollLeft <= 1;
      const atEnd = track.scrollLeft >= maxScroll - 1;
      let current = Math.round(track.scrollLeft / step);
      if (atEnd) current = maxIndex;
      if (atStart) current = 0;
      this.maxIndex = maxIndex;
      this.atStart = atStart;
      this.atEnd = atEnd;
      this.currentIndex = Math.min(Math.max(0, current), maxIndex);
    },
    slidePrev() {
      const track = this.$refs.track;
      if (!track) return;
      track.scrollBy({ left: -this.getStepWidth(), behavior: 'smooth' });
    },
    slideNext() {
      const track = this.$refs.track;
      if (!track) return;
      track.scrollBy({ left: this.getStepWidth(), behavior: 'smooth' });
    },
    scrollToIndex(idx) {
      const track = this.$refs.track;
      if (!track) return;
      track.scrollTo({ left: idx * this.getStepWidth(), behavior: 'smooth' });
    },
    handleScroll() {
      this.updateCarouselState();
    },
  },
};
</script>
