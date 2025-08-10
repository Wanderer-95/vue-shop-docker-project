<script setup>

import {inject, onMounted, ref} from "vue";
import axios from "axios";
import CardList from "@/components/CardList.vue";

const { onClickAddPlus, addToFavorite, cart} = inject('cart');

const { favorites } = inject('favorites');

onMounted(async () => {
  try {
    const localCart = localStorage.getItem('cart');
    cart.value = localCart ? JSON.parse(localCart) : [];
    const {data} = await axios.get("https://948e752195939d18.mokky.dev/favorites");

    favorites.value = data.map((favorite) => {
      return {
        id: favorite.id,
        item: favorite.item,
      }
    });
    favorites.value = favorites.value.map((favorite) => {
      return {
        ...favorite.item,
        favoriteId: favorite.id,
        isAdded: cart.value.some((cartItem) => cartItem.favoriteId === favorite.id),
        favoriteItem: true
      }
    });
  } catch (err) {
    console.log(err);
  }
})

</script>

<template>

  <h2 class="text-3xl font-bold mb-8">Мои закладки</h2>

  <CardList :items="favorites" @addToFavorite="addToFavorite" @addToCart="onClickAddPlus"/>

</template>

<style scoped>

</style>
