<template>
  <LoadingScreen v-if="isLoading" />
  <div class="container p-6 md:p-24">
    <section class="pt-28 bg-image-frame">
      <h1 class="flex flex-col text-xl md:text-2xl font-medium uppercase text-center pb-6">
        A saga of
        <span class="font-extrabold text-4xl md:text-5xl">web rendering woes</span>
      </h1>
      <article class="flex flex-col gap-8 items-center">
        <figure>
          <img height="338" width="500" src="/illustrations/baudelaires.svg" alt="The Baudelaires illustration" />
        </figure>
        <h2 class="text-2xl sm:text-3xl pb-2 uppercase bg-gradient-to-br from-woes-gold to-woes-brown inline-block text-transparent bg-clip-text">The website story</h2>
      </article>
    </section>
    <section class="grid grid-cols-1 md:grid-cols-[1fr_auto_1fr] auto-rows-[minmax(0,_280px)] md:gap-x-10 pt-12 pb-48 max-w-3xl mx-auto">
      <TimelineItem
        v-for="(rendering, index) in webRendering"
        :key="`timeline-item-${index}`"
        :class="`${index % 2 === 0 ? 'md:col-start-3' : 'md:col-start-1'} row-start-${index+1}`"
        :item="rendering"
      />
      <img v-for="(rendering, index) in webRendering" class="mx-auto -mt-2  col-start-2 col-end-2" :class="[ index%2!==0 && '-scale-x-100 -ml-4', `row-start-${index+1}`]" src="/illustrations/timeline-art-right.svg" />
    </section>
    <NuxtPage />
  </div>
</template>

<script setup>
import { webRendering } from '@/assets/data/rendering-modes.json'

const isLoading = ref(true);
onMounted(async () => {
  await document.fonts.ready;
  setTimeout(() => {
    isLoading.value = false;
  }, "1000");
})
</script>

<style scoped>
.bg-image-frame {
  background: no-repeat center url('/illustrations/frame-with-eye.svg');
  background-size: contain;
}
</style>