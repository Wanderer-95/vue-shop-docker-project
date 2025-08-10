<script setup>

import CardList from "@/components/CardList.vue";
import {inject, onMounted, reactive, watch} from "vue";
import axios from "axios";

const { cart, onClickAddPlus, addToFavorite } = inject('cart');
const { items } = inject('items');

const filters = reactive({
  sortBy: 'title',
  querySearch: ''
})

const fetchFavorites = async () => {
  try {
    const {data: favorites} = await axios.get('https://948e752195939d18.mokky.dev/favorites');
    items.value = items.value.map(item => {
      const favorite = favorites.find(favorite => favorite.item_id === item.id);

      if (!favorite) {
        return item;
      }

      return {
        ...item,
        isFavorite: true,
        favoriteId: favorite.id
      }
    })
  } catch (err) {
    console.log(err)
  }
}

const onChangeSelect = event => {
  filters.sortBy = event.target.value;
}

const onChangeSearchInput = event => {
  filters.querySearch = event.target.value;
}

const fetchItems = async () => {

  try {
    const params = {
      sortBy: filters.sortBy
    };

    if (filters.querySearch) {
      params.title = `*${filters.querySearch}*`;
    }

    const {data} = await axios.get('https://6307433a9ed176df.mokky.dev/items', {params})
    items.value = data.map(item => {
      return {
        ...item,
        isFavorite: false,
        isAdded: false,
        favoriteId: null,
      }
    });
    items.value = items.value.map((item) => {
      return {
        ...item,
        isAdded: cart.value.some(cartItem => cartItem.id === item.id),
      }
    });
  } catch (err) {
    console.log(err)
  }
}

watch(filters, fetchItems);

onMounted(async () => {

  const localCart = localStorage.getItem('cart');
  cart.value = localCart ? JSON.parse(localCart) : [];

  await fetchItems();
  await fetchFavorites();
})

</script>

<template>

  <div class="flex justify-between items-center">

    <h2 class="text-3xl font-bold mb-8">Все кроссовки</h2>

    <div class="flex items-center gap-4">
      <select @change="onChangeSelect"
              class="border border-slate-300 p-2 rounded-xl focus:border-gray-500 outline-none">

        <option value="title">По названию</option>
        <option value="price">По цене (дешевые)</option>
        <option value="-price">По цене (дорогие)</option>

      </select>

      <div class="relative">
        <img class="absolute left-4 top-3" src="/search.svg" alt="Icon search">
        <input
          @change="onChangeSearchInput"
          class="border border-slate-300 pl-11 py-2 pr-4 rounded-xl outline-none focus:border-gray-500"
          type="text" placeholder="Поиск">
      </div>

    </div>

  </div>

  <CardList :items="items" @addToFavorite="addToFavorite" @addToCart="onClickAddPlus"/>

</template>

<style scoped>

</style>
