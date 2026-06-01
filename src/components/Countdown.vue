<script setup lang="ts">
import { reactive, onMounted, onUnmounted } from 'vue'

const TARGET = new Date('2026-10-12T20:00:00').getTime()

function pad(n: number) {
  return String(n).padStart(2, '0')
}

function calc() {
  const diff = TARGET - Date.now()
  if (diff <= 0) return { days: 0, hours: 0, mins: 0, secs: 0 }
  return {
    days:  Math.floor(diff / 86_400_000),
    hours: Math.floor((diff % 86_400_000) / 3_600_000),
    mins:  Math.floor((diff % 3_600_000)  / 60_000),
    secs:  Math.floor((diff % 60_000)     / 1_000),
  }
}

const time = reactive(calc())

let intervalId: ReturnType<typeof setInterval>

onMounted(() => {
  intervalId = setInterval(() => {
    const t = calc()
    time.days  = t.days
    time.hours = t.hours
    time.mins  = t.mins
    time.secs  = t.secs
  }, 1000)
})

onUnmounted(() => clearInterval(intervalId))

const units = [
  { label: 'Días',  key: 'days'  },
  { label: 'Horas', key: 'hours' },
  { label: 'Min',   key: 'mins'  },
  { label: 'Seg',   key: 'secs'  },
] as const
</script>

<template>
  <div class="bg-red-600 px-6 md:px-10 py-7 flex flex-col md:flex-row items-center justify-between gap-6">

    <!-- Texto izquierda -->
    <div>
      <p class="text-xs font-semibold uppercase tracking-[4px] text-black/50">
        Faltan para Quito
      </p>
      <p class="text-sm font-bold tracking-[2px] text-black/70 mt-1 uppercase">
        12 Oct 2026 · Estadio Olímpico
      </p>
    </div>

    <!-- Dígitos -->
    <div class="flex items-start gap-2">
      <template v-for="(u, i) in units" :key="u.label">
        <div class="flex items-start gap-2">
          <div class="text-center">
            <p class="text-5xl md:text-6xl font-black text-black leading-none tabular-nums">
              {{ pad(time[u.key]) }}
            </p>
            <p class="text-[10px] font-semibold uppercase tracking-[3px] text-black/50 mt-1">
              {{ u.label }}
            </p>
          </div>
          <span v-if="i < units.length - 1" class="text-4xl font-black text-black/30 leading-tight">:</span>
        </div>
      </template>
    </div>

    <!-- CTA derecha -->
    <a
      href="#tickets"
      class="bg-black hover:bg-neutral-900 transition-colors text-red-600 text-xs font-bold uppercase tracking-[3px] px-7 py-3 whitespace-nowrap"
    >
      Preventa Ahora
    </a>

  </div>
</template>