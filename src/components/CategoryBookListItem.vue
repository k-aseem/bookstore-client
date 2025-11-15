<script setup lang="ts">
import { defineProps } from "vue";
import type { BookItem } from "@/types";
import { useCartStore } from "@/stores/cart";
const cartStore = useCartStore();
const props = defineProps<{
  book: BookItem;
}>();

const bookImagePrefix = `${import.meta.env.BASE_URL}/book-images/`;
const bookImageFileName = function (book: BookItem): string {
  let name = book.title.toLowerCase();
  name = name.replace(/ /g, "-");
  name = name.replace(/'/g, "");
  return `${name}.gif`;
};
</script>
<style scoped>
#book-boxes {
  display: flex;
  flex-wrap: wrap;
  padding: 1em;
  gap: 1em;
}

.book-box {
  display: flex;
  flex-direction: row;
  max-width: calc(210px + 3em);
  /*
  justify-content: space-between;
  */
  background-color: var(--card-background-color);
  padding: 1em;
  gap: 0.25em;
  color: white;
}

.book-box-details {
  display: flex;
  flex-direction: column;
}

.book-image {
  position: relative;
  height: 200px;
  width: auto;
}

.book-title {
  font-size: 1.2em;
  /*
  font-weight: bold;
  */
}

.book-author {
  font-style: italic;
  padding-top: 5%;
}

.book-price {
  color: #393441;
  padding-top: 15%;
  padding-bottom: 5%;
}

.button-read-now {
  position: absolute;
  top: 60%; /* Adjust according to where you want the button */
  right: 10%; /* Adjust according to where you want the button */
  /*
  background-color: var(--primary-color);
   */
  background-color: teal;
  border-radius: 10px;
  width: 120px;
  color: white;
  max-width: 89px;
  max-height: 35px;
  font-size: 12px;
  padding: 5px;
  text-align: center;
  border: none;
  cursor: pointer;
  box-shadow: 0px 16px 15px rgba(0, 0, 0, 0.4);
  transition: all 0.3s ease 0s;
  }

.button-add-to-cart {
  display: inline-block;
  background: var(--primary-color);
  color: white;
  padding: 0.5em 1em 0.2em;
  text-decoration: none;
  cursor: pointer;
  border: none;
  border-radius: 8px;
  margin-bottom: 10px;
  margin-left: 5px;
  margin-right: 5px;
  box-shadow: 2px 2px 4px rgba(0, 0, 0, 0.4);
}
</style>

<template>
  <li class="book-box">
    <div class="book-image">
      <img
        :src="`${bookImagePrefix}${bookImageFileName(props.book)}`"
        :alt="book.title"
        width="200"
        height="auto"
      />
      <div v-if="props.book.isPublic">
        <button class="button-read-now">Read Now</button>
      </div>
    </div>
      <div class="book-box-details">
      <div class="book-title">{{ book.title }}</div>
      <div class="book-author">{{ book.author }}</div>
      <div class="book-price">${{ (book.price / 100).toFixed(2) }}</div>
      <button class="button-add-to-cart" @click="cartStore.addToCart(props.book)">Add to Cart</button>
      </div>
  </li>
</template>
