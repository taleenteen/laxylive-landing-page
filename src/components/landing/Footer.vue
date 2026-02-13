<script setup>
import { Icon } from '@iconify/vue';

const socialLinks = [
  { icon: 'mdi:facebook', href: '#' },
  { icon: 'mdi:instagram', href: '#' },
  { icon: 'mdi:google', href: '#' },
  { icon: 'mdi:twitter', href: '#' },
  { icon: 'mdi:linkedin', href: '#' },
];

const contacts = [
  { icon: 'mdi:phone-outline', text: 'Tel: 093-649-9996' },
  { icon: 'mdi:chat-outline', text: 'Line ID: @biza' },
  { icon: 'mdi:email-outline', text: 'Email: info@biza.me' },
];

const footerLinks = ['Privacy Policy', 'Terms of Use', 'Legal', 'Site Map'];
</script>

<template>
  <footer class="bg-white pt-16 pb-6 border-t border-gray-200 rounded-2xl">
    <div class="container-fluid p-0">

      <!-- Main footer content -->
      <div class="flex flex-col md:flex-row justify-between gap-10 pb-10 px-4 sm:px-24">

        <!-- Left: Logo + description + socials -->
        <div class="space-y-4 flex flex-col items-center md:items-start text-center md:text-left">
          <div class="flex items-center gap-2">
            <img src="@/assets/logos/laxylive-logo.svg" alt="laxylive-logo" class="w-auto h-10" />
            <span class="text-xl font-bold text-gray-900">laxylive</span>
          </div>
          <p class="text-gray-500 text-sm max-w-xs">
            Professional Streaming Platform & System Solution
          </p>
          <!-- <div class="flex gap-3 pt-2 justify-center md:justify-start">
            <a
              v-for="(social, idx) in socialLinks"
              :key="idx"
              :href="social.href"
              class="w-9 h-9 bg-gray-100 rounded-full flex items-center justify-center text-gray-500 hover:bg-primary hover:text-white transition"
            >
              <Icon :icon="social.icon" class="text-lg" />
            </a>
          </div> -->
        </div>

        <!-- Mobile Divider -->
        <div class="w-full h-px bg-gray-100 md:hidden"></div>

        <!-- Right: Contact info -->
        <div class="flex flex-col items-center md:items-start text-center md:text-left">
          <h4 class="font-bold text-gray-900 mb-4">Contact</h4>
          <ul class="space-y-3 w-full">
            <li
              v-for="(contact, idx) in contacts"
              :key="idx"
              class="flex items-center justify-center md:justify-start gap-3 text-gray-600 text-sm"
            >
              <Icon :icon="contact.icon" class="text-primary text-lg shrink-0" />
              <span>{{ contact.text }}</span>
            </li>
          </ul>
        </div>
      </div>

      <!-- Bottom bar -->
      <div class="border-t border-gray-200 pt-6 flex flex-col sm:flex-row justify-between items-center gap-4 px-4 sm:px-24">
        <p class="text-xs text-gray-400">
          © 2026 laxylive Platform. All rights reserved.
        </p>
        <!-- <div class="flex gap-6">
          <a
            v-for="link in footerLinks"
            :key="link"
            href="#"
            class="text-xs text-gray-400 hover:text-primary transition"
          >
            {{ link }}
          </a>
        </div> -->
      </div>
    </div>
  </footer>
</template>