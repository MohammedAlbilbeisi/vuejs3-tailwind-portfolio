<template>
  <section class="relative w-full overflow-hidden min-h-screen flex items-center p-6" id="home">
    <div class="w-full relative z-10">
      <div class="grid lg:grid-cols-2 gap-10 xl:gap-14 items-center">
        <!-- Left Content -->
        <div class="flex flex-col md:mt-0 mt-20 justify-start items-start">
          <!-- Title -->
          <div class="text-left w-full" data-aos="fade-right">
            <h1 class="text-white font-bold text-4xl md:text-5xl lg:text-6xl leading-tight">
              Hi, I'm <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-cyan-400">Mary </span>👋
            </h1>
            <p class="text-blue-200 font-medium text-lg md:text-xl mt-4">
              Full-Stack Developer & UI/UX Enthusiast
            </p>
          </div>

          <!-- Description -->
          <p class="text-gray-300 pt-6 text-left w-full text-lg leading-relaxed" data-aos="fade-right" data-aos-delay="100">
            Lorem ipsum dolor sit amet consectetur adipisicing elit. Facilis illo ducimus adipisci! Voluptatum odit aspernatur ab sint dolorem ipsa officia nam
          </p>

          <!-- Buttons -->
          <div class="flex items-center gap-4 pt-8 flex-col sm:flex-row" data-aos="fade-up" data-aos-delay="200">
            <button class="px-8 md:px-10 py-4 rounded-xl relative group w-full sm:w-max flex justify-center overflow-hidden bg-gradient-to-r from-blue-600 to-cyan-600 hover:from-blue-500 hover:to-cyan-500 transition-all duration-300">
              <span class="relative flex items-center justify-center text-white font-semibold text-lg">
                Contact Me
                <ArrowRightIcon class="ml-2 w-5 h-5 group-hover:translate-x-1 transition-transform" />
              </span>
            </button>
            <button class="border-2 border-blue-400 px-8 md:px-10 py-4 rounded-xl relative group w-full sm:w-max flex justify-center hover:bg-blue-400/10 transition-all duration-300">
              <div class="flex items-center justify-center relative">
                <ArrowDownTrayIcon class="w-5 h-5 text-blue-400 group-hover:translate-y-1 transition-transform" />
                <span class="pl-3 text-blue-400 font-semibold text-lg">
                  Download CV
                </span>
              </div>
            </button>
          </div>

          <!-- Stats -->
          <div class="flex items-center gap-8 pt-12" data-aos="fade-up" data-aos-delay="300">
            <div class="text-center">
              <div class="text-2xl font-bold text-blue-400">50+</div>
              <div class="text-blue-200 text-sm">Projects</div>
            </div>
            <div class="text-center">
              <div class="text-2xl font-bold text-blue-400">3+</div>
              <div class="text-blue-200 text-sm">Years</div>
            </div>
            <div class="text-center">
              <div class="text-2xl font-bold text-blue-400">40+</div>
              <div class="text-blue-200 text-sm">Clients</div>
            </div>
          </div>
        </div>

        <!-- Right Image -->
        <div class="lg:h-full flex justify-end">
          <div class="relative w-full max-w-md lg:max-w-lg" data-aos="zoom-in" data-aos-delay="400">
            <div class="relative z-10 bg-gradient-to-r from-blue-600 to-cyan-600 shadow-2xl rounded-[50%_40%_30%_60%/60%_30%_70%_30%] p-2 backdrop-blur-sm border border-blue-500/30">
              <div class="rounded-[50%_40%_30%_60%/60%_30%_70%_30%] overflow-hidden">
                <img
                    :src="HeroImg"
                    alt="Mary - Full Stack Developer"
                    loading="lazy"
                    class="w-full h-auto object-cover"
                  />
              </div>
            </div>
            <div class="absolute top-2 right-4 w-10 h-10 bg-blue-400 rounded-full blur-sm opacity-60 animate-pulse"></div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ArrowDownTrayIcon, ArrowRightIcon } from '@heroicons/vue/16/solid';
import HeroImg from '../../assets/hero.png';
</script>

<style>
</style>
