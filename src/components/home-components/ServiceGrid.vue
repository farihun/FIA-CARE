<template>
  <BentoGrid>
    <BentoGridItem
      v-for="(item, index) in items"
      :key="index"
      :class="index === 3 || index === 6 ? 'md:col-span-2' : ''"
      class="border border-border"
    >
      <template #header>
        <div class="flex w-full h-[150px] md:h-full space-x-4 relative rounded-md overflow-hidden">
          <img
            :src="item.img"
            :alt="item.title"
            class="absolute top-0 left-0 w-full h-full object-cover"
          />
        </div>
      </template>

      <template #title>
        <strong>{{ item.title }}</strong>
      </template>

      <template #icon> </template>

      <template #description>
        <p>{{ item.description }}</p>
      </template>
    </BentoGridItem>
  </BentoGrid>
</template>

<script lang="ts" setup>
import BentoGrid from '../ui/bento-grid/BentoGrid.vue'
import BentoGridItem from '../ui/bento-grid/BentoGridItem.vue'

const items = [
  {
    title: 'Wound Care',
    img: '/wound_care.webp',
    description:
      'Perawatan dilakukan oleh perawat terlatih, tujuannya adalah mempercepat penyembuhan, mencegah infeksi, serta meminimalkan risiko komplikasi.',
  },
  {
    title: 'Hospice Care',
    img: '/hospice_care.webp',
    description:
      'Fokus layanan adalah meningkatkan kualitas hidup pasien, mengurangi rasa sakit, serta memberikan dukungan emosional dan spiritual bagi pasien dan keluarganya.',
  },
  {
    title: 'Home Care',
    img: '/home_care.webp',
    description:
      'Tim perawat profesional datang langsung ke lokasi untuk melakukan perawatan luka, pemeriksaan kondisi pasien, edukasi keluarga, dan pemantauan progres penyembuhan.',
  },
  {
    title: 'Respite Care',
    img: '/respite_care.webp',
    description:
      ' Layanan perawatan sementara yang dirancang untuk mengurangi beban fisik amosional keluarga, sehingga keluarga memiliki waktu untuk istirahat atau melakukan aktivitas lain tanpa khawatir, sekaligus memastikan pasien mendapatkan perawatan optimal',
  },
  {
    title: 'Day Care',
    img: '/day_care.webp',
    description:
      ' Layanan penitipan anak yang aman, nyaman, dan edukatif bagi anak-anak ketika orang tua sedang bekerja atau memiliki kesibukan lain',
  },
]
</script>
