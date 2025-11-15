<script setup lang="ts">
import CartTable from "@/components/CartTable.vue";
import { useCartStore } from "@/stores/cart";
import {computed} from "vue";
import { useCategoryStore } from "@/stores/category";
const categoryStore = useCategoryStore();
const cartStore = useCartStore();
const cart = computed(() => {
  return cartStore.cart;
});
const clearCart = function () {
  cartStore.clearCart();
};
</script>
<style scoped>
h1 {
  margin: 1em auto;
  text-align: center;
}

#cart-description {
  margin-top: 0.5em;
  margin-bottom: 0.5em;
  display: flex;
  flex-direction: column;
  align-items: center;
}

#cart-totals {
  text-align: center;
  padding: 0.5em;
  margin-bottom: 0.5em;
}

#cart-actions {
  margin: 1.125em;
  display: flex;
  justify-content: space-around;
}
</style>

<template>
  <section id="cart-actions">
  <router-link  :to="{
          name: 'category-view',
          params: {
            name: categoryStore.categoryName,
          },
        }">
    <button class="button cta-button" style="background-color: var(--secondary-button-color);" >Continue shopping</button>
  </router-link>

  <router-link :to="'/checkout'" v-if="!cart.empty">
    <button class="button cta-button" style="background-color: #734EA1; font-size: larger">Proceed to checkout</button>
  </router-link>
  </section>
  <h1>Shopping Cart</h1>

  <div id="cart-description">
    <ul>
      <li>
        <template v-if="cartStore.count > 1">
          Your shopping cart has
          {{ cartStore.count }} books.
        </template>
        <template v-else-if="cartStore.count === 1">
          Your shopping cart has
          {{ cartStore.count }} book.
        </template>
        <template v-else>Your shopping cart is empty.</template>
      </li>
    </ul>
  </div>
  <ul id="cart-totals" v-if="!cart.empty">
    <li>
      Cart subtotal: <b>${{ (cart.subtotal / 100).toFixed(2)}}</b>
    </li>
  </ul>
  <section v-if="!cart.empty">
    <div style="margin-left: 20%">
    <button
        class="button" style="background-color: var(--secondary-button-color); font-size: small"
        v-if="!cart.empty"
        @click.stop.prevent="cartStore.clearCart()"
    >
      Clear cart
    </button>
    </div>
    <cart-table></cart-table>
  </section>
</template>