<script setup>
import { Icon } from '@iconify/vue';
const cases = [
  { title: 'Internal Streaming', desc: 'ระบบ Streaming ภายในองค์กร เพื่อการสื่อสารที่ปลอดภัยและเป็นส่วนตัว', icon: 'mdi:account' },
  { title: 'Online Learning', desc: 'ระบบเรียนออนไลน์ รองรับทั้ง Live Class และ Video On Demand', icon: 'mdi:account-group' },
  { title: 'Media Platform', desc: 'แพลตฟอร์มเผยแพร่ข้อมูลและสื่อวิดีโอสำหรับธุรกิจยุคใหม่', icon: 'mdi:media-network-outline' },
]
</script>

<template>
  <section id="usecases" class="py-10 lg:py-20 bg-gray-50 scroll-mt-14 md:scroll-mt-16">
  <div class="container mx-auto px-4 flex flex-col lg:flex-row lg:items-stretch gap-8 lg:gap-12">
    
    <div class="lg:w-2/3">
      <div class="h-full rounded-2xl shadow-2xl overflow-hidden bg-white border border-gray-200 max-w-4xl mx-auto flex flex-col">
        <div class="h-8 bg-[#F6F6F6] flex items-center px-4 border-b border-[#E5E5E5] shrink-0">
          <div class="flex gap-2">
            <div class="w-3 h-3 rounded-full bg-[#FF5F57] border border-[#E0443E]"></div>
            <div class="w-3 h-3 rounded-full bg-[#FEB C2E] border border-[#D89E24]"></div>
            <div class="w-3 h-3 rounded-full bg-[#28C840] border border-[#1AAB29]"></div>
          </div>
        </div>

        <div class="relative bg-white flex-1 flex items-center group overflow-hidden">
          <img
            src="@/assets/images/streaming-mockup.png"
            alt="Dashboard UI Mockup"
            class="w-full h-auto object-contain transition-transform duration-700 group-hover:scale-105"
          />
          
          <!-- Overlay Controls -->
          <div class="absolute bottom-4 left-1/2 -translate-x-1/2 flex items-center gap-3 px-4 py-2 bg-black/40 backdrop-blur-sm rounded-full opacity-0 group-hover:opacity-100 transition-all duration-300 translate-y-2 group-hover:translate-y-0">
            <!-- Mic Button -->
            <button class="w-10 h-10 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white transition-colors">
              <Icon icon="mdi:microphone-off" class="text-lg" />
            </button>
            
            <!-- Camera Button -->
            <button class="w-10 h-10 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white transition-colors">
              <Icon icon="mdi:video-off" class="text-lg" />
            </button>

            <!-- Menu Button -->
            <button class="w-10 h-10 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white transition-colors">
              <Icon icon="mdi:dots-horizontal" class="text-lg" />
            </button>

            <!-- End Call Button -->
            <button class="w-10 h-10 rounded-full bg-red-500 hover:bg-red-600 flex items-center justify-center text-white transition-colors shadow-lg">
              <Icon icon="mdi:phone-hangup" class="text-lg" />
            </button>
          </div>
        </div>
      </div>
    </div>

    <div class="lg:w-1/3 flex flex-col">
      <div class="mb-14">
        <span class="text-primary font-semibold text-sm">Ideal solutions for you</span>
        <h2 class="text-3xl font-bold text-gray-900 mt-2">Streaming Use Cases</h2>
      </div>

      <div class="flex-1 flex flex-col justify-between gap-4">
        <div 
          v-for="(item, idx) in cases" 
          :key="idx" 
          class="flex items-center max-h-36 h-full gap-4 p-4 bg-white rounded-xl shadow-sm hover:shadow-md transition border border-transparent hover:border-blue-100"
        >
          <div class="shrink-0 w-12 h-12 bg-blue-100 text-primary rounded-full flex items-center justify-center">
            <Icon :icon="item.icon" class="font-bold text-4xl" />
          </div>
          <div>
            <h4 class="font-bold text-gray-800">{{ item.title }}</h4>
            <p class="text-sm text-blue-950 mt-1 leading-relaxed">{{ item.desc }}</p>
          </div>
        </div>
      </div>
    </div>

  </div>
</section>
</template>