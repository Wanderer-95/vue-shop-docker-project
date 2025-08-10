<script setup>

const emit = defineEmits(['onClickRemove']);

defineProps({
  id: Number,
  imageUrl: String,
  title: String,
  price: Number,
});

</script>

<template>

  <div class="flex items-center border border-slate-200 p-4 rounded-xl gap-2">

    <img :src="imageUrl" alt="Sneaker" class="w-16 h-16">

    <div class="flex flex-1 flex-col gap-2">

      <p>{{ title }}</p>

      <div class="flex items-center justify-between">
        <span class="font-bold">{{ price }} руб.</span>
        <button @click="emit('onClickRemove')" class="transition opacity-40 hover:opacity-100 cursor-pointer">
          <img src="/close.svg" alt="Close">
        </button>
      </div>

    </div>

  </div>

</template>

<style scoped>

</style>
