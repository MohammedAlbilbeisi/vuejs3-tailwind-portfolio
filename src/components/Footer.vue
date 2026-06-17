<template>
  <footer class="relative bg-gray-900/80 border-t border-blue-500/20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-16">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-12">
        <!-- Brand -->
        <div class="flex flex-col items-center md:items-start">
          <h3 class="text-2xl font-bold text-white mb-4">
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-cyan-400">
              Mary.dev
            </span>
          </h3>
          <p class="text-blue-200 text-sm leading-relaxed mb-6 text-center md:text-left">
            Full-Stack Developer & UI/UX Designer creating digital experiences that combine innovation with elegant design.
          </p>
          <div class="flex gap-4">
            <a href="#" class="p-2 bg-blue-500/20 border border-blue-400/30 rounded-lg text-blue-400 hover:bg-blue-500/30 transition-all">
              <EnvelopeIcon class="w-5 h-5" />
            </a>
            <a href="#" class="p-2 bg-cyan-500/20 border border-cyan-400/30 rounded-lg text-cyan-400 hover:bg-cyan-500/30 transition-all">
              <PhoneIcon class="w-5 h-5" />
            </a>
            <a href="#" class="p-2 bg-pink-500/20 border border-pink-400/30 rounded-lg text-pink-400 hover:bg-pink-500/30 transition-all">
              <ShareIcon class="w-5 h-5" />
            </a>
          </div>
        </div>
        
        <!-- Quick Links -->
        <div class="flex flex-col items-center">
          <h3 class="text-white font-semibold mb-6">Quick Links</h3>
          <ul class="space-y-3">
            <li v-for="link in quickLinks" :key="link.name">
              <a 
                :href="link.href" 
                @click="scrollToSection(link.href)"
                class="text-blue-200 hover:text-blue-400 text-sm transition-colors flex items-center gap-2">
                <span class="text-cyan-400">→</span> {{ link.name }}
              </a>
            </li>
          </ul>
        </div>
        
        <!-- Services -->
        <div class="flex flex-col items-center md:items-end">
          <h3 class="text-white font-semibold mb-6">Services</h3>
          <ul class="space-y-3 text-center md:text-right">
            <li v-for="service in services" :key="service">
              <a href="#" class="text-blue-200 hover:text-blue-400 text-sm transition-colors flex items-center gap-2 justify-center md:justify-end">
                <span class="text-blue-400">•</span> {{ service }}
              </a>
            </li>
          </ul>
        </div>
      </div>
      
      <!-- Bottom Bar -->
      <div class="border-t border-blue-500/20 mt-12 pt-8 flex flex-col md:flex-row justify-between items-center">
        <p class="text-blue-300 text-sm text-center md:text-left mb-4 md:mb-0">
          © 2024 Mary. All rights reserved.
        </p>
        <div class="flex gap-6 flex-wrap justify-center">
          <a href="#" class="text-blue-400 text-sm hover:text-blue-300 transition-colors">
            Privacy Policy
          </a>
          <a href="#" class="text-blue-400 text-sm hover:text-blue-300 transition-colors">
            Terms of Service
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { EnvelopeIcon, PhoneIcon, ShareIcon } from '@heroicons/vue/24/outline';

const quickLinks = [
  { name: "Home", href: "#home" },
  { name: "About", href: "#about" },
  { name: "Services", href: "#services" },
  { name: "Projects", href: "#projects" },
  { name: "Testimonials", href: "#testimonials" },
  { name: "Contact", href: "#contact" },
]

const services = [
  'Web Development',
  'Mobile Development',
  'UI/UX Design',
  'Technical Writing',
  'Consultation',
]

const scrollToSection = (href) => {
  const section = document.querySelector(href)
  if (section) {
    section.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<style>
</style>
