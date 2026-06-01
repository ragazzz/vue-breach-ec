<script setup lang="ts">
import artistPhoto from '../images/tyler-and-josh.png'

interface Track {
  num: string
  title: string
  featured: boolean
  duration: string
}

const tracks: Track[] = [
  { num: '01', title: 'The Contract', featured: true,  duration: '3:45' },
  { num: '02', title: 'Drum Show', featured: true, duration: '3:23' },
  { num: '03', title: 'City Walls', featured: true,  duration: '5:22' },
  { num: '04', title: 'Center Mass', featured: true, duration: '3:48' },
  { num: '05', title: 'Rawfear', featured: true, duration: '3:22' },
  { num: '06', title: 'Cottonwood', featured: false,  duration: '3:08' },
  { num: '07', title: 'One Way', featured: false, duration: '2:43' },
  { num: '08', title: 'Days Lie Dormant', featured: false, duration: '3:26' },
  { num: '09', title: 'Garbage', featured: false, duration: '3:16' },
  { num: '10', title: 'Downstairs', featured: true, duration: '5:26' },
  { num: '11', title: 'Robot Voices', featured: false, duration: '3:57' },
  { num: '12', title: 'Tally', featured: false, duration: '3:32' },
  { num: '13', title: 'Intentions', featured: false, duration: '2:15' },
  { num: '14', title: 'Drag Path', featured: true, duration: '5:04' },
]
</script>

<template>
  <section id="about" class="bg-neutral-900 py-24 px-6 border-y border-red-500/10">
    <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-16 items-center">

      <!-- Portada -->
      <div class="relative aspect-square bg-neutral-950 flex items-center justify-center overflow-hidden border border-red-500/10">
        <!-- Esquinas decorativas -->
        <span class="absolute top-4 left-4 w-8 h-8 border-t-2 border-l-2 border-red-800/50" />
        <span class="absolute bottom-4 right-4 w-8 h-8 border-b-2 border-r-2 border-red-800/50" />

        <img
          :src="artistPhoto"
          alt="Tyler and Josh — Breach Era"
          class="w-full h-full object-cover object-top opacity-80"
          :style="{
            maskImage: 'linear-gradient(to bottom, black 70%, transparent 100%)',
            WebkitMaskImage: 'linear-gradient(to bottom, black 70%, transparent 100%)',
          }"
        />

        <!-- Overlay -->
        <div class="absolute inset-0 bg-linear-to-t from-black/80 via-transparent to-transparent" />
        <div class="absolute bottom-6 left-6">
          <p class="text-4xl font-black text-red-600 leading-none">BREACH</p>
          <p class="text-xs uppercase tracking-[4px] text-white/40 mt-1">
            Twenty One Pilots · 2025
          </p>
        </div>
      </div>

      <!-- Info + tracklist -->
      <div>
        <p class="text-xs uppercase tracking-[5px] text-red-500 font-semibold mb-3">
          El Álbum
        </p>
        <h2 class="text-4xl font-heading mb-6">Sobre Breach</h2>
        <p class="text-sm text-white/50 leading-relaxed mb-8">
          Breach es el octavo álbum de estudio de Twenty One Pilots, lanzado en 2025.
          Explora temas de lucha interna, esperanza y resistencia — una evolución oscura
          y poderosa del sonido que los hizo icónicos en todo el mundo.
        </p>

        <!-- Tracklist -->
        <div class="divide-y divide-white/5">
          <div
            v-for="track in tracks"
            :key="track.num"
            class="flex items-center gap-4 py-3 group"
          >
            <span class="text-xs text-white/20 font-semibold w-6 text-right shrink-0">
              {{ track.num }}
            </span>
            <span class="flex-1 text-sm text-white/80 group-hover:text-white transition-colors">
              {{ track.title }}
            </span>
            <span
              v-if="track.featured"
              class="text-[9px] font-bold uppercase tracking-[2px] text-red-500 bg-red-500/10 px-2 py-1 shrink-0"
            >
              Hit
            </span>
            <span class="text-xs text-white/25 shrink-0">{{ track.duration }}</span>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>