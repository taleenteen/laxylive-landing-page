<template>
  <section class="bg-linear-to-b from-blue-50 to-white pt-12 pb-12 overflow-hidden">
    <div class="container mx-auto flex flex-col lg:flex-row items-center gap-8 lg:gap-0">

      <!-- Content side: ใช้ w-[55%] กว้างกว่าฝั่งภาพ ทำให้ text เยื้องเข้าไปนิดนึง -->
      <div class="lg:w-[55%] text-center lg:text-left space-y-6 px-10 md:pr-0">
        <h1 class="text-3xl lg:text-4xl xl:text-5xl font-bold leading-tight text-gray-900">
          ระบบ Streaming สำหรับองค์กร <br />
          <span class="text-primary">ที่เสถียร ปลอดภัย และรวดเร็ว</span>
        </h1>
        <p class="text-gray-500 text-md xl:text-lg max-w-lg mx-auto lg:mx-0">
          ออกแบบ พัฒนา และติดตั้งแพลตฟอร์ม Streaming แบบครบวงจร รองรับการใช้งานระดับองค์กร
          ทั้ง Live Streaming และ VOD
        </p>
        <div class="flex flex-col items-center sm:flex-row gap-4 lg:gap-12 justify-center lg:justify-start pt-2">
          <a 
  href="https://lin.ee/Usj2CmD" 
  target="_blank" 
  class="bg-primary text-white max-w-62 w-48 xl:w-full px-8 py-3.5 rounded-full font-medium hover:bg-blue-700 shadow-lg shadow-blue-500/30 transition cursor-pointer inline-flex justify-center items-center"
>
  Request Demo
</a>
          <!-- <button class="border border-primary max-w-62 w-48 xl:w-full text-primary px-8 py-3.5 rounded-full font-medium hover:bg-gray-50 transition cursor-pointer">
            Contact Us →
          </button> -->
        </div>
      </div>

      <!-- Image side: ใช้ w-[45%] แคบกว่า + relative สำหรับ glow effect -->
      <div class="lg:w-[45%] relative">
        <!-- Glow effect: absolute div สีฟ้า blur ไว้ข้างหลังภาพ -->
        <div class="absolute inset-0 bg-blue-400/15 rounded-3xl blur-3xl scale-110 -z-10"></div>

        <!-- ภาพกินเต็ม div: ใช้ w-full + h-auto ให้ scale ตาม container -->
        <img
          src="@/assets/images/hero-mockup.png"
          alt="Dashboard UI Mockup"
          class="w-full h-auto object-contain drop-shadow-2xl"
        />
      </div>

    </div>
  </section>
</template>