<script setup lang="ts">
import type { Category, HomepageSection } from '~/types/catalog'
import { applyCatalogImageFallback } from '~/utils/catalog'

const props = defineProps<{ section: HomepageSection }>()
const categories = computed(() => props.section.items
  .filter((item): item is Category => !('price' in item))
  .sort((a, b) => (a.sort_order ?? Number.MAX_SAFE_INTEGER) - (b.sort_order ?? Number.MAX_SAFE_INTEGER)
    || a.name.localeCompare(b.name))
  .slice(0, 6))
const fallbacks = [
  'https://images.unsplash.com/photo-1594035910387-fea47794261f?auto=format&fit=crop&w=900&q=85',
  'https://images.unsplash.com/photo-1608528577891-eb055944f2e7?auto=format&fit=crop&w=900&q=85',
  'https://images.unsplash.com/photo-1615634260167-c8cdede054de?auto=format&fit=crop&w=900&q=85',
]
</script>

<template>
  <section v-if="categories.length" class="bg-white">
    <div class="mx-auto max-w-[1280px] px-4 py-12 sm:px-6 sm:py-24 lg:px-8">
      <div class="mb-5 border-b border-neutral-200 pb-4 sm:mb-10 sm:pb-8">
        <p class="mb-2 text-xs font-semibold uppercase tracking-[0.2em] text-[#72531d] sm:text-glam-gold">The scent cabinet</p>
        <h2 class="font-display text-3xl sm:text-5xl">{{ section.title }}</h2>
        <p v-if="section.subtitle" class="mt-3 max-w-xl text-sm leading-6 text-neutral-600">{{ section.subtitle }}</p>
      </div>
      <div class="grid grid-cols-2 gap-3 sm:grid-cols-3 sm:gap-x-6 sm:gap-y-9 lg:grid-cols-6 lg:gap-x-5">
        <NuxtLink
          v-for="(category, index) in categories"
          :key="category.id"
          :to="`/category/${category.slug}`"
          class="group flex min-w-0 flex-col overflow-hidden rounded-sm border border-neutral-200 bg-glam-ivory focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-glam-ink sm:block sm:overflow-visible sm:rounded-none sm:border-0 sm:bg-transparent sm:text-center"
        >
          <div class="relative aspect-[4/3] overflow-hidden bg-neutral-100 sm:aspect-square sm:rounded-full sm:ring-1 sm:ring-neutral-200 sm:group-hover:ring-glam-gold sm:group-hover:ring-offset-4 sm:group-hover:ring-offset-white">
            <img :src="catalogImageUrl(category.images, fallbacks[index % fallbacks.length])" alt="" class="h-full w-full object-cover motion-safe:transition-transform motion-safe:duration-700 motion-safe:sm:group-hover:scale-105" loading="lazy" width="480" height="480" @error="applyCatalogImageFallback($event, fallbacks[index % fallbacks.length])">
          </div>
          <div class="flex min-h-12 flex-1 items-center justify-between gap-2 px-3 py-2 sm:mt-5 sm:block sm:min-h-0 sm:p-0">
            <h3 class="min-w-0 wrap-anywhere font-display text-base leading-tight text-neutral-950 sm:truncate sm:text-2xl">{{ category.name }}</h3>
            <UIcon name="i-lucide-chevron-right" aria-hidden="true" class="size-4 shrink-0 text-[#72531d] sm:hidden" />
          </div>
        </NuxtLink>
      </div>
    </div>
  </section>
</template>
