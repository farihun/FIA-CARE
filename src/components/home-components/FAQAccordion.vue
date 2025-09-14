<script setup lang="ts">
import {
  Accordion,
  AccordionContent,
  AccordionItem,
  AccordionTrigger,
} from '@/components/ui/accordion'

const items = [
  {
    id: '1',
    title: 'Apa itu layanan Wound Care di FIA CARE?',
    content:
      'Layanan Wound Care di FIA CARE adalah program perawatan luka yang dirancang untuk membantu pasien dalam proses penyembuhan luka dengan pendekatan yang profesional dan berbasis bukti ilmiah.',
  },
  {
    id: '2',
    title: 'Apakah FIA CARE menyediakan layanan perawatan di rumah (Home Care)?',
    content:
      'FIA CARE menyediakan layanan perawatan di rumah (Home Care) untuk pasien yang membutuhkan perawatan lanjutan setelah perawatan di rumah sakit. Tim medis kami akan memberikan perawatan yang sesuai dengan kebutuhan pasien di kenyamanan rumah mereka.',
  },
  {
    id: '3',
    title: 'Bagaimana cara membuat janji perawatan?',
    content:
      'Anda dapat membuat janji perawatan dengan menghubungi tim layanan pelanggan kami melalui telepon atau mengisi formulir pendaftaran di situs web kami. Tim kami akan membantu Anda menjadwalkan janji yang sesuai dengan kebutuhan Anda.',
  },
  {
    id: '4',
    title: 'Berapa biaya perawatan luka di FIA CARE?',
    content:
      'Biaya perawatan luka di FIA CARE bervariasi tergantung pada jenis perawatan yang dibutuhkan dan tingkat keparahan luka. Kami sarankan Anda menghubungi tim layanan pelanggan kami untuk mendapatkan estimasi biaya yang lebih akurat.',
  },
  {
    id: '5',
    title: 'Apakah perlu membawa rujukan dari dokter?',
    content:
      'Tidak perlu membawa rujukan dari dokter untuk mendapatkan layanan di FIA CARE. Namun, jika Anda memiliki rujukan, itu dapat membantu tim medis kami dalam memberikan perawatan yang lebih tepat sesuai kebutuhan Anda.',
  },
]
</script>

<template>
  <div class="space-y-4">
    <Accordion type="single" collapsible class="w-full space-y-2" :default-value="'1'">
      <AccordionItem
        v-for="item in items"
        :key="item.id"
        :value="item.id"
        class="bg-background rounded-md border px-4 py-1 outline-none last:border-b"
      >
        <AccordionTrigger
          class="items-center py-2 text-left text-[15px] leading-6 font-semibold hover:no-underline"
        >
          {{ item.title }}
        </AccordionTrigger>
        <AccordionContent class="text-muted-foreground pb-2">
          {{ item.content }}
        </AccordionContent>
      </AccordionItem>
    </Accordion>
  </div>
</template>
