<template>
  <section class="relative py-20 overflow-hidden min-h-screen flex items-center" id="about">
    <div class="w-full px-5 sm:px-8 md:px-12 lg:px-8 max-w-5xl lg:max-w-7xl mx-auto relative z-10">
      <div class="grid lg:grid-cols-2 gap-10 xl:gap-14 items-center">
        <div class="lg:h-full flex justify-center lg:justify-start order-2 lg:order-1" data-aos="zoom-in">
          <div class="relative w-full max-w-md">
            <div class="relative bg-gradient-to-br from-gray-800/60 to-blue-900/40 rounded-3xl p-6 pb-10 backdrop-blur-sm border border-blue-500/30 shadow-2xl">
              <div class="grid grid-cols-2 gap-4">
                <div v-for="(image, index) in aboutImage" :key="image.id" class="relative group" :data-aos="image.animation" :data-aos-delay="image.delay">
                  <div class="rounded-2xl p-2 border shadow-lg" :class="image.gradient">
                    <img :src="image.src" :alt="image.alt" class="w-full h-48 object-cover rounded-xl group-hover:scale-105 transition-transform duration-300">
                  </div>
                  <div class="absolute top-2 right-2 text-white text-xs px-2 py-1 rounded-full font-semibold" :class="image.badgeColor">
                    {{ image.badge }}
                  </div>
                </div>
              </div>
              <div class="absolute bottom-[-1rem] left-1/2 transform -translate-x-1/2 z-20">
                <div class="bg-gradient-to-r from-blue-600 to-cyan-600 rounded-2xl px-8 py-3 border border-blue-400/40 shadow-xl" data-aos="fade-up" data-aos-delay="600">
                  <div class="text-center text-white text-xl font-bold">
                    3+ Years Experience
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="flex flex-col justify-center order-1 lg:order-2" data-aos="fade-left">
          <div class="text-center lg:text-left">
            <h2 class="text-white font-bold text-4xl md:text-5xl lg:text-6xl leading-tight">
              About <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-cyan-400">Me</span>
            </h2>
            <p class="text-blue-200 font-medium text-lg md:text-xl mt-4" data-aos="fade-left" data-aos-delay="100">
              Full-Stack Developer & UI/UX Designer
            </p>
            <p class="text-gray-300 pt-6 text-center lg:text-left mx-auto max-w-xl lg:max-w-none text-lg leading-relaxed" data-aos="fade-left" data-aos-delay="200">
              Lorem ipsum dolor sit amet consectetur, adipisicing elit. Exercitationem aperiam quibusdam saepe ad voluptatem debitis quos eligendi corrupti quam illum voluptate, quia, odit porro, tenetur repellat earum nihil nesciunt voluptatibus.
            </p>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 pt-8" data-aos="fade-up" data-aos-delay="300">
              <div v-for="skill in skills" :key="skill.id" class="flex flex-col">
                <div class="flex items-center gap-3 mb-3">
                  <component :is="skill.icon" class="w-6 h-6" :class="skill.iconColor" />
                  <h3 class="text-lg font-bold text-white">
                    {{ skill.title }}
                  </h3>
                </div>
                <p class="text-blue-100 text-sm">
                  {{ skill.desc }}
                </p>
              </div>
            </div>

            <div class="flex gap-4 pt-8 flex-col sm:flex-row" data-aos="fade-up" data-aos-delay="400">
              <button class="px-8 md:px-10 py-4 rounded-xl relative group w-full sm:w-max flex justify-center overflow-hidden bg-gradient-to-r from-blue-600 to-cyan-600 hover:from-blue-500 hover:to-cyan-500 transition-all duration-300">
                <span class="relative flex items-center justify-center text-white font-semibold text-lg">
                  View Portfolio
                  <ArrowRightIcon class="ml-2 w-5 h-5 group-hover:translate-x-1 transition-transform" />
                </span>
              </button>
              <button class="border-2 border-blue-400 px-8 md:px-10 py-4 rounded-xl relative group w-full sm:w-max flex justify-center hover:bg-blue-400/10 transition-all duration-300">
                <div class="flex items-center justify-center relative">
                  <ChatBubbleLeftRightIcon class="w-5 h-5 text-blue-400" />
                  <span class="pl-3 text-blue-400 font-semibold text-lg">
                    Contact Me
                  </span>
                </div>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';
import {
  ArrowRightIcon,
  ChatBubbleLeftRightIcon,
  CodeBracketSquareIcon,
  ServerIcon,
  PaintBrushIcon,
  CubeIcon
} from '@heroicons/vue/16/solid';

import AboutImg1 from '../../assets/About.png';
import AboutImg2 from '../../assets/About2.png';
import AboutImg3 from '../../assets/About3.png';
import AboutImg4 from '../../assets/About4.png';

const aboutImage = ref([
  {
    id: 1,
    src: AboutImg1,
    alt: "Mary - Professional Photo",
    gradient: "bg-gradient-to-r from-blue-600 to-cyan-600 border-blue-400/40",
    badge: "Professional",
    badgeColor: "bg-blue-500",
    animation: "fade-right",
    delay: 200
  },
  {
    id: 2,
    src: AboutImg2,
    alt: "Mary - Working Environment",
    gradient: "bg-gradient-to-r from-blue-500 to-cyan-500 border-blue-400/40",
    badge: "Creative",
    badgeColor: "bg-cyan-500",
    animation: "fade-left",
    delay: 300
  },
  {
    id: 3,
    src: AboutImg3,
    alt: "Mary - Professional Photo",
    gradient: "bg-gradient-to-r from-blue-500 to-cyan-500 border-blue-400/40",
    badge: "Developer",
    badgeColor: "bg-blue-600",
    animation: "fade-right",
    delay: 400
  },
  {
    id: 4,
    src: AboutImg4,
    alt: "Mary - Design Work",
    gradient: "bg-gradient-to-r from-blue-600 to-cyan-600 border-blue-400/40",
    badge: "Designer",
    badgeColor: "bg-cyan-600",
    animation: "fade-left",
    delay: 500
  }
]);

const skills = ref([
  {
    id: 1,
    icon: CodeBracketSquareIcon,
    iconColor: 'text-blue-400',
    title: 'Frontend',
    desc: 'Vue.js, React, Javascript, Typescript, Tailwind CSS'
  },
  {
    id: 2,
    icon: ServerIcon,
    iconColor: 'text-blue-400',
    title: 'Backend',
    desc: 'Node.js, Express, MongoDB, SQL, REST APIs'
  },
  {
    id: 3,
    icon: PaintBrushIcon,
    iconColor: 'text-blue-400',
    title: 'Design',
    desc: 'UI/UX Design, Figma, Responsive Design, Prototyping'
  },
  {
    id: 4,
    icon: CubeIcon,
    iconColor: 'text-cyan-400',
    title: 'Tools',
    desc: 'Git, Docker, AWS, VSCode, Webpack'
  }
]);
</script>

<style>
</style>
