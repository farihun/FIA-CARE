<template>
  <section id="service" class="mx-auto max-w-6xl px-4 xl:px-0 py-20">
    <div class="mb-12 text-center space-y-4">
      <h2 class="font-bold text-5xl">Layanan Kami</h2>
      <p class="text-muted-foreground">Temukan berbagai layanan kesehatan terbaik untuk Anda</p>
    </div>
    <ServiceGrid />
  </section>
</template>

<script lang="ts" setup>
import ServiceGrid from './ServiceGrid.vue'
</script>
