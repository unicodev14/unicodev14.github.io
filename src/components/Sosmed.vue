<template>
  <div class="sosmed">
    <!-- Desktop Left Sticky Sidebar -->
    <div class="sosmed--left hidden md:flex flex-col items-center space-y-5">
      <div v-for="(icon, i) in icons" :key="i">
        <a
          :href="icon.link"
          target="_blank"
          rel="noopener noreferrer"
          :aria-label="icon.label"
          class="sosmed-item text-gray-400 hover:text-blue-400 block"
          @mouseenter="onMouseEnter($event, i)"
          @mouseleave="onMouseLeave($event)"
        >
          <span
            class="iconify"
            :data-icon="`mdi:${icon.icon}`"
            data-width="20"
          ></span>
        </a>
      </div>
      <div class="w-px h-20 bg-gray-800 sosmed-line"></div>
    </div>

    <!-- Mobile Social List + Footer Copyright Bottom -->
    <div class="max-w-5xl mx-auto px-6 pb-12">
      <div class="flex justify-center space-x-6 md:hidden mb-6">
        <a
          v-for="(icon, i) in icons"
          :key="i"
          :href="icon.link"
          target="_blank"
          rel="noopener noreferrer"
          :aria-label="icon.label"
          class="sosmed-item text-gray-400 hover:text-blue-400 p-2 block"
          @mouseenter="onMouseEnter($event, i)"
          @mouseleave="onMouseLeave($event)"
        >
          <span
            class="iconify"
            :data-icon="`mdi:${icon.icon}`"
            data-width="22"
          ></span>
        </a>
      </div>

      <div class="text-center text-xs text-gray-500 font-mono-code copyright-text">
        Designed with Hope
        <br />
        &copy; {{ currentYear }} Tommy Alhamra. All rights reserved.
      </div>
    </div>
  </div>
</template>

<script>
import gsap from 'gsap';

export default {
  name: 'Sosmed',
  data() {
    return {
      currentYear: new Date().getFullYear(),
      icons: [
        {
          label: 'GitHub',
          icon: 'github',
          link: 'https://github.com/imotD',
        },
        {
          label: 'LinkedIn',
          icon: 'linkedin',
          link: 'https://www.linkedin.com/in/tommy-alhamra/',
        },
        {
          label: 'Medium',
          icon: 'book-open-variant',
          link: 'https://tommyalhamra.medium.com/',
        },
        {
          label: 'Website',
          icon: 'web',
          link: 'https://tomlabs.web.id/',
        },
      ],
    };
  },
  methods: {
    canAnimate() {
      return window.matchMedia('(prefers-reduced-motion: no-preference)').matches;
    },
    onMouseEnter(event, index) {
      if (!this.canAnimate()) return;
      const rotation = index % 2 === 0 ? 8 : -8;
      gsap.to(event.currentTarget, {
        scale: 1.25,
        y: -4,
        rotation,
        duration: 0.3,
        ease: 'back.out(2)',
      });
    },
    onMouseLeave(event) {
      if (!this.canAnimate()) return;
      gsap.to(event.currentTarget, {
        scale: 1,
        y: 0,
        rotation: 0,
        duration: 0.25,
        ease: 'power2.out',
      });
    },
  },
};
</script>
