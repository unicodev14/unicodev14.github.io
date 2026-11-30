<template>
  <footer id="contact" class="section max-w-5xl mx-auto px-6 pt-16 pb-28">
    <div class="bento-card p-8 md:p-12 relative overflow-hidden">
      <!-- Glow background inside CTA card -->
      <div class="absolute -right-16 -top-16 w-64 h-64 bg-blue-500/10 rounded-full blur-3xl pointer-events-none"></div>

      <div class="flex flex-col md:flex-row md:items-center justify-between gap-8 relative z-10">
        <div class="space-y-4 max-w-lg">
          <div class="inline-flex items-center space-x-2 text-xs font-mono-code text-blue-400">
            <span class="status-dot"></span>
            <span>Get In Touch</span>
          </div>
          <h2 class="text-3xl md:text-4xl font-extrabold text-light tracking-tight">
            Let’s build something exceptional together.
          </h2>
          <p class="text-gray-400 text-sm md:text-base leading-relaxed">
            Whether you have a specific role in mind, need a tailored frontend solution, or just want to discuss modern web development, my inbox is always open.
          </p>
        </div>

        <div class="flex flex-col sm:flex-row md:flex-col items-start md:items-end gap-3 flex-shrink-0">
          <a
            :href="`mailto:${email}`"
            class="inline-flex items-center space-x-2 px-6 py-3 rounded-lg bg-blue-600 hover:bg-blue-500 text-white font-medium text-sm transition-all duration-200 shadow-lg shadow-blue-500/20"
          >
            <span class="iconify" data-icon="mdi:email-outline" data-width="18"></span>
            <span>Say Hello</span>
          </a>
          <span class="text-xs font-mono-code text-gray-400">
            {{ email }}
          </span>
        </div>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'Footer',
  data() {
    return {
      email: 'tommy.alhamra@gmail.com',
    };
  },
};
</script>