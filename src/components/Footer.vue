<script setup lang="ts">
</script>

<template>
  <footer class="bg-neutral-950 border-t border-red-500/10 px-6 pt-14 pb-8">
    <div class="max-w-5xl mx-auto">

      <!-- Top -->
      <div class="flex flex-col md:flex-row md:items-start md:justify-between gap-10 mb-12">
        <div>
          <p class="text-red-600 font-black text-base uppercase tracking-[3px]">
            Twenty One Pilots
          </p>
          <p class="text-xs text-white/25 tracking-widest mt-2 uppercase">
            Breach World Tour · Ecuador 2026
          </p>
        </div>

        <div class="flex gap-16 text-sm">
          <div>
            <p class="text-[10px] uppercase tracking-[3px] text-white/25 font-semibold mb-4">Tour</p>
            <div class="flex flex-col gap-2">
              <a href="#tour" class="text-white/50 hover:text-white transition-colors text-xs">Quito</a>
              <a href="#tour" class="text-white/50 hover:text-white transition-colors text-xs">Guayaquil</a>
              <a href="#tour" class="text-white/50 hover:text-white transition-colors text-xs">Cuenca</a>
            </div>
          </div>
          <div>
            <p class="text-[10px] uppercase tracking-[3px] text-white/25 font-semibold mb-4">Info</p>
            <div class="flex flex-col gap-2">
              <a href="#tickets" class="text-white/50 hover:text-white transition-colors text-xs">Preventa</a>
              <a href="#about"   class="text-white/50 hover:text-white transition-colors text-xs">Álbum</a>
            </div>
          </div>
        </div>
      </div>

      <!-- Divider -->
      <div class="h-px bg-linear-to-r from-transparent via-red-600/30 to-transparent mb-6" />

      <!-- Bottom -->
      <div class="flex flex-col md:flex-row items-center justify-between gap-4">
        <p class="text-[10px] text-white/20 tracking-widest uppercase">
          © 2026 Twenty One Pilots. Todos los derechos reservados.
        </p>
      </div>

    </div>
  </footer>
</template>