<script setup>

import Card from "@/components/Card.vue";

defineProps({
  items: Array
})

const emit = defineEmits(['addToFavorite', 'addToCart']);

</script>

<template>

  <div class="grid grid-cols-4 gap-5" v-auto-animate>

    <Card
      v-for="item in items"
      :key="item.id"
      :title="item.title"
      :image-url="item.imageUrl"
      :price="item.price"
      :isFavorite="item.isFavorite"
      :isAdded="item.isAdded"
      :onClickFavorite="() => emit('addToFavorite', item)"
      :onClickAdd="() => emit('addToCart', item)"
    />

  </div>

</template>

<style scoped>

</style>
