<script setup>
import { Icon } from '@iconify/vue';

const features = [
  'ระบบเสถียร รองรับผู้ใช้งานจำนวนมาก (High Concurrency)',
  'Scalable Architecture รองรับการขยายตัวในอนาคต',
  'End-to-End Solution ตั้งแต่ต้นจบจนจบในที่เดียว',
];

const techLogos = [
  { icon: 'logos:nextjs-icon', name: 'Next.js', size: 'w-26 h-26', positionClass: 'top-[1%] left-[30%] 2xl:top-[1%] 2xl:left-[30%]' },
  { icon: 'logos:nestjs', name: 'NestJS', size: 'w-25 h-25', positionClass: 'top-[1%] left-[49%] 2xl:top-[2%] 2xl:left-[45%]' },
  { icon: 'logos:figma', name: 'Figma', size: 'w-30 h-30', positionClass: 'top-[19%] left-[60%] 2xl:top-[26%] 2xl:left-[53%]' },
  { icon: 'logos:github-icon', name: 'GitHub', size: 'w-23 h-23', positionClass: 'top-[30%] left-[21%] 2xl:top-[40%] 2xl:left-[27%]' },
  { icon: 'logos:react', name: 'React', size: 'w-26 h-26', positionClass: 'top-[22%] left-[38%] 2xl:top-[32%] 2xl:left-[39%]' },
  { icon: 'logos:redis', name: 'Redis', size: 'w-20 h-20', positionClass: 'top-[48%] left-[35%] 2xl:top-[65%] 2xl:left-[35%]' },
  { icon: 'logos:postgresql', name: 'PostgreSQL', size: 'w-23 h-23', positionClass: 'top-[46%] left-[55%] 2xl:top-[58%] 2xl:left-[49%]' },
];
</script>

<template>
  <!-- pb ใหญ่เพื่อให้ CtaSection overlap เข้ามาข้างล่างได้ -->
  <section class="pt-10 pb-24 lg:pt-16 lg:pb-40 bg-gray-50 overflow-hidden">
    <div class="container mx-auto px-4">
      
      <div class="flex flex-col lg:flex-row items-center">
        <!-- Left: Features -->
        <div class="lg:w-2/5 mb-10 lg:mb-0 pl-0 md:pl-12 w-full">
          <span class="text-primary font-semibold text-sm">Behind the design</span>
          <h2 class="text-3xl font-bold text-gray-900 mt-2 mb-8">ทำไมต้องเลือก laxylive?</h2>
          <ul class="space-y-5">
            <li
              v-for="(feature, idx) in features"
              :key="idx"
              class="flex items-start gap-3 text-blue-950"
            >
              <Icon icon="mdi:check-circle" class="text-green-500 text-xl mt-0.5 shrink-0" />
              <span>{{ feature }}</span>
            </li>
          </ul>
        </div>

        <!-- Right: Desktop Layout (>= lg) -->
        <div class="hidden lg:block lg:w-3/5 relative h-[500px]">
          
          <!-- Background Mockup Image -->
          <img 
            src="@/assets/images/tech-stack-mockup.svg" 
            alt="Tech Stack Background" 
            class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-full h-auto z-0 opacity-100 pointer-events-none"
          />

          <!-- Scattered Logos -->
          <div
            v-for="(logo, idx) in techLogos"
            :key="idx"
            class="absolute"
            :class="logo.positionClass"
          >
            <div class="bg-white rounded-full shadow-lg border border-gray-100 p-5 flex items-center justify-center transition-transform duration-300 hover:scale-110"
                 :class="logo.size">
              <Icon :icon="logo.icon" class="text-5xl" />
            </div>
          </div>
        </div>
      </div>

      <!-- Mobile/Tablet Layout (< lg) -->
      <div class="lg:hidden grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-4 mt-8">
        <div 
          v-for="(logo, idx) in techLogos" 
          :key="idx"
          class="bg-white rounded-xl p-4 shadow-sm border border-gray-100 flex flex-col items-center gap-3 hover:shadow-md transition"
        >
          <Icon :icon="logo.icon" class="text-4xl" />
          <span class="font-medium text-gray-700 text-sm">{{ logo.name }}</span>
        </div>
      </div>

    </div>
  </section>
</template>