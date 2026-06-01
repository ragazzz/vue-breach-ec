<script setup lang="ts">
import topLogo from '../assets/top.svg'
</script>

<template>
  <nav class="fixed top-0 left-0 w-full z-50 bg-black/80 backdrop-blur-md border-b border-red-500/20">
    <div class="w-full px-6 md:px-10 h-17.5 flex items-center">

      <a href="/">
        <img
          :src="topLogo"
          alt="Twenty One Pilots Logo"
          class="h-10 md:h-12 object-contain"
        />
      </a>

      <div class="hidden md:flex gap-10 text-xs uppercase tracking-[4px] items-center ml-auto mr-8">
        <a href="#tour"    class="text-white/70 hover:text-white transition-colors duration-200">Tour</a>
        <a href="#tickets" class="text-white/70 hover:text-white transition-colors duration-200">Preventa</a>
        <a href="#about"   class="text-white/70 hover:text-white transition-colors duration-200">Breach</a>
      </div>

      <a
        href="#tickets"
        class="hidden md:block bg-red-600 hover:bg-red-700 transition-colors duration-200 text-black text-xs font-bold uppercase tracking-[3px] px-6 py-3"
      >
        Comprar Tickets
      </a>

    </div>
  </nav>
</template>