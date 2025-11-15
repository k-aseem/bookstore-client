<script setup lang="ts">
import { useCartStore } from "@/stores/cart";
import { asDollarsAndCents } from "@/utils";
import { useOrderDetailsStore } from "@/stores/orderDetails";
import type { BookItem, OrderDetails } from "@/types";

const orderDetailsStore = useOrderDetailsStore();
const orderDetails: OrderDetails = orderDetailsStore.orderDetails;
const cartStore = useCartStore();
const cart = cartStore.cart

function bookImageUrl(imageFileName: string) {
  return '/AseemBookstoreTransact/book-images/'+imageFileName;
}
const bookImageFileName = function (book: BookItem): string {
  let name = book.title.toLowerCase();
  name = name.replace(/ /g, "-");
  name = name.replace(/'/g, "");
  console.log(`${name}.gif`);
  return `${name}.gif`;
};


</script>



<style scoped>
p{
  line-height: 1.5;
  padding-right: 1em;
  text-align: right;
}

.cart-table {
  display: grid;
  grid-template-columns: max-content minmax(10em,20em) 5rem repeat(2,9rem);
  row-gap: 1em;
  margin: 0 auto;
  background-color: var(--card-background-color);
  text-align: center;
  margin-bottom: 1rem;
  border-radius: 20px;
}

ul {
  display: contents;
}

ul > li {
  display: contents;
}

.table-heading {
  background-color: var(--primary-color);
  color: white;
}

.table-heading > * {
  background-color: var(--primary-color);
  padding: 0.5em;
}

.heading-book {
  grid-column: 1 / 3;

  text-align: left;
  padding-left: 10rem;
}

.heading-price {
  grid-column: 3 / 4;
  text-align: right;
}

.heading-subtotal {
  text-align: right;
  grid-column: -2 / -1;

}

.cart-book-image {
  padding: 0 1em;
  border-radius: 7px;
}

.cart-book-image > * {
  margin-left: auto;
  margin-right: 0;
}


.cart-book-price {
  padding-top: 2.4em;
  text-align: right;
}

.cart-book-quantity {
  display: flex;
  justify-content: center;
  align-items: center;
}

.cart-book-subtotal {
  text-align: right;
  padding-left: 1em;
  padding-right: 1em;
  padding-top:2.4rem;
}

.cart-book-total {
  color: #1b8800;
}


.line-sep {
  display: block;
  height: 2px;
  background-color: var(--primary-color);
  grid-column: 1 / -1;
}

.last-line-sep {
  display: block;
  height: 2px;
  background-color: var(--primary-color);
  grid-column: 1 / -1;
  margin-bottom: 0px;
}

.cart-book-image {
  height: min-content;

  padding: 0px;
  margin-left :2rem;
  height: 100px;
  width: 70px;
  box-shadow: 0px 4px 5px rgba(0, 0, 0, 0.5);
}

.cart-book-title {
  text-align: left;
  padding-top: 2.4em;
  padding-left: 2rem;
}

.quantity{
  padding:0;
  max-width: 1rem;
}




.call-to-action{
  display: inline-block;

  color: white;
  text-decoration: none;
  padding: 0.5em 1em;
  cursor: pointer;
  border-radius: 4px;
  border-style: solid;
  border-color: aliceblue;
  background-color: #2e4fa3
}
.call-to-action:hover{
  background-color: #4c7eb4
}

.secondary-button {
  box-shadow: 0px 4px 5px rgba(0, 0, 0, 0.5);
  border-radius: 1rem;
  border:0;
  background-color: var(--card-background-color);
  padding: 1rem;
  color: var(--default-text-color);
  cursor: pointer;
}

.tertiary-button {
  border-radius: 1rem;
  border:0;
  background-color: rgb(231, 228, 228);
  color: var(--default-text-color);
  cursor: pointer;
  max-height: 1rem;
  text-decoration:solid;
}

.tertiary-button:hover{
  text-decoration: underline;
}

.cart-total {
  display: flex;
  flex-direction: row;
  justify-content: space-evenly;
  margin-bottom: 2rem;
}

img {
  height: 25rem;
  width: 25rem;
  align-self: center;
}

.green{
  color: #1b8800;
  display: inline;
}

.clear-cart{
  grid-column: 1 / -1;
  display: block;
  background-color: white;
  margin-top: -1rem;
  padding: 0px;
  row-gap: 0rem;
  border-radius: 0px 0px 20px 20px;

}


table {
  border: 1px black solid;
  width: fit-content;
  margin-top: 1em;
  margin-bottom: 1em;
}

td {
  display: table-cell;
  padding: 0.5em 0.5em;
  background-color: white;
  vertical-align: middle;
}

tr:nth-child(even) > td {
  background-color: lightgray;
}

td:nth-child(1) {
  text-align: left;
}

td:nth-child(2) {
  text-align: center;
}

td:nth-child(3) {
  text-align: right;
}

.space-maker{
  flex-grow: 2;
}

</style>


<template>
  <div v-if="orderDetails.books" class="cart-table">
    <ul>
      <li class="table-heading">
        <div class="heading-book">Book</div>
        <div class="heading-price">Price</div>
        <div >Quantity</div>
        <div class="heading-subtotal">Amount</div>
      </li>
      <template v-for="(item,index) in orderDetails.lineItems" :key="item.bookId">
        <li>
          <div>
            <img class="cart-book-image" :src="bookImageUrl(bookImageFileName(orderDetails.books[index]))" :alt="orderDetails.books[index].title" />
          </div>
          <div class="cart-book-title">{{ orderDetails.books[index].title }}</div>
          <div class="cart-book-price">
            {{ asDollarsAndCents(orderDetails.books[index].price) }}
          </div>
          <div class="cart-book-quantity">

            <span class="quantity">{{ item.quantity }}</span>&nbsp;
          </div>
          <div class="cart-book-subtotal">{{asDollarsAndCents(orderDetails.books[index].price * item.quantity) }}</div>
        </li>
        <li  v-if="index!= orderDetails.lineItems.length - 1" class="line-sep"></li>
      </template>
      <li class="last-line-sep"></li>
      <li class="clear-cart">
        <p>Delivery Surcharge:&nbsp;
        + {{ asDollarsAndCents(cart.surcharge) }}

        </p>
        <div class="cart-book-total">
        <p>Total: &nbsp;
          {{ asDollarsAndCents(orderDetails.order.amount) }}
        </p>
        </div>
      </li>
    </ul></div>
</template>

