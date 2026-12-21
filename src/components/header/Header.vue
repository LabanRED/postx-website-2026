<script setup>
import { ref } from 'vue'
import postxLogo from '../../images/post-x-logo.svg'
import { activeDevice, isMobileMenuOpen, isScrolled } from '../../composables/useDevicePreview.js'

const isServicesOpen = ref(false)
const isMobileServicesOpen = ref(false)

const services = [
  { name: 'Unified Inbox', href: '#unified-Inbox' },
  { name: 'Posting', href: '#posting' },
  { name: 'Frames', href: '#frames' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'LiveChat AI', href: '#livechat-ai' },
]

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
  if (!isMobileMenuOpen.value) {
    isMobileServicesOpen.value = false
  }
}
</script>

<template>
  <header
    class="w-full font-poppins sticky top-0 z-50 animate-nav-enter transition-all duration-250"
    :class="[
      activeDevice === 'mobile' ? 'px-[20px] pt-4 pb-3' : activeDevice === 'tablet' ? 'px-6 pt-5' : 'px-4 sm:px-6 lg:px-8 pt-4 sm:pt-6',
      activeDevice === 'mobile' && isMobileMenuOpen
        ? 'bg-[#F5F5F5]'
        : activeDevice === 'mobile' && isScrolled
          ? 'bg-[#16B0CC] shadow-sm'
          : 'bg-transparent',
    ]"
  >
    <div class="max-w-[1600px] mx-auto">
      <!-- Navbar Container -->
      <nav
        aria-label="Main Navigation"
        class="flex items-center justify-between transition-colors duration-250"
        :class="
          activeDevice === 'mobile'
            ? (isMobileMenuOpen ? 'h-12 bg-transparent text-neutral-900' : 'h-12 bg-transparent text-white')
            : activeDevice === 'tablet'
              ? 'px-6 h-16 bg-black text-white rounded-full border border-white/10 shadow-2xl'
              : 'px-6 sm:px-8 lg:px-10 h-16 md:h-20 lg:h-24 bg-black text-white rounded-full border border-white/10 shadow-2xl'
        "
      >
        <!-- Logo -->
        <a href="/" class="flex items-center group focus:outline-none shrink-0" @click="isMobileMenuOpen = false">
          <img
            :src="postxLogo"
            alt="PostX Logo"
            class="object-contain select-none transition-all duration-250 group-hover:opacity-90"
            :class="
              activeDevice === 'mobile'
                ? (isMobileMenuOpen ? 'w-[120px] h-[34.7px] brightness-0' : 'w-[120px] h-[34.7px] brightness-0 invert')
                : activeDevice === 'tablet'
                  ? 'h-7 w-auto opacity-90'
                  : 'h-7 sm:h-8 md:h-9 lg:h-10 w-auto opacity-90'
            "
          />
        </a>

        <!-- Desktop Navigation Links (Responsive / Device-mode aware) -->
        <ul
          class="items-center gap-8 lg:gap-12 text-sm lg:text-base font-normal tracking-wide text-neutral-300"
          :class="activeDevice === 'mobile' || activeDevice === 'tablet' ? 'hidden' : (activeDevice === 'desktop' ? 'flex' : 'hidden md:flex')"
        >
          <!-- Services Dropdown -->
          <li
            class="relative"
            @mouseenter="isServicesOpen = true"
            @mouseleave="isServicesOpen = false"
          >
            <button
              type="button"
              class="flex items-center gap-1.5 hover:text-white transition-colors duration-200 py-2 cursor-pointer focus:outline-none"
              :aria-expanded="isServicesOpen"
              @click="isServicesOpen = !isServicesOpen"
            >
              <span>Services</span>
              <svg
                class="w-3.5 h-3.5 transition-transform duration-200"
                :class="{ 'rotate-180': isServicesOpen }"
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

            <!-- Floating Sub Menu -->
            <transition
              enter-active-class="transition duration-150 ease-out"
              enter-from-class="opacity-0 translate-y-1 scale-95"
              enter-to-class="opacity-100 translate-y-0 scale-100"
              leave-active-class="transition duration-100 ease-in"
              leave-from-class="opacity-100 translate-y-0 scale-100"
              leave-to-class="opacity-0 translate-y-1 scale-95"
            >
              <div
                v-if="isServicesOpen"
                class="absolute left-1/2 -translate-x-1/2 top-full pt-2 w-48 z-50"
              >
                <ul class="bg-black/95 backdrop-blur-md border border-white/10 rounded-2xl py-2 shadow-2xl overflow-hidden">
                  <li v-for="service in services" :key="service.name">
                    <a
                      :href="service.href"
                      class="block px-4 py-2.5 text-sm text-neutral-300 hover:text-white hover:bg-white/10 transition-colors duration-150"
                      @click="isServicesOpen = false"
                    >
                      {{ service.name }}
                    </a>
                  </li>
                </ul>
              </div>
            </transition>
          </li>

          <li>
            <a
              href="#blogs"
              class="hover:text-white transition-colors duration-200"
            >
              Blogs
            </a>
          </li>

          <li>
            <a
              href="#about"
              class="hover:text-white transition-colors duration-200"
            >
              About
            </a>
          </li>
        </ul>

        <!-- Right Side: Search + CTA + Hamburger -->
        <div class="flex items-center gap-3 sm:gap-4">
          <!-- Mobile Search Icon Button -->
          <button
            v-if="activeDevice === 'mobile'"
            type="button"
            class="flex items-center justify-center p-2 hover:opacity-80 focus:outline-none transition-colors duration-250 cursor-pointer"
            :class="isMobileMenuOpen ? 'text-neutral-900' : 'text-white'"
            aria-label="Search"
          >
            <svg
              class="w-6 h-6"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <circle cx="11" cy="11" r="8" />
              <line x1="21" y1="21" x2="16.65" y2="16.65" />
            </svg>
          </button>

          <!-- Desktop CTA Button -->
          <div
            class="items-center"
            :class="activeDevice === 'mobile' || activeDevice === 'tablet' ? 'hidden' : (activeDevice === 'desktop' ? 'flex' : 'hidden md:flex')"
          >
            <a
              href="#contact"
              class="btn btn-secondary text-sm font-medium"
            >
              Contact us
            </a>
          </div>

          <!-- Mobile / Tablet Menu Button (48×48, radius 10px, white 10% fill, 10px padding) -->
          <button
            type="button"
            class="items-center justify-center w-[48px] h-[48px] p-[10px] rounded-[10px] focus:outline-none transition-all duration-250 cursor-pointer shrink-0"
            :class="[
              activeDevice === 'desktop' ? 'hidden' : (activeDevice === 'mobile' || activeDevice === 'tablet' ? 'flex' : 'flex md:hidden'),
              isMobileMenuOpen
                ? 'bg-black/5 border border-neutral-900 text-neutral-900 hover:bg-black/10'
                : 'bg-white/10 border border-transparent text-white hover:bg-white/20',
            ]"
            :aria-expanded="isMobileMenuOpen"
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <svg
              v-if="!isMobileMenuOpen"
              class="w-[25px] h-[18px]"
              viewBox="0 0 25 18"
              fill="none"
              stroke="currentColor"
              stroke-width="2.2"
              stroke-linecap="round"
            >
              <line x1="1.1" y1="1.5" x2="23.9" y2="1.5" />
              <line x1="1.1" y1="9" x2="23.9" y2="9" />
              <line x1="1.1" y1="16.5" x2="23.9" y2="16.5" />
            </svg>
            <svg
              v-else
              class="w-[22px] h-[22px]"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2.2"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <line x1="18" y1="6" x2="6" y2="18" />
              <line x1="6" y1="6" x2="18" y2="18" />
            </svg>
          </button>
        </div>
      </nav>

      <!-- Full-Screen Light Mobile Menu Overlay -->
      <transition
        enter-active-class="transition duration-250 ease-out"
        enter-from-class="opacity-0 scale-[0.96]"
        enter-to-class="opacity-100 scale-100"
        leave-active-class="transition duration-200 ease-in"
        leave-from-class="opacity-100 scale-100"
        leave-to-class="opacity-0 scale-[0.96]"
      >
        <div
          v-if="isMobileMenuOpen"
          class="absolute left-0 right-0 top-full bg-[#F5F5F5] min-h-[100dvh] px-[20px] pt-4 pb-12 origin-top"
          :class="activeDevice === 'desktop' ? 'hidden' : (activeDevice === 'mobile' || activeDevice === 'tablet' ? 'block' : 'block md:hidden')"
        >
          <div class="flex flex-col">
            <!-- Mobile Services Collapsible -->
            <div class="border-b border-neutral-200">
              <button
                type="button"
                class="w-full py-5 text-[20px] font-medium text-neutral-900 hover:text-primary transition-colors flex items-center justify-between cursor-pointer"
                @click="isMobileServicesOpen = !isMobileServicesOpen"
              >
                <span>Services</span>
                <svg
                  class="w-5 h-5 transition-transform duration-200 text-neutral-500"
                  :class="{ 'rotate-180 text-neutral-900': isMobileServicesOpen }"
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
              <div
                v-if="isMobileServicesOpen"
                class="pb-4 pl-3 space-y-2.5"
              >
                <a
                  v-for="service in services"
                  :key="service.name"
                  :href="service.href"
                  class="block py-1 text-[16px] font-normal text-neutral-600 hover:text-primary transition-colors"
                  @click="isMobileMenuOpen = false"
                >
                  {{ service.name }}
                </a>
              </div>
            </div>

            <a
              href="#blogs"
              class="py-5 text-[20px] font-medium text-neutral-900 hover:text-primary border-b border-neutral-200 transition-colors"
              @click="isMobileMenuOpen = false"
            >
              Blogs
            </a>

            <a
              href="#about"
              class="py-5 text-[20px] font-medium text-neutral-900 hover:text-primary border-b border-neutral-200 transition-colors"
              @click="isMobileMenuOpen = false"
            >
              About
            </a>

            <div class="pt-6">
              <a
                href="#contact"
                class="btn btn-primary w-full text-center"
                @click="isMobileMenuOpen = false"
              >
                Contact us
              </a>
            </div>
          </div>
        </div>
      </transition>
    </div>
  </header>
</template>
