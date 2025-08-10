<script setup>

defineProps({
  totalPrice: Number,
  openDrawer: Function,
});

const emit = defineEmits(['openDrawer']);

</script>

<template>

  <header class="px-10 py-8 flex justify-between border-b border-slate-200">

    <div class="flex items-center gap-4">
      <RouterLink :to="{ name: 'home' }">
        <img src="/logo.png" alt="Logo" class="w-10">
      </RouterLink>

      <div>
        <h1 class="text-2xl font-bold uppercase">Vue Sneakers</h1>
        <span class="text-slate-400">Магазин лучших кроссовок</span>
      </div>
    </div>

    <ul class="flex items-center gap-8">
      <li @click="() => emit('openDrawer')"
          class="flex text-gray-400 gap-2 cursor-pointer hover:text-gray-700">
        <img src="/cart.svg" alt="Cart">
        <span class="font-bold">{{ totalPrice }} руб.</span>
      </li>

      <li class="text-gray-400 cursor-pointer hover:text-gray-700">
        <RouterLink class="flex gap-2" :to="{ name: 'favorites' }">
          <img src="/heart.svg" alt="Cart">
          Закладки
        </RouterLink>
      </li>

      <li class="text-gray-400 cursor-pointer hover:text-gray-700">
        <RouterLink class="flex gap-2" :to="{ name: 'profile' }">
          <img src="/profile.svg" alt="Cart">
          Профиль
        </RouterLink>
      </li>
    </ul>

  </header>

</template>

<style scoped>

</style>
