<script setup lang="ts">
import { ClipboardList, Info, LucideHome, PhoneCall } from 'lucide-vue-next'

import { Button } from '@/components/ui/button'

import {
  NavigationMenu,
  NavigationMenuItem,
  NavigationMenuLink,
  NavigationMenuList,
} from '@/components/ui/navigation-menu'
import { Popover, PopoverContent, PopoverTrigger } from '@/components/ui/popover'

// Navigation links array to be used in both desktop and mobile menus
const navigationLinks = [
  { href: '#hero', label: 'Home', icon: LucideHome, active: true },
  { href: '#service', label: 'Service', icon: ClipboardList },
  { href: '#information', label: 'Information', icon: Info },
  { href: '#contact', label: 'Contact', icon: PhoneCall },
]
</script>

<template>
  <header
    class="container z-[99] border px-4 md:px-6 fixed top-8 left-1/2 -translate-x-1/2 rounded-full bg-black/40"
  >
    <div class="flex h-16 items-center justify-between gap-4">
      <!-- Left side -->
      <div class="flex flex-1 items-center gap-2">
        <!-- Mobile menu trigger -->
        <Popover>
          <PopoverTrigger as-child>
            <Button
              class="group size-8 text-white hover:text-muted-foreground md:hidden"
              variant="ghost"
              size="icon"
            >
              <svg
                class="pointer-events-none"
                width="16"
                height="16"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
                xmlns="http://www.w3.org/2000/svg"
              >
                <path
                  d="M4 12L20 12"
                  class="origin-center -translate-y-[7px] transition-all duration-300 ease-[cubic-bezier(.5,.85,.25,1.1)] group-aria-expanded:translate-x-0 group-aria-expanded:translate-y-0 group-aria-expanded:rotate-[315deg]"
                />
                <path
                  d="M4 12H20"
                  class="origin-center transition-all duration-300 ease-[cubic-bezier(.5,.85,.25,1.8)] group-aria-expanded:rotate-45"
                />
                <path
                  d="M4 12H20"
                  class="origin-center translate-y-[7px] transition-all duration-300 ease-[cubic-bezier(.5,.85,.25,1.1)] group-aria-expanded:translate-y-0 group-aria-expanded:rotate-[135deg]"
                />
              </svg>
            </Button>
          </PopoverTrigger>
          <PopoverContent align="start" class="w-36 bg-black/80 z-[100] p-1 md:hidden">
            <NavigationMenu class="max-w-none *:w-full">
              <NavigationMenuList class="flex-col items-start gap-0 md:gap-2">
                <NavigationMenuItem
                  v-for="(link, index) in navigationLinks"
                  :key="index"
                  class="w-full"
                >
                  <NavigationMenuLink
                    :href="link.href"
                    class="flex-row items-center gap-2 py-1.5"
                    :active="link.active"
                  >
                    <component :is="link.icon" :size="16" aria-hidden="true" />
                    <span>{{ link.label }}</span>
                  </NavigationMenuLink>
                </NavigationMenuItem>
              </NavigationMenuList>
            </NavigationMenu>
          </PopoverContent>
        </Popover>
        <!-- Logo -->
        <div class="flex items-center">
          <a href="#" class="text-primary hover:text-primary/90 flex items-center gap-2 font-bold">
            <img src="/logo website.png" alt="Logo" class="w-8" />
            <span class="leading-4 text-white">FIA CARE</span>
          </a>
        </div>
      </div>
      <!-- Middle area -->
      <NavigationMenu class="max-md:hidden">
        <NavigationMenuList class="gap-2">
          <NavigationMenuItem v-for="(link, index) in navigationLinks" :key="index">
            <NavigationMenuLink
              :active="link.active"
              :href="link.href"
              class="flex-row items-center gap-2 py-1.5 font-medium"
            >
              <component :is="link.icon" :size="16" aria-hidden="true" />
              <span>{{ link.label }}</span>
            </NavigationMenuLink>
          </NavigationMenuItem>
        </NavigationMenuList>
      </NavigationMenu>
      <!-- Right side -->
    </div>
  </header>
</template>
