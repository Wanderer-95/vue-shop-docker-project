<script setup>

import {computed, inject} from "vue";

const props = defineProps({
  isLoading: Boolean
})

const { totalPrice, vatPrice, cart} = inject('cart');

const emit = defineEmits(['createOrder']);
const cartButtonDisabled = computed(() => props.isLoading || cart.value.length === 0);
console.log(props.isLoading, cart.value.length === 0)
</script>

<template>
  <div class="flex flex-col gap-2 bg-white p-4 shadow-md rounded-t-xl mt-4">
    <div class="flex justify-between items-center gap-2">
      <span class="text-gray-600">Итого:</span>
      <div class="border-b border-slate-300 border-dashed flex-1"></div>
      <span class="text-lg font-semibold text-gray-900">{{ totalPrice }} руб.</span>
    </div>
    <div class="flex justify-between items-center gap-2">
      <span class="text-gray-600">Налог 5%:</span>
      <div class="border-b border-slate-300 border-dashed flex-1"></div>
      <span class="text-lg font-semibold text-gray-900">{{ vatPrice }} руб.</span>
    </div>
    <button
      :disabled="cartButtonDisabled"
      @click="() => emit('createOrder')"
      class="disabled:bg-slate-300 relative cursor-pointer w-full bg-lime-400 hover:bg-lime-600 active:bg-lime-700 text-white text-base font-medium py-3 rounded-full transition-colors duration-300 flex items-center justify-center"
    >
      Оформить заказ
      <span class="absolute text-xl right-7">→</span>
    </button>
  </div>
</template>

<style scoped>

</style>
