<script setup>

defineProps({
  id: Number,
  title: String,
  imageUrl: String,
  price: Number,
  isFavorite: Boolean,
  isAdded: Boolean,
  onClickFavorite: Function,
  onClickAdd: Function,
})

</script>

<template>

  <div class="bg-white relative border border-slate-200 p-8 cursor-pointer rounded-3xl transition hover:-translate-y-3 hover:shadow-2xl">
    <img @click="onClickFavorite" :src="!isFavorite ? '/like-1.svg' : '/like-2.svg'" alt="Like" class="absolute left-10 top-10">
    <img :src="imageUrl" alt="Sneaker">
    <p class="mt-4">{{ title }}</p>

    <div class="flex justify-between mt-4">
      <div class="flex flex-col">
        <span class="text-slate-400">Цена</span>
        <span class="font-bold">{{ price }} руб.</span>
      </div>
      <button @click="onClickAdd" class="cursor-pointer">
        <img :src="!isAdded ? '/plus.svg' : 'checked.svg'" alt="Plus">
      </button>
    </div>
  </div>

</template>

<style scoped>

</style>
