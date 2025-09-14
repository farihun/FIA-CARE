<script setup lang="ts">
import { Button } from '@/components/ui/button'
import { Stethoscope } from 'lucide-vue-next'
</script>

<template>
  <section
    class="relative min-h-[80vh] sm:min-h-[90vh] flex items-center px-6 sm:px-10 lg:px-14 pt-20 sm:pt-24"
    id="hero"
  >
    <!-- Background image -->
    <img
      src="/hero-1.webp"
      alt="hero img"
      class="absolute top-0 left-0 w-full h-full object-cover -z-10"
    />
    <div
      class="absolute top-0 left-0 w-full h-full bg-gradient-to-t from-black/80 to-black/20 -z-10 pointer-events-none"
    ></div>

    <!-- Content -->
    <div
      class="relative z-10 max-w-xl sm:max-w-2xl text-white text-center sm:text-left mx-auto sm:mx-0"
    >
      <!-- Headline -->
      <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold leading-tight mb-4 sm:mb-6">
        Merawat Luka, Menguatkan Harapan
      </h1>

      <!-- Subheading -->
      <p class="text-base sm:text-lg text-gray-200 mb-6 sm:mb-8">
        FIA CARE adalah penyedia layanan kesehatan yang berfokus pada perawatan luka dengan
        pendekatan profesional, humanis, dan berbasis bukti ilmiah. Kami hadir untuk membantu
        mempercepat penyembuhan dan meningkatkan kualitas hidup Anda.
      </p>

      <!-- CTA Buttons -->
      <div class="flex flex-col sm:flex-row justify-center sm:justify-start gap-4">
        <Button
          as-child
          size="lg"
          class="rounded-2xl bg-blue-500 hover:bg-blue-600 w-full sm:w-auto"
        >
          <a href="https://wa.link/vrou5h" target="_blank" rel="noopener noreferrer">
            <Stethoscope class="w-5 h-5 mr-2" /> Buat Janji Perawatan
          </a>
        </Button>
        <Button
          size="lg"
          variant="outline"
          as-child
          class="rounded-2xl bg-transparent hover:text-white border-white text-white hover:bg-white/10 w-full sm:w-auto"
        >
          <a href="#service">Pelajari Layanan Kami</a>
        </Button>
      </div>
    </div>
  </section>
</template>
