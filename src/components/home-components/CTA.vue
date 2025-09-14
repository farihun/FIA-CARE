<script setup lang="ts">
import { Button } from '@/components/ui/button'
import { HeartPulse, Stethoscope } from 'lucide-vue-next'
</script>

<template>
  <section id="contact" class="bg-gradient-to-b from-blue-900 to-blue-950 text-center py-20 px-6">
    <!-- Badge -->
    <div class="inline-flex items-center gap-2 bg-blue-800/50 px-4 py-1 rounded-full mb-6">
      <HeartPulse class="w-4 h-4 text-blue-300" />
      <span class="text-blue-300 text-sm font-medium">Layanan Profesional</span>
    </div>

    <!-- Headline -->
    <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">Mulai Perawatan Anda Hari Ini</h2>

    <!-- Subheadline -->
    <p class="text-gray-300 max-w-2xl mx-auto mb-8">
      FIA CARE hadir memberikan solusi perawatan luka yang profesional, humanis, dan berbasis bukti
      ilmiah. Pesan jadwal perawatan sekarang dan tingkatkan kualitas hidup Anda.
    </p>

    <!-- CTA Buttons -->
    <div class="flex flex-wrap justify-center gap-4 mb-10">
      <Button as-child size="lg" class="rounded-2xl bg-blue-500 hover:bg-blue-600">
        <a href="https://wa.link/vrou5h" target="_blank" rel="noopener noreferrer">
          <Stethoscope class="w-5 h-5 mr-2" /> Buat Janji Perawatan
        </a>
      </Button>
    </div>

    <!-- Benefits Row -->
    <div class="flex flex-wrap justify-center gap-6 text-gray-400 text-sm">
      <span>Perawat Terlatih</span>
      <span>Home Care & Hospice Care</span>
      <span>Dukungan Edukasi Keluarga</span>
    </div>
  </section>
</template>
