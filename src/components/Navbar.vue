<template>
  <nav class="nav-glass">
    <div class="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">
      <a href="#" class="flex items-center space-x-3 group">
        <img
          width="34"
          height="34"
          src="../assets/logo.png"
          alt="logo"
          class="transition-transform group-hover:scale-105"
        />
        <span
          class="font-bold text-light text-base tracking-tight font-mono-code"
        >
          TOMDEV
          <span class="text-blue-400">.</span>
        </span>
      </a>

      <!-- Desktop Links -->
      <div class="hidden md:flex items-center space-x-8 text-sm">
        <a
          href="#projects"
          class="text-gray-300 hover:text-white transition-colors duration-200"
        >
          Projects
        </a>
        <a
          href="#skills"
          class="text-gray-300 hover:text-white transition-colors duration-200"
        >
          Skills
        </a>
        <a
          href="#contact"
          class="text-gray-300 hover:text-white transition-colors duration-200"
        >
          Contact
        </a>
        <a
          href="https://drive.google.com/file/d/1K2bN7eHiUoN7PleORrVAAu2tDTb7kXGi/view?usp=sharing"
          target="_blank"
          rel="noopener noreferrer"
          class="px-4 py-1.5 rounded-full border border-blue-400/50 text-blue-300 hover:bg-blue-500/10 hover:border-blue-400 text-xs font-mono-code transition-all duration-200"
        >
          Resume
        </a>
        <button
          type="button"
          @click="$emit('toggle-theme')"
          class="theme-toggle-btn p-2 rounded-lg text-gray-300 hover:text-white focus:outline-none transition-colors"
          :aria-label="
            theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'
          "
        >
          <span
            class="iconify"
            :data-icon="
              theme === 'dark' ? 'mdi:weather-sunny' : 'mdi:weather-night'
            "
            data-width="20"
          ></span>
        </button>
      </div>

      <!-- Mobile Button & Theme Switch -->
      <div class="flex items-center space-x-2 md:hidden">
        <button
          type="button"
          @click="$emit('toggle-theme')"
          class="theme-toggle-btn p-2 rounded-lg text-gray-300 hover:text-white focus:outline-none transition-colors"
          :aria-label="
            theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'
          "
        >
          <span
            class="iconify"
            :data-icon="
              theme === 'dark' ? 'mdi:weather-sunny' : 'mdi:weather-night'
            "
            data-width="20"
          ></span>
        </button>
        <button
          type="button"
          @click="isOpen = !isOpen"
          class="mobile-pill-btn inline-flex items-center space-x-2 px-3 py-1.5 rounded-full border border-gray-700/80 bg-gray-800/70 text-gray-200 hover:text-white focus:outline-none backdrop-filter backdrop-blur-md transition-all duration-200 shadow-sm"
          aria-label="Toggle Navigation"
        >
          <span class="text-xs font-mono-code font-medium">
            {{ isOpen ? 'CLOSE' : 'MENU' }}
          </span>
          <span
            class="iconify transform transition-transform duration-300"
            :class="isOpen ? 'rotate-90' : 'rotate-0'"
            :data-icon="isOpen ? 'mdi:close' : 'mdi:menu'"
            data-width="18"
          ></span>
        </button>
      </div>
    </div>

    <!-- Mobile Menu dropdown -->
    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition duration-150 ease-in"
      leave-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
      <div
        v-show="isOpen"
        class="mobile-drawer md:hidden border-t border-gray-800 bg-gray-900/95 backdrop-filter backdrop-blur-xl px-6 py-5 shadow-2xl"
      >
        <div class="flex flex-col space-y-1">
          <a
            href="#projects"
            @click="isOpen = false"
            class="mobile-nav-link flex items-center justify-between py-3 px-3 rounded-lg text-sm font-medium text-gray-200 hover:text-white hover:bg-gray-800/50 border-b border-gray-800/60 transition-colors"
          >
            <span class="flex items-center space-x-3">
              <span class="text-blue-400 font-mono-code text-xs">01.</span>
              <span>Projects</span>
            </span>
            <span
              class="iconify text-gray-500"
              data-icon="mdi:folder-outline"
              data-width="18"
            ></span>
          </a>
          <a
            href="#skills"
            @click="isOpen = false"
            class="mobile-nav-link flex items-center justify-between py-3 px-3 rounded-lg text-sm font-medium text-gray-200 hover:text-white hover:bg-gray-800/50 border-b border-gray-800/60 transition-colors"
          >
            <span class="flex items-center space-x-3">
              <span class="text-blue-400 font-mono-code text-xs">02.</span>
              <span>Skills</span>
            </span>
            <span
              class="iconify text-gray-500"
              data-icon="mdi:code-tags"
              data-width="18"
            ></span>
          </a>
          <a
            href="#contact"
            @click="isOpen = false"
            class="mobile-nav-link flex items-center justify-between py-3 px-3 rounded-lg text-sm font-medium text-gray-200 hover:text-white hover:bg-gray-800/50 transition-colors"
          >
            <span class="flex items-center space-x-3">
              <span class="text-blue-400 font-mono-code text-xs">03.</span>
              <span>Contact</span>
            </span>
            <span
              class="iconify text-gray-500"
              data-icon="mdi:email-outline"
              data-width="18"
            ></span>
          </a>

          <div class="pt-4 flex flex-col space-y-2">
            <a
              href="https://drive.google.com/file/d/1K2bN7eHiUoN7PleORrVAAu2tDTb7kXGi/view?usp=sharing"
              target="_blank"
              rel="noopener noreferrer"
              @click="isOpen = false"
              class="w-full text-center py-2.5 rounded-lg border border-blue-400/50 text-blue-300 hover:bg-blue-500/10 text-xs font-mono-code transition-all"
            >
              Resume
            </a>
          </div>
        </div>
      </div>
    </transition>
  </nav>
</template>

<script>
export default {
  name: 'Navbar',
  props: {
    theme: {
      type: String,
      default: 'dark',
    },
  },
  data() {
    return {
      isOpen: false,
    };
  },
};
</script>
