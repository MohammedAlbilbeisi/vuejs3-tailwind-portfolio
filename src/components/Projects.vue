<template>
  <section class="relative py-20 overflow-hidden" id="projects">
    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16" data-aos="fade-up">
        <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">
          <span class="text-white">My </span>
          <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-cyan-400">
            Projects
          </span>
        </h2>
        <p class="text-blue-200 text-lg max-w-2xl mx-auto">
          A Collection Of My Recent Work And Creative Solutions
        </p>
      </div>

      <!-- Projects Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div
          v-for="(project, index) in projects"
          :key="project.id"
          class="group relative bg-gradient-to-br from-gray-800/50 to-blue-900/30 rounded-3xl overflow-hidden border backdrop-blur-sm hover:border-blue-400/40 transition-all duration-500 hover:transform hover:-translate-y-2"
          :class="project.bordColor"
          data-aos="fade-up"
          :data-aos-delay="(index + 1) * 100"
        >
          <!-- Project Image -->
          <div class="relative overflow-hidden">
            <img
              :src="project.image"
              :alt="project.title"
              class="w-full h-48 object-cover group-hover:scale-110 transition-transform duration-500"
            >
            <div class="absolute inset-0 bg-gradient-to-t from-gray-900 via-transparent to-transparent"></div>
            <div class="absolute top-4 right-4">
              <span class="px-3 py-1 text-white text-xs rounded-full font-semibold" :class="project.badgColor">
                {{ project.category }}
              </span>
            </div>
          </div>

          <!-- Project Content -->
          <div class="p-6">
            <h3 class="text-xl font-bold text-white mb-2 group-hover:text-blue-400 transition-colors duration-300">
              {{ project.title }}
            </h3>
            <p class="text-blue-100 text-sm leading-relaxed mb-4">
              {{ project.desc }}
            </p>

            <!-- Technologies -->
            <div class="flex flex-wrap gap-2 mb-4">
              <span
                v-for="tech in project.technolg"
                :key="tech.name"
                class="px-2 py-1 border rounded text-xs"
                :class="tech.class"
              >
                {{ tech.name }}
              </span>
            </div>

            <!-- Project Links -->
            <div class="flex gap-3">
              <a
                v-for="link in project.links"
                :key="link.name"
                :href="link.url"
                :class="link.class"
                class="flex items-center gap-2 transition-colors duration-300 text-sm font-medium"
              >
                <component :is="link.icon" class="w-4 h-4" />
                {{ link.name }}
              </a>
            </div>
          </div>
        </div>
      </div>

      <!-- Additional Buttons -->
      <div class="text-center mt-16" data-aos="fade-up">
        <div class="inline-flex flex-col sm:flex-row gap-4 items-center">
          <button class="px-8 py-4 rounded-xl relative group w-full sm:w-max flex justify-center overflow-hidden bg-gradient-to-r from-blue-600 to-cyan-600 hover:from-blue-500 hover:to-cyan-500 transition-all duration-300">
            <span class="relative flex items-center justify-center text-white font-semibold">
              View All Projects
              <ArrowRightIcon class="w-5 h-5 ml-2" />
            </span>
          </button>
          <button class="px-8 py-4 rounded-xl border-2 border-blue-400 text-blue-400 font-semibold hover:bg-blue-400/10 transition-all duration-300 flex items-center">
            <ChatBubbleLeftRightIcon class="w-5 h-5 mr-2" />
            Discuss Project
          </button>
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
  CodeBracketIcon,
  EyeIcon
} from '@heroicons/vue/16/solid';

import Project1 from '../../assets/project1.png';
import Project2 from '../../assets/project2.png';
import Project3 from '../../assets/project3.png';
import Project4 from '../../assets/project4.png';
import Project5 from '../../assets/project5.png';
import Project6 from '../../assets/project6.png';

const projects = ref([
  {
    id: 1,
    title: 'E-Commerce Platform',
    desc: 'A Modern E-commerce Solution With Real-time Inventory, Payment Processing, And Admin Dashboard.',
    image: Project1,
    category: 'Full Stack',
    badgColor: 'bg-blue-500',
    bordColor: 'border-blue-500/20',
    technolg: [
      { name: 'Vue.js', class: 'bg-blue-500/20 border-blue-400/30 text-blue-200' },
      { name: 'Node.js', class: 'bg-cyan-500/20 border-cyan-400/30 text-cyan-200' },
      { name: 'MongoDB', class: 'bg-blue-500/20 border-blue-400/30 text-blue-200' }
    ],
    links: [
      { name: 'Live Demo', url: '#', class: 'text-blue-400 hover:text-blue-300', icon: EyeIcon },
      { name: 'Code', url: '#', class: 'text-cyan-400 hover:text-cyan-300', icon: CodeBracketIcon }
    ]
  },
  {
    id: 2,
    title: 'Portfolio App',
    desc: 'Cross-platform Portfolio Application With Real-time Collaboration And Notifications.',
    image: Project2,
    category: 'Portfolio',
    badgColor: 'bg-cyan-500',
    bordColor: 'border-cyan-500/20',
    technolg: [
      { name: 'React Native', class: 'bg-cyan-500/20 border-cyan-400/30 text-cyan-200' },
      { name: 'Firebase', class: 'bg-blue-500/20 border-blue-400/30 text-blue-200' },
      { name: 'Redux', class: 'bg-cyan-500/20 border-cyan-400/30 text-cyan-200' }
    ],
    links: [
      { name: 'Live Demo', url: '#', class: 'text-blue-400 hover:text-blue-300', icon: EyeIcon },
      { name: 'Code', url: '#', class: 'text-cyan-400 hover:text-cyan-300', icon: CodeBracketIcon }
    ]
  },
  {
    id: 3,
    title: 'Social Media Platform',
    desc: 'Real-time Data Visualization Dashboard With Interactive Charts And Custom Reporting.',
    image: Project3,
    category: 'Social',
    badgColor: 'bg-blue-500',
    bordColor: 'border-blue-500/20',
    technolg: [
      { name: 'Vue.js', class: 'bg-blue-500/20 border-blue-400/30 text-blue-200' },
      { name: 'D3.js', class: 'bg-cyan-500/20 border-cyan-400/30 text-cyan-200' },
      { name: 'Express', class: 'bg-blue-500/20 border-blue-400/30 text-blue-200' }
    ],
    links: [
      { name: 'Live Demo', url: '#', class: 'text-blue-400 hover:text-blue-300', icon: EyeIcon },
      { name: 'Code', url: '#', class: 'text-cyan-400 hover:text-cyan-300', icon: CodeBracketIcon }
    ]
  },
  {
    id: 4,
    title: 'Restaurant Website',
    desc: 'Feature-rich Social Platform With Real-time Messaging, Posts, And User Interactions.',
    image: Project4,
    category: 'Restaurant',
    badgColor: 'bg-cyan-500',
    bordColor: 'border-cyan-500/20',
    technolg: [
      { name: 'React', class: 'bg-cyan-500/20 border-cyan-400/30 text-cyan-200' },
      { name: 'Socket.io', class: 'bg-blue-500/20 border-blue-400/30 text-blue-200' },
      { name: 'PostgreSQL', class: 'bg-cyan-500/20 border-cyan-400/30 text-cyan-200' }
    ],
    links: [
      { name: 'Live Demo', url: '#', class: 'text-blue-400 hover:text-blue-300', icon: EyeIcon },
      { name: 'Code', url: '#', class: 'text-cyan-400 hover:text-cyan-300', icon: CodeBracketIcon }
    ]
  },
  {
    id: 5,
    title: 'Portfolio Website',
    desc: 'Modern Responsive Portfolio Website With Smooth Animations And Optimized Performance.',
    image: Project5,
    category: 'Portfolio',
    badgColor: 'bg-blue-500',
    bordColor: 'border-blue-500/20',
    technolg: [
      { name: 'Vue.js', class: 'bg-blue-500/20 border-blue-400/30 text-blue-200' },
      { name: 'Tailwind CSS', class: 'bg-cyan-500/20 border-cyan-400/30 text-cyan-200' },
      { name: 'AOS', class: 'bg-blue-500/20 border-blue-400/30 text-blue-200' }
    ],
    links: [
      { name: 'Live Demo', url: '#', class: 'text-blue-400 hover:text-blue-300', icon: EyeIcon },
      { name: 'Code', url: '#', class: 'text-cyan-400 hover:text-cyan-300', icon: CodeBracketIcon }
    ]
  },
  {
    id: 6,
    title: 'Analytics Dashboard',
    desc: 'Working On Something Exciting. Stay Tuned For Updates!',
    image: Project6,
    category: 'Dashboard',
    badgColor: 'bg-cyan-500',
    bordColor: 'border-cyan-500/20',
    technolg: [
      { name: 'Dashboard', class: 'bg-cyan-500/20 border-cyan-400/30 text-cyan-200' }
    ],
    links: [
      { name: 'In Progress', url: '#', class: 'text-blue-400 hover:text-blue-300', icon: EyeIcon }
    ]
  }
]);
</script>

<style>
</style>
