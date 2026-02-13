<script setup>
import Navbar from '@/components/landing/Navbar.vue';
import HeroSection from '@/components/landing/HeroSection.vue';
import AboutSection from '@/components/landing/AboutSection.vue';
import ServiceSection from '@/components/landing/ServiceSection.vue';
import UseCasesSection from '@/components/landing/UseCasesSection.vue';
import TechStackSection from '@/components/landing/TechStackSection.vue';
import CtaSection from '@/components/landing/CtaSection.vue';
import Footer from '@/components/landing/Footer.vue';
</script>

<template>
  <div class="min-h-screen font-sans antialiased text-gray-900 bg-white">
    <Navbar />
    <main>
      <HeroSection />
      <AboutSection />
      <ServiceSection />
      <UseCasesSection />
      <TechStackSection />
      <!-- <CtaSection /> -->
    </main>
    <Footer />
  </div>
</template>