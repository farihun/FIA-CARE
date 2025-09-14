<template>
  <section id="information" class="mx-auto max-w-6xl px-4 xl:px-0 py-20">
    <div class="mb-12 text-center space-y-4">
      <h2 class="font-bold text-5xl">FAQ</h2>
      <p class="text-muted-foreground">Temukan jawaban atas pertanyaan umum seputar layanan kami</p>
    </div>
    <FAQAccordion />
  </section>
</template>

<script lang="ts" setup>
import FAQAccordion from './FAQAccordion.vue'
</script>
