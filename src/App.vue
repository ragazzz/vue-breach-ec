<script setup lang="ts">
import Navbar       from './components/Navbar.vue'
import Hero         from './components/Hero.vue'
import Countdown    from './components/Countdown.vue'
import TourDates    from './components/Tourdates.vue'
import AlbumSection from './components/Albumsection.vue'
import PresaleForm  from './components/Presaleform.vue'
import Footer       from './components/Footer.vue'
</script>

<template>
  <div class="bg-black text-white min-h-screen">
    <Navbar />
    <Hero />
    <Countdown />
    <TourDates />
    <AlbumSection />
    <PresaleForm />
    <Footer />
  </div>
</template>