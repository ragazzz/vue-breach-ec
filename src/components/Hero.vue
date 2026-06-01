<script setup lang="ts">
import breachLogo  from '../assets/breach.svg'
import artistPhoto from '../images/tyler-and-josh.png'
</script>

<template>
  <section class="relative min-h-screen grid md:grid-cols-2 items-center overflow-hidden">

    <!-- Fondos -->
    <div class="absolute inset-0 bg-linear-to-br from-red-950/30 via-black to-black" />
    <div
      class="absolute inset-0 opacity-[0.04]"
      :style="{
        backgroundImage: 'linear-gradient(rgba(220,38,38,1) 1px, transparent 1px), linear-gradient(90deg, rgba(220,38,38,1) 1px, transparent 1px)',
        backgroundSize: '60px 60px',
      }"
    />
    <div class="absolute top-1/2 right-0 -translate-y-1/2 w-150 h-150 bg-red-700/20 rounded-full blur-[140px] pointer-events-none" />

    <!-- Columna izquierda -->
    <div class="relative z-10 px-8 md:px-16 pt-32 pb-16 flex flex-col gap-6">
      <p class="text-xs uppercase tracking-[5px] text-red-500 font-semibold">
        Ecuador · Octubre 2026
      </p>

      <img :src="breachLogo" draggable=false alt="Breach Logo" class="w-full max-w-105 object-contain" />

      <p class="text-xs uppercase tracking-[8px] text-white/40 font-light -mt-2">
        World Tour
      </p>

      <div class="mt-2">
        <p class="text-xl md:text-2xl font-bold tracking-wide text-white">
          Quito · Guayaquil · Cuenca
        </p>
        <p class="text-sm text-white/40 mt-1">
          Estadio Olímpico · Estadio Modelo · Coliseo Jefferson Pérez
        </p>
      </div>

      <div class="flex gap-3 mt-2 flex-wrap">
        <a
          href="#tickets"
          class="bg-red-600 hover:bg-red-700 transition-colors text-black text-xs font-bold uppercase tracking-[3px] px-8 py-4"
        >
          Conseguir Tickets
        </a>
        <a
          href="#tour"
          class="border border-white/20 hover:border-white/50 transition-colors text-white text-xs font-bold uppercase tracking-[3px] px-8 py-4"
        >
          Ver Fechas
        </a>
      </div>
    </div>

    <!-- Columna derecha — foto de artistas -->
    <div class="relative z-10 h-screen flex items-end justify-center overflow-hidden">
      <!-- texto fantasma de fondo -->
      <span
        class="absolute right-0 top-1/2 -translate-y-1/2 text-[200px] font-black text-red-600/5 leading-none select-none pointer-events-none"
        :style="{ writingMode: 'vertical-rl', letterSpacing: '-0.05em' }"
        aria-hidden="true"
      >
        BREACH
      </span>

      <img
        :src="artistPhoto"
        draggable=false
        alt="Tyler Joseph and Josh Dun"
        class="relative z-10 h-[85vh] max-h-175 w-auto object-contain object-bottom"
        :style="{
          maskImage: 'linear-gradient(to top, transparent 0%, black 20%, black 90%, transparent 100%)',
          WebkitMaskImage: 'linear-gradient(to top, transparent 0%, black 20%, black 90%, transparent 100%)',
        }"
      />
    </div>

  </section>
</template>