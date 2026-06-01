<script setup lang="ts">
interface Show {
  day: string
  month: string
  year: string
  city: string
  venue: string
}

const shows: Show[] = [
  { day: '12', month: 'Octubre', year: '2026', city: 'Quito',     venue: 'Estadio Olímpico Atahualpa'    },
  { day: '16', month: 'Octubre', year: '2026', city: 'Guayaquil', venue: 'Estadio Modelo Alberto Spencer' },
  { day: '19', month: 'Octubre', year: '2026', city: 'Cuenca',    venue: 'Coliseo Jefferson Pérez'        },
]
</script>

<template>
  <section id="tour" class="py-24 px-6 bg-neutral-950 border-y border-red-500/10">
    <div class="max-w-5xl mx-auto">

      <!-- Header -->
      <div class="mb-14 text-center">
        <p class="text-xs uppercase tracking-[6px] text-red-500 font-semibold mb-3">
          Ecuador Tour
        </p>
        <h2 class="text-5xl font-heading">Fechas y Lugares</h2>
      </div>

      <!-- Filas -->
      <div class="divide-y divide-white/5">
        <div
          v-for="show in shows"
          :key="show.city"
          class="group relative flex flex-col md:flex-row md:items-center gap-4 py-6 px-4 md:px-6 border-l-2 border-transparent hover:border-l-red-600 hover:bg-red-600/5 transition-all duration-200 cursor-pointer"
        >
          <!-- Fecha -->
          <div class="w-24 shrink-0">
            <p class="text-5xl font-black text-red-600 leading-none">{{ show.day }}</p>
            <p class="text-[10px] uppercase tracking-[3px] text-white/40 font-semibold mt-1">
              {{ show.month }}
            </p>
          </div>

          <!-- Ciudad + Venue -->
          <div class="flex-1">
            <h3 class="text-2xl font-bold tracking-wide text-white">{{ show.city }}</h3>
            <p class="text-sm text-white/40 mt-1">{{ show.venue }}</p>
          </div>

          <a href="#tickets" class="shrink-0 cursor-pointer border border-red-600 text-red-600 hover:bg-red-600 hover:text-black transition-all duration-200 text-xs font-bold uppercase tracking-[3px] px-6 py-3">
            Comprar →
          </a>
        </div>
      </div>

    </div>
  </section>
</template>