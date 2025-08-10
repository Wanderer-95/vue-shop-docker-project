<script setup>

import CartHeader from "@/components/CartHeader.vue";
import CartListItem from "@/components/CartListItem.vue";
import CartFooter from "@/components/CartFooter.vue";
import InfoBlock from "@/components/InfoBlock.vue";
import axios from "axios";
import {inject, ref} from "vue";

const { cart } = inject('cart');
const order = ref(null);

const props = defineProps({
  totalPrice: Number,
});

const isLoading = ref(false);

const createOrder = async () => {
  try {
    isLoading.value = true;
    const data = await axios.post('https://4b3ada4e01d715e0.mokky.dev/orders', {
      items: cart.value,
      totalPrice: props.totalPrice,
    });
    isLoading.value = false;
    cart.value = [];
    order.value = data.data;
  } catch (err) {
    console.log(err);
  } finally {
    isLoading.value = false;
  }
}

</script>

<template>

  <div class="fixed top-0 left-0 opacity-70 bg-black w-full h-full z-1"></div>
  <div class="fixed top-0 right-0 bg-white w-96 h-full z-2 p-8 flex flex-col">

    <CartHeader/>

    <div v-if="!totalPrice" class="flex flex-1 items-center">
      <InfoBlock v-if="!totalPrice && !order" image-url="/package-icon.png" title="Корзина пустая"
                 description="Добавьте хотя бы одну пару кроссовок, чтобы сделать заказ."/>

      <InfoBlock v-if="order" image-url="/order-success-icon.png" title="Заказ оформлен!"
                 :description="`Ваш заказ ${order.id} скоро будет передан курьерской доставке`"/>
    </div>

    <div v-else class="flex flex-col flex-1 justify-end">
      <CartListItem/>

      <CartFooter @create-order="createOrder" :is-loading="isLoading"/>
    </div>
  </div>

</template>

<style scoped>

</style>
