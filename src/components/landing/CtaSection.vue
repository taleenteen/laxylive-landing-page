<script setup>
import { Icon } from '@iconify/vue';
</script>

<template>
  <section class="relative z-10 -mt-28 pb-10">
    
    <div class="absolute inset-0 flex flex-col z-0 bg-gray-50">
      
      <div class="h-1/2"></div>
      
      <div class="h-1/2 bg-white border-t border-gray-200 rounded-t-3xl overflow-hidden"></div>
      
</div>

    <div class="container mx-auto px-4 md:px-24 relative z-10">
      <div class="bg-primary rounded-3xl p-8 md:p-12 relative flex flex-col md:flex-row items-center gap-8 shadow-2xl overflow-hidden">

        <div class="w-full md:w-1/3 flex justify-center -mt-20 md:-mt-32 z-20 order-first md:order-none relative">
          <img
            src="@/assets/images/cta-mailbox.png"
            alt="Mailbox"
            class="w-48 md:w-72 h-auto drop-shadow-2xl transform hover:scale-105 transition duration-500"
          />
        </div>

        <div class="z-10 text-white w-full md:w-2/3 text-center md:text-left">
          <h2 class="text-2xl md:text-4xl font-bold mb-6 leading-tight">
            พร้อมที่จะสร้างแพลตฟอร์ม Streaming<br class="hidden md:block" />
            ของคุณหรือยัง?
          </h2>

          <div class="bg-white/10 backdrop-blur-md p-2 rounded-full flex items-center max-w-md mx-auto md:mx-0 mb-6 border border-white/20 shadow-inner">
    
    <Icon 
      icon="lucide:at-sign" 
      class="w-5 h-5 lg:w-7 lg:h-7 text-white ml-2 lg:ml-4 shrink-0" 
    />

    <input
      type="email"
      placeholder="อีเมลของคุณ"
      class="bg-transparent border-none outline-none text-white placeholder-blue-200 pl-3 pr-4 py-2 flex-1 w-full text-base"
    />

    <button class="bg-white text-primary font-bold px-8 py-3 rounded-full hover:bg-blue-50 transition cursor-pointer text-sm shadow-lg whitespace-nowrap">
      Subscribe
    </button>
  </div>

          <p class="text-white text-sm max-w-md mx-auto md:mx-0 opacity-90 font-light">
            ติดตามข่าวสารล่าสุด ข้อมูลเชิงลึก และกิจกรรมต่างๆ จาก<br class="hidden md:block" />
            laxylive Platform อยู่เสมอ
          </p>
        </div>

        <div class="absolute top-0 right-0 w-96 h-96 bg-white/10 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2 pointer-events-none"></div>
        <div class="absolute bottom-0 left-0 w-64 h-64 bg-white/5 rounded-full blur-3xl translate-y-1/3 -translate-x-1/3 pointer-events-none"></div>
      </div>
    </div>
  </section>
</template>