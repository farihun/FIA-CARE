<script setup lang="ts">
import { FacebookIcon, TwitterIcon, InstagramIcon, LinkedinIcon } from 'lucide-vue-next'

const footerLinks = {
  product: [
    { name: 'Service', href: '#service' },
    { name: 'Information', href: '#information' },
    { name: 'Contact', href: '#contact' },
  ],
}

const socialLinks = [
  { icon: FacebookIcon, href: '#' },
  { icon: TwitterIcon, href: '#' },
  { icon: InstagramIcon, href: '#' },
  { icon: LinkedinIcon, href: '#' },
]
</script>

<template>
  <section class="relative w-full flex items-center bg-white pt-8 pb-4 md:pt-16 md:pb-8">
    <div class="container mx-auto px-4 md:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row justify-between gap-12 lg:gap-40">
        <!-- Brand Column -->
        <div class="space-y-6 max-w-[300px]">
          <div class="flex items-center space-x-2">
            <img src="/logo website.png" alt="Logo" class="w-8" />
            <span class="text-xl font-bold">FIA CARE</span>
          </div>
          <p class="text-muted-foreground">Merawat Luka, Menguatkan Harapan</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 flex-1">
          <!-- Product Links -->
          <div class="space-y-6">
            <h3 class="text-lg font-semibold">Quick Links</h3>
            <ul class="space-y-3">
              <li v-for="link in footerLinks.product" :key="link.name">
                <a
                  :href="link.href"
                  class="text-muted-foreground hover:text-primary transition-colors"
                >
                  {{ link.name }}
                </a>
              </li>
            </ul>
          </div>

          <!-- Legal Links -->
          <div class="space-y-6">
            <h3 class="text-lg font-semibold">Social</h3>

            <!-- Social Links -->
            <div class="flex gap-4 pt-4">
              <a
                v-for="social in socialLinks"
                :key="social.href"
                :href="social.href"
                class="text-muted-foreground hover:text-primary transition-colors"
              >
                <component :is="social.icon" class="size-5" />
              </a>
            </div>
          </div>
        </div>
      </div>

      <!-- Bottom Bar -->
      <div class="border-t mt-16 pt-8">
        <div class="flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-sm text-muted-foreground">
            {{ new Date().getFullYear() }} FIA CARE. All rights reserved.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>
