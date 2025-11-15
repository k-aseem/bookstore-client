<script setup lang="ts">
import ConfirmationTable from "@/components/ConfirmationTable.vue";
import { asDollarsAndCents, getMonthYear } from "@/utils";
import { useOrderDetailsStore } from "@/stores/orderDetails";
import { computed } from "vue";
import type { BookItem } from "@/types";
import { useCartStore } from "@/stores/cart";
import { useCategoryStore } from "@/stores/category";
const cartStore = useCartStore();
const categoryStore = useCategoryStore();
const cart = cartStore.cart;
const orderDetailsStore = useOrderDetailsStore();
const orderDetails = orderDetailsStore.orderDetails;
;

function bookImageUrl(imageFileName: string) {
  return new URL(`../assets/book-images/${imageFileName}`, import.meta.url).href
}

const orderDate = computed(function () {
  let date = new Date(orderDetails.order.dateCreated);
  return date.toLocaleDateString() +' '+ date.toLocaleTimeString();
});

const ccExpDate = computed(function (): Date {
  return new Date(orderDetails.customer.ccExpDate);
});

const ccExpYear = computed(function (): number {
  return ccExpDate.value.getFullYear();
});
const bookImageFileName = function (book: BookItem): string {
  let name = book.title.toLowerCase();
  name = name.replace(/ /g, "-");
  name = name.replace(/'/g, "");
  return `${name}.gif`;
};

const ccExpMonth = computed(function (): string {
  let month = ccExpDate.value.getMonth() + 1;
  let result = "" + month;
  if (month < 10) {
    result = "0" + month;
  }
  return result;
});
</script>

<style scoped>

p{
  line-height: 1.5;
  padding-right: 1em;
  text-align: right;
}
.button-area {
  display: flex;
  align-content: center;
  justify-content: center;
}

#confirmationView {
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  margin: 1em auto;
  gap: 5rem;
}
.text-details{
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: center;
}

ul {
  text-align: left;
  background-color: var(--card-background-color);
  border-radius: 1rem;
  width: 20rem;
}

ul > li {
  margin: 0.25em;
  text-align: center;
  padding:0.1rem;
}

.space-maker{
  flex-grow: 5;
  display: flex;
  flex-direction: column;
  /*
  flex-basis: 5;
   */
}

h1{
  font-size: 1.5rem;
  text-align: center;
  margin-bottom: 1rem;
  margin-top:1rem;
}

/* .call-to-action {
  box-shadow: 0px 4px 5px rgba(0, 0, 0, 0.5);
  border-radius: 1rem;
  border:0;
  background-color: var(--default-text-color);
  padding: 1rem;
  cursor: pointer;
  margin-top: 1rem;
}
.call-to-action:hover {
  background-color: var(--highlighted-color);
} */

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

#confirmation-invalid{
  display:flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-around;
  text-align: center;
  padding:1rem;
}

.invalid-text{
  font-size: 1.5rem;
}

img {
  height: 20rem;
  width: 20rem;
  align-self: center;
}

</style>

<template>
  <div
      v-if="Object.keys(orderDetails).length == 0 || !orderDetailsStore.hasOrderDetails()"
      id="confirmation-invalid"
  >
    <div>
      <h3>Looks like there are no confirmed orders for now.</h3>
    </div>
    <router-link
        :to="{
        name: 'home',
      }"
    >
      <button class="button">Go to Home Page</button>
    </router-link>
  </div>
  <div v-else id="confirmationView">
    <div></div>
    <div class="text-details">
      <h1> Confirmation Details:</h1>
      <ul>
        <li>Confirmation Number: {{ orderDetails.order.confirmationNumber }}</li>
        <li>Time: {{ orderDate }}</li>
        <li>Total: {{ asDollarsAndCents(orderDetails.order.amount) }}</li>
      </ul>


      <div id="customerInfo" >
        <h1> Customer Details:</h1>
        <ul>
          <li>Name:    {{ orderDetails.customer.customerName }}</li>
          <li>Address:    {{ orderDetails.customer.address }}</li>
          <li>Email:    {{ orderDetails.customer.email }}</li>
          <li>Phone:    {{ orderDetails.customer.phone }}</li>
          <li>Credit Card:    **** **** **** {{
              orderDetails?.customer?.ccNumber.slice(
                  orderDetails?.customer?.ccNumber?.length - 4
              )
            }}</li>
            <li>Expiry: {{ getMonthYear(orderDetails.customer.ccExpDate) }}</li>
        </ul>
      </div>
      <div class="button-area">
        <router-link  :to="{
          name: 'category-view',
          params: {
            name: categoryStore.categoryName,
          },
        }">
          <button class="button cta-button" style="background-color: var(--secondary-button-color);" >Continue shopping</button>
        </router-link>
      </div>
    </div>

    <div class="order-details">
      <h1> Order Details:</h1>
      <confirmation-table class="confirmation-table"> </confirmation-table>
    </div>


  </div>

  <div class="space-maker"></div>


</template>
