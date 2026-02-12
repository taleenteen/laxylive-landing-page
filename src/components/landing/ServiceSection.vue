<script setup>
import { Icon } from '@iconify/vue';

const services = [
  { title: 'Streaming System Design', icon: 'material-symbols:database-outline', items: ['วิเคราะห์ความต้องการและรูปแบบการใช้งาน', 'ออกแบบสถาปัตยกรรมระบบ Streaming', 'วางโครงสร้าง Server, Network และ Security'] },
  { title: 'Streaming Platform Development', icon: 'material-symbols:frame-source', items: ['พัฒนา Live Streaming และ Video On Demand (VOD)', 'ระบบจัดการวิดีโอและเนื้อหา (Video Management System)', 'ระบบสมาชิกและการกำหนดสิทธิ์การเข้าถึง','รองรับ Web Application และ Mobile Application'] },
  { title: 'Deployment & Integration', icon: 'material-symbols:deployed-code-outline', items: ['ติดตั้งระบบ Streaming บน Cloud และ On-Premise', 'เชื่อมต่อกับระบบและอุปกรณ์ที่เกี่ยวข้อง', 'รองรับ RTMP, HLS, SRT'] },
  { title: 'Operation & Maintenance', icon: 'material-symbols:construction-rounded', items: ['ตรวจสอบระบบ Streaming แบบ Real-time', 'ปรับปรุงประสิทธิภาพและความเสถียร', 'ให้คำปรึกษาและสนับสนุนด้านเทคนิค'] },
];
</script>

<template>
  <section id="services" class="py-12 bg-white scroll-mt-14 md:scroll-mt-16">
    <div class="container mx-auto px-4">
      <h2 class="text-3xl font-bold text-center text-gray-800 mb-12">Our Streaming Services</h2>
      
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-2">
        <div v-for="(service, index) in services" :key="index" class="p-6 sm:p-3 rounded-xl  group">
          <div class="flex justify-center">
            <div class="w-16 h-16 bg-blue-50 text-primary rounded-full flex items-center justify-center mb-6 text-2xl group-hover:bg-primary group-hover:text-white transition">
            <Icon :icon="service.icon" class="font-bold text-4xl" />
          </div>
          </div>
          <h3 class="font-semi-bold text-center text-lg mb-4 text-gray-800">{{ service.title }}</h3>
          <ul class="list-none space-y-3 w-fit mx-auto md:mx-0">
    <li 
      v-for="item in service.items" 
      :key="item" 
      class="flex items-start gap-3 text-left"
    >
      <span class="w-2 h-2 bg-primary rounded-full mt-1.5 shrink-0 ring-4 ring-blue-50"></span>
      
      <span class="text-blue-950 text-sm leading-relaxed">
        {{ item }}
      </span>
    </li>
</ul>
        </div>
      </div>
    </div>
  </section>
</template>