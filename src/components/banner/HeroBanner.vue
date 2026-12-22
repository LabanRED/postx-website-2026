<script setup>
import { computed } from 'vue'
import defaultDesktopBanner from '../../images/postx-desktop-hero-banner.webp.webp'
import mobileLoginMockup from '../../images/postx-hero-banner-image.webp'
import { activeDevice } from '../../composables/useDevicePreview.js'

defineProps({
  desktopImage: {
    type: String,
    default: defaultDesktopBanner,
  },
  mobileImage: {
    type: String,
    default: mobileLoginMockup,
  },
  imageAlt: {
    type: String,
    default: 'PostX mobile login screen mockup',
  },
  title: {
    type: String,
    default: 'From First Click to Final Sale. One Platform for Every Conversation.',
  },
  subtitle: {
    type: String,
    default:
      'PostX unifies WhatsApp, social media, live chat, and AI-powered assistants into a single command centre - purpose-built for motor dealerships and beyond. Publish content, manage every message, generate leads, and turn conversations into sales.',
  },
  primaryCtaText: {
    type: String,
    default: 'Book Demo',
  },
  primaryCtaHref: {
    type: String,
    default: '#contact',
  },
  secondaryCtaText: {
    type: String,
    default: 'Explore Features',
  },
  secondaryCtaHref: {
    type: String,
    default: '#what-is-postx',
  },
})

const desktopVisibilityClass = computed(() => {
  if (activeDevice.value === 'mobile') return 'hidden'
  if (activeDevice.value === 'desktop' || activeDevice.value === 'tablet') return 'block'
  return 'hidden md:block'
})

const mobileVisibilityClass = computed(() => {
  if (activeDevice.value === 'mobile') return 'block'
  if (activeDevice.value === 'desktop' || activeDevice.value === 'tablet') return 'hidden'
  return 'block md:hidden'
})
</script>

<template>
  <section class="w-full font-poppins !mt-0">
    <!-- Desktop & Tablet Banner -->
    <div :class="desktopVisibilityClass" class="px-[20px]">
      <div class="max-w-[1600px] mx-auto relative w-full">
        <img
          :src="desktopImage"
          :alt="imageAlt"
          class="w-full h-auto block select-none"
        />

        <div
          class="absolute inset-x-0 bottom-0 top-[14%] flex items-center px-8 md:px-12 lg:px-16 xl:px-20"
        >
          <div class="max-w-[54%] lg:max-w-[50%] flex flex-col items-start gap-4 lg:gap-6">
            <h1
              class="font-poppins font-medium text-black text-2xl md:text-3xl lg:text-4xl xl:text-[46px] leading-[1.2] tracking-tight"
            >
              {{ title }}
            </h1>
            <p class="text-sm lg:text-base text-neutral-700 font-normal max-w-lg">
              {{ subtitle }}
            </p>
            <div class="flex flex-wrap items-center gap-3">
              <a :href="primaryCtaHref" class="btn btn-primary">
                {{ primaryCtaText }}
              </a>
              <a :href="secondaryCtaHref" class="btn btn-primary-outline">
                {{ secondaryCtaText }}
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Mobile Hero (Gradient + Centered Copy + Dual CTAs + Phone Mockup) -->
    <div
      :class="mobileVisibilityClass"
      class="relative w-full -mt-20 pt-28 px-[20px]"
      style="background: linear-gradient(180deg, #16B0CC 0%, #38BAD3 38%, #8DD8E6 68%, #f7f6f5 94%);"
    >
      <div class="flex flex-col items-center text-center gap-4">
        <h1 class="animate-hero-title font-poppins font-medium text-white !text-[32px] leading-[36px] tracking-tight max-w-[340px]">
          {{ title }}
        </h1>

        <p class="animate-hero-subtitle text-[13px] leading-[1.6] font-normal text-white/95 max-w-[340px]">
          {{ subtitle }}
        </p>

        <!-- Dual Pill CTAs -->
        <div class="animate-hero-cta flex flex-wrap items-center justify-center gap-3 mt-2 w-full">
          <a
            :href="primaryCtaHref"
            class="btn bg-white text-primary hover:bg-neutral-100 !px-6 !py-3.5 text-[13px] font-medium shadow-sm"
          >
            {{ primaryCtaText }}
          </a>
          <a
            :href="secondaryCtaHref"
            class="btn bg-black/20 text-white border border-white/20 hover:bg-black/30 !px-6 !py-3.5 text-[13px] font-medium"
          >
            {{ secondaryCtaText }}
          </a>
        </div>

        <!-- Phone Mockup with Bottom Fade to White (Full-bleed to right edge) -->
        <div class="animate-hero-phone relative -mx-[20px] w-[calc(100%+40px)] mt-6 flex justify-end overflow-hidden">
          <img
            :src="mobileImage"
            :alt="imageAlt"
            class="animate-hero-phone-float h-[560px] w-auto max-w-none object-contain block select-none"
          />
          <div
            aria-hidden="true"
            class="pointer-events-none absolute inset-x-0 bottom-0 h-20"
            style="background: linear-gradient(180deg, rgba(247,246,245,0) 0%, #f7f6f5 100%);"
          />
        </div>
      </div>
    </div>
  </section>
</template>
