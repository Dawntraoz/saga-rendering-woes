<template>
  <article :id="item.slug" class="flex flex-col items-center justify-center mt-64">
    <figure class="w-full">
      <img
        v-if="item.character?.illustration"
        height="250"
        width="250"
        class="mx-auto w-[250px] h-[250px]"
        :src="item.character.illustration"
        :alt="`${item.character.name} illustration`"
        loading="lazy"
      />
    </figure>
    <NuxtLink :to="`/slide/${item.slug}#${item.slug}`" class="focus-visible:outline-none focus-visible:text-white">
      <h2 class="grid grid-cols-[0px_1fr_0px] items-end justify-items-center text-2xl uppercase">
        <span class="-mr-8 w-24 h-16 bg-contain bg-no-repeat bg-left-bottom" style="background-image: url('/illustrations/half-bottom-text-artwork.svg')"></span>
        <span class="pb-1.5">{{ item.title }}</span>
        <span class="-ml-8 w-24 h-16 bg-contain bg-no-repeat bg-right-bottom -scale-x-100" style="background-image: url('/illustrations/half-bottom-text-artwork.svg')"></span>
      </h2>
    </NuxtLink>
  </article>
</template>

<script setup>
defineProps({
  item: Object
})
</script>
