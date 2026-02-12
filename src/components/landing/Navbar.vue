<script setup>
import { ref } from 'vue';
const isMenuOpen = ref(false);
</script>

<template>
  <nav class="sticky top-0 z-50 bg-white/90 backdrop-blur-md shadow-sm">
    <div class="container mx-auto px-4 py-3 flex justify-between items-center">
      <div class="flex items-center gap-2">
        <img src="@/assets/logos/laxylive-logo.svg" alt="laxylive-logo" class="w-auto h-8"> <span class="text-xl font-bold text-gray-800">laxylive</span>
      </div>

      <div class="hidden md:flex items-center gap-8">
        <a href="#usecases" class="text-gray-600 hover:text-primary transition font-medium">ฟีเจอร์</a>
        <a href="#services" class="text-gray-600 hover:text-primary transition font-medium">บริการ</a>
        <a href="https://lin.ee/Usj2CmD" target="_blank" class="bg-primary text-white px-6 py-2 rounded-full font-bold hover:bg-blue-700 transition shadow-lg shadow-blue-500/30 cursor-pointer">
          ติดต่อเรา
        </a>
      </div>

      <button @click="isMenuOpen = !isMenuOpen" class="md:hidden text-gray-700">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7" /></svg>
      </button>
    </div>
    
    <div v-if="isMenuOpen" class="md:hidden bg-white border-t p-4 flex flex-col gap-4 shadow-lg">
       <a href="#usecases" @click="isMenuOpen = false" class="block text-gray-600 hover:text-primary transition font-medium">ฟีเจอร์</a>
       <a href="#services" @click="isMenuOpen = false" class="block text-gray-600 hover:text-primary transition font-medium">บริการ</a>
       <a 
  href="https://lin.ee/Usj2CmD" 
  target="_blank" 
  @click="isMenuOpen = false"
  class="w-full bg-primary text-white px-5 py-2 rounded-full cursor-pointer text-center font-bold shadow-md">
  ติดต่อเรา
</a>
       <!-- <button class="w-full bg-primary text-white px-5 py-2 rounded-full">ติดต่อเรา</button> -->
    </div>
  </nav>
</template>