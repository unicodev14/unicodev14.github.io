<template>
  <section id="skills" class="section max-w-5xl mx-auto px-6 py-20">
    <div class="mb-12 skill-head">
      <div class="flex items-center space-x-3 mb-2">
        <span class="text-blue-400 font-mono-code text-sm">02.</span>
        <h2
          class="text-2xl md:text-3xl font-extrabold text-light tracking-tight"
        >
          Stack & Skills
        </h2>
        <div class="h-px bg-gray-800 flex-grow max-w-xs ml-4"></div>
      </div>
      <p class="text-gray-400 text-sm md:text-base max-w-2xl">
        Technologies, frameworks, and developer workflows I actively leverage to
        deliver production-grade applications.
      </p>
    </div>

    <!-- Bento Grid Tech Stack -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
      <div
        v-for="(group, gIdx) in skillGroups"
        :key="gIdx"
        class="bento-card skill-card p-6 flex flex-col justify-between"
      >
        <div>
          <!-- Group Header -->
          <div class="flex items-center space-x-3 mb-6">
            <div
              class="p-2.5 rounded-lg bg-blue-500/10 border border-blue-500/20 text-blue-400"
            >
              <span
                class="iconify"
                :data-icon="group.icon"
                data-width="24"
              ></span>
            </div>
            <div>
              <h3 class="font-bold text-light text-base">{{ group.title }}</h3>
              <p class="text-xs text-gray-400">{{ group.subtitle }}</p>
            </div>
          </div>

          <!-- Items list -->
          <div class="space-y-3">
            <div
              v-for="(item, iIdx) in group.skills"
              :key="iIdx"
              class="flex items-center p-2 rounded-lg bg-gray-900/40 border border-gray-800/80 hover:border-gray-700 transition-colors"
            >
              <div class="flex items-center space-x-2.5">
                <span
                  class="iconify text-gray-400"
                  :data-icon="item.icon"
                  data-width="18"
                ></span>
                <span class="text-xs font-mono-code text-gray-200">
                  {{ item.name }}
                </span>
              </div>
            </div>
          </div>
        </div>

        <div class="mt-6 pt-4 border-t border-gray-800/80">
          <p class="text-xs text-gray-400 leading-relaxed">
            {{ group.summary }}
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

export default {
  name: 'Skill',
  data() {
    return {
      skillGroups: [
        {
          title: 'Frontend Core',
          subtitle: 'Web foundations',
          icon: 'mdi:code-tags',
          summary:
            'Semantic markup, accessibility, responsive UI architecture, and modern JavaScript standards.',
          skills: [
            {
              name: 'JavaScript (ES6+)',
              icon: 'mdi:language-javascript',
            },
            {
              name: 'TypeScript',
              icon: 'mdi:language-typescript',
            },
            {
              name: 'HTML5 & CSS3',
              icon: 'mdi:language-html5',
            },
            { name: 'Tailwind CSS', icon: 'mdi:tailwind' },
          ],
        },
        {
          title: 'Ecosystem & Framework',
          subtitle: 'Component-driven dev',
          icon: 'mdi:layers-triple-outline',
          summary:
            'Single page applications, state persistence, reactive systems, and SSR frameworks.',
          skills: [
            { name: 'Vue.js (2 & 3)', icon: 'mdi:vuejs' },
            { name: 'React.js', icon: 'mdi:react' },
            {
              name: 'Next.js /  Nuxt.js',
              icon: 'mdi:application-brackets-outline',
            },
            {
              name: 'Vuex / Pinia',
              icon: 'mdi:state-machine',
            },
          ],
        },
        {
          title: 'Tools & Backend',
          subtitle: 'Delivery & integration',
          icon: 'mdi:server-network',
          summary:
            'API integration, database queries, tooling setups, and Git collaborative workflows.',
          skills: [
            {
              name: 'REST & GraphQL APIs',
              icon: 'mdi:api',
            },
            {
              name: 'Node.js, Express & Spring Boot',
              icon: 'mdi:nodejs',
            },
            {
              name: 'Git & GitHub Workflow',
              icon: 'mdi:git',
            },
            {
              name: 'PostgreSQL & OracleDB',
              icon: 'mdi:database',
            },
          ],
        },
      ],
    };
  },
  mounted() {
    if (!window.matchMedia('(prefers-reduced-motion: no-preference)').matches) {
      return;
    }

    gsap.from('.skill-head', {
      opacity: 0,
      y: 30,
      duration: 0.7,
      ease: 'power3.out',
      scrollTrigger: {
        trigger: '#skills',
        start: 'top 80%',
      },
    });

    gsap.from('.skill-card', {
      opacity: 0,
      y: 40,
      duration: 0.7,
      stagger: 0.15,
      ease: 'power3.out',
      scrollTrigger: {
        trigger: '.skill-card',
        start: 'top 85%',
      },
    });
  },
};
</script>
