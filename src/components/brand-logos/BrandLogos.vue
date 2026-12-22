<script setup>
import { computed, ref } from 'vue'
import { activeDevice } from '../../composables/useDevicePreview.js'

const logoModules = import.meta.glob('../../images/brand-logos/*.webp', {
  eager: true,
  import: 'default',
})

const logos = Object.entries(logoModules)
  .sort(([a], [b]) => a.localeCompare(b))
  .map(([path, src]) => {
    const fileName = path.split('/').pop()?.replace('.webp', '') ?? 'Brand'
    return {
      name: fileName.replace(/-/g, ' '),
      src,
    }
  })

const isExpanded = ref(false)
const isMobileMode = computed(() => activeDevice.value === 'mobile')
const isDesktopOrTabletMode = computed(
  () => activeDevice.value === 'desktop' || activeDevice.value === 'tablet'
)
</script>

<template>
  <section
    class="w-full font-poppins"
    :class="
      isMobileMode
        ? 'px-4'
        : isDesktopOrTabletMode
          ? 'px-4 sm:px-6 lg:px-8 py-12 lg:py-14'
          : 'px-4 sm:px-6 lg:px-8 md:py-12 lg:py-14'
    "
  >
    <div class="max-w-[1600px] mx-auto flex flex-col items-center">
      <!-- Heading -->
      <h2
        class="font-poppins text-center tracking-tight text-[2rem] leading-[48px]"
        :class="
          isMobileMode
            ? 'mb-6'
            : isDesktopOrTabletMode
              ? 'mb-8'
              : 'mb-6 md:mb-8'
        "
      >
        <span class="block text-primary font-medium">Trusted by 500+</span>
        <span class="block text-black font-normal">dealers country wide.</span>
      </h2>

      <!-- Marquee / Expanded All-Brands Grid with Smooth Fade Transition -->
      <transition
        mode="out-in"
        enter-active-class="transition duration-300 ease-out"
        enter-from-class="opacity-0 translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-200 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <!-- Infinite Marquee with Left/Right Edge Fade -->
        <div
          v-if="!isExpanded"
          key="marquee"
          class="w-full flex flex-col items-center"
        >
          <div class="w-full overflow-hidden relative brand-fade-mask">
        <div
          class="flex w-max items-center animate-brand-marquee hover:[animation-play-state:paused]"
          :class="
            isMobileMode
              ? 'gap-8'
              : isDesktopOrTabletMode
                ? 'gap-12 lg:gap-16'
                : 'gap-8 md:gap-12 lg:gap-16'
          "
        >
          <!-- First set -->
          <div
            v-for="logo in logos"
            :key="`first-${logo.name}`"
            class="flex items-center justify-center shrink-0"
          >
            <img
              :src="logo.src"
              :alt="logo.name"
              loading="lazy"
              class="w-auto object-contain grayscale opacity-75 hover:grayscale-0 hover:opacity-100 transition-all duration-300 select-none"
              :class="
                isMobileMode
                  ? 'h-[48px] max-w-[140px]'
                  : isDesktopOrTabletMode
                    ? 'h-[56px] lg:h-[60px] max-w-[180px]'
                    : 'h-[48px] md:h-[56px] lg:h-[60px] max-w-[140px] md:max-w-[180px]'
              "
            />
          </div>

          <!-- Duplicate set for seamless loop -->
          <div
            v-for="logo in logos"
            :key="`second-${logo.name}`"
            aria-hidden="true"
            class="flex items-center justify-center shrink-0"
          >
            <img
              :src="logo.src"
              :alt="logo.name"
              loading="lazy"
              class="w-auto object-contain grayscale opacity-75 hover:grayscale-0 hover:opacity-100 transition-all duration-300 select-none"
              :class="
                isMobileMode
                  ? 'h-[48px] max-w-[140px]'
                  : isDesktopOrTabletMode
                    ? 'h-[56px] lg:h-[60px] max-w-[180px]'
                    : 'h-[48px] md:h-[56px] lg:h-[60px] max-w-[140px] md:max-w-[180px]'
              "
            />
          </div>
        </div>
          </div>

          <!-- Down Chevron Toggle -->
          <button
            type="button"
            class="mt-6 p-2 text-neutral-500 hover:text-primary transition-colors cursor-pointer focus:outline-none"
            :aria-expanded="isExpanded"
            aria-label="View all brand logos"
            @click="isExpanded = true"
          >
            <svg
              class="w-5 h-5 transition-transform duration-300"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <polyline points="6 9 12 15 18 9" />
            </svg>
          </button>
        </div>

        <!-- Expanded All-Brands Grid with Sticky Hovering Close Chevron -->
        <div
          v-else
          key="expanded"
          class="w-full relative flex flex-col items-center"
        >
          <div
            class="w-full grid items-center justify-items-center gap-6"
            :class="
              isMobileMode
                ? 'grid-cols-3'
                : isDesktopOrTabletMode
                  ? 'grid-cols-4 md:grid-cols-6 lg:grid-cols-8'
                  : 'grid-cols-3 sm:grid-cols-4 md:grid-cols-6 lg:grid-cols-8'
            "
          >
            <div
              v-for="logo in logos"
              :key="`grid-${logo.name}`"
              class="flex items-center justify-center p-2"
            >
              <img
                :src="logo.src"
                :alt="logo.name"
                loading="lazy"
                class="h-[52px] w-auto max-w-[160px] object-contain grayscale opacity-75 hover:grayscale-0 hover:opacity-100 transition-all duration-300 select-none"
              />
            </div>
          </div>

          <!-- Sticky Hovering Up-Chevron (tracks scroll until end of list) -->
          <div class="sticky bottom-5 z-20 mt-6 flex justify-center pointer-events-none">
            <button
              type="button"
              class="pointer-events-auto flex items-center justify-center w-10 h-10 rounded-full bg-white/95 backdrop-blur-md border border-neutral-200 shadow-[0_6px_20px_rgba(0,0,0,0.12)] text-neutral-700 hover:text-primary hover:border-primary/40 transition-all duration-200 cursor-pointer focus:outline-none"
              :aria-expanded="isExpanded"
              aria-label="Collapse brand logos"
              @click="isExpanded = false"
            >
              <svg
                class="w-5 h-5 rotate-180"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <polyline points="6 9 12 15 18 9" />
              </svg>
            </button>
          </div>
        </div>
      </transition>
    </div>
  </section>
</template>

<style scoped>
.brand-fade-mask {
  -webkit-mask-image: linear-gradient(
    to right,
    transparent 0%,
    black 12%,
    black 88%,
    transparent 100%
  );
  mask-image: linear-gradient(
    to right,
    transparent 0%,
    black 12%,
    black 88%,
    transparent 100%
  );
}

@keyframes brand-marquee {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-50%);
  }
}

.animate-brand-marquee {
  animation: brand-marquee 80s linear infinite;
}
</style>
