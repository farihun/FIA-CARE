<script setup lang="ts">
import { HeartHandshake } from 'lucide-vue-next'
</script>

<template>
  <section class="bg-gradient-to-b from-blue-950 to-blue-900 text-center py-20 px-6">
    <!-- Badge -->
    <div class="inline-flex items-center gap-2 bg-blue-800/50 px-4 py-1 rounded-full mb-6">
      <HeartHandshake class="w-4 h-4 text-blue-300" />
      <span class="text-blue-300 text-sm font-medium">Visi & Misi</span>
    </div>

    <!-- Headline -->
    <h2 class="text-4xl md:text-5xl font-bold text-white mb-4 max-w-4xl mx-auto">
      Menjadi Penyedia Layanan Perawatan Luka Terpercaya
    </h2>

    <!-- Subheadline / Visi -->
    <p class="text-gray-300 max-w-2xl mx-auto mb-10">
      Memberikan harapan baru dan meningkatkan kualitas hidup pasien melalui pendekatan profesional,
      humanis, dan berbasis bukti ilmiah.
    </p>

    <!-- Misi -->
    <div
      class="max-w-3xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-6 text-left text-gray-300 mb-10"
    >
      <div class="bg-white/5 rounded-xl p-6">
        <h3 class="text-lg font-semibold text-white mb-2">Misi 1</h3>
        <p>
          Memberikan layanan perawatan luka komprehensif yang berfokus pada penyembuhan optimal,
          pencegahan infeksi, dan pemulihan kualitas hidup pasien.
        </p>
      </div>
      <div class="bg-white/5 rounded-xl p-6">
        <h3 class="text-lg font-semibold text-white mb-2">Misi 2</h3>
        <p>
          Mendukung keluarga pasien dengan edukasi dan pendampingan agar tercipta lingkungan
          penyembuhan yang nyaman, aman, dan holistik.
        </p>
      </div>
    </div>
  </section>
</template>
