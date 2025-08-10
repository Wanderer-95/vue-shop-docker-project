<script setup>

import Header from "@/components/Header.vue";
import Drawer from "@/components/Drawer.vue";
import {computed, provide, ref, watch} from "vue";
import axios from "axios";

const items = ref([]);
const drawerOpen = ref(false);
const cart = ref([]);
const favorites = ref([]);

const totalPrice = computed(() => cart.value.reduce((acc, item) => acc + item.price, 0));

const vatPrice = computed(() => Math.round((totalPrice.value * 5) / 100));
const addToFavorite = async item => {
  try {
    if (!item.isFavorite) {
      item.isFavorite = true;
      const {data: favorite} = await axios.post('https://948e752195939d18.mokky.dev/favorites', {
        item_id: item.id,
        item
      });
      item.favoriteId = favorite.id;
    } else {
      item.isFavorite = false;
      const {data} = await axios.delete(`https://948e752195939d18.mokky.dev/favorites/${item.favoriteId}`);
      item.favoriteId = null;
      if (item.favoriteItem) {
        const index = favorites.value.indexOf(item)
        favorites.value.splice(index, 1);
      }
    }
  } catch (err) {
    console.log(err);
  }
}

const removeFromCart = (item) => {
  [items.value, favorites.value].forEach(list => {
    const found = list.find(i => i.id === item.id);
    if (found) {
      found.isAdded = false;
    }
  });

  const index = cart.value.findIndex(i => i.id === item.id);
  if (index !== -1) {
    cart.value.splice(index, 1);
  }
};

const addToCart = (item) => {
  item.isAdded = true;
  cart.value.push(item);
}

const onClickAddPlus = (item) => {
  if (!item.isAdded) {
    addToCart(item);
  } else {
    removeFromCart(item)
  }
}

const openDrawer = () => {
  drawerOpen.value = true;
}

const closeDrawer = () => {
  drawerOpen.value = false;
}

watch(cart, () => {
  localStorage.setItem('cart', JSON.stringify(cart.value));
}, {deep: true});

provide('cart', {
  cart,
  openDrawer,
  closeDrawer,
  removeFromCart,
  totalPrice,
  vatPrice,
  addToCart,
  onClickAddPlus,
  addToFavorite
})

provide('items', {
  items
})

provide('favorites', {
  favorites
})

watch(cart, () => {
  [items.value, favorites.value].forEach(list => {
    list.forEach(item => {
      item.isAdded = false;
    });
  });
})

</script>

<template>

  <Drawer v-if="drawerOpen" :total-price="totalPrice"/>

  <div class="w-4/5 mx-auto bg-white mt-14 shadow-2xl">

    <Header :total-price="totalPrice" @open-drawer="openDrawer"/>

    <div class="p-10">

      <RouterView/>

    </div>

  </div>

</template>

<style scoped>

</style>
