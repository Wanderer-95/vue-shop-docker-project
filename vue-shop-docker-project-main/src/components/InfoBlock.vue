<script setup>

import {inject} from "vue";

defineProps({
  title: String,
  description: String,
  imageUrl: String,
});

const { closeDrawer } = inject('cart');

</script>

<template>

  <div class="flex flex-col gap-2 items-center text-center">
    <img width="120" height="120" :src="imageUrl" alt="Info image">
    <h2 class="text-xl font-medium">{{ title }}</h2>
    <p class="text-lg text-slate-400">{{ description }}</p>
    <button
      @click="closeDrawer"
      class="disabled:bg-slate-300 relative cursor-pointer px-20 bg-lime-400 hover:bg-lime-600 active:bg-lime-700 text-white text-base font-medium py-4 rounded-full transition-colors duration-300 flex items-center justify-center"
    >
      Вернуться назад
      <span class="absolute text-xl left-5 top-4 rotate-180">→</span>
    </button>
  </div>

</template>

<style scoped>

</style>
