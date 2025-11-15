<script setup lang="ts">
import { reactive, ref } from "vue";
import useVuelidate from "@vuelidate/core";
import {email, helpers, maxLength, minLength, required} from "@vuelidate/validators";
import { useCartStore } from "@/stores/cart";
import { isCreditCard, isMobilePhone } from "@/validators";
import CheckoutFieldError from "@/components/CheckoutFieldError.vue";
import {useRouter} from "vue-router";
import type {OrderDetails, ServerErrorResponse} from "@/types";
import { useOrderDetailsStore } from "@/stores/orderDetails";
import { useCategoryStore } from "@/stores/category";
const categoryStore = useCategoryStore();


const router = useRouter();
const cartStore = useCartStore();
const cart = cartStore.cart;
const defaultServerErrorMessage = "An unexpected error occurred, please try again."
const serverErrorMessage = ref(defaultServerErrorMessage);
const orderDetailsStore = useOrderDetailsStore();

const months: string[] = [
  "January",
  "February",
  "March",
  "April",
  "May",
  "June",
  "July",
  "August",
  "September",
  "October",
  "November",
  "December",
];


const form = reactive({
  name: "",
  address: "",
  phone: "",
  email: "",
  ccNumber: "",
  ccExpiryMonth: new Date().getMonth() + 1,
  ccExpiryYear: new Date().getFullYear(),
  checkoutStatus: "",
});

const rules = {
  name: {
    required: helpers.withMessage("Please provide a name.", required),
    minLength: helpers.withMessage(
      "Name must have at least 4 letters.",
      minLength(4)
    ),
    maxLength: helpers.withMessage(
      "Name can have at most 45 letters.",
      maxLength(45)
    ),
  },

  //   TODO: Add more validations for these and other fields that need more validation.

  address: {
    required: helpers.withMessage("Please provide an address.", required),
    minLength: helpers.withMessage(
        "Address must have at least 4 letters.",
        minLength(4)
    ),maxLength: helpers.withMessage(
        "Address can have at most 45 letters.",
        maxLength(45)
    ),
  },

  phone: {
    required: helpers.withMessage("Please provide a phone number.", required),
    isMobilePhone: helpers.withMessage("Please provide a valid phone number.", isMobilePhone),
  },

  email: {
    required: helpers.withMessage("Please provide an email.", required),
    email: helpers.withMessage("Invalid email format.", email),
  },

  ccNumber: {
    required: helpers.withMessage("Please provide a credit card number.", required),
    ccNumber: helpers.withMessage(
        "Please provide a valid credit card number.", isCreditCard),
  },

  ccExpiryMonth: {
    required: helpers.withMessage("Please provide card expiry month", required),
  },

  ccExpiryYear: {
    required: helpers.withMessage("Please provide card expiry year", required),
  }

};
const v$ = useVuelidate(rules, form);

async function submitOrder() {
  console.log("Submit order");
  const isFormCorrect = await v$.value.$validate();
  if (!isFormCorrect) {
    form.checkoutStatus = "ERROR";
  } else {
    try {
      form.checkoutStatus = "PENDING";
      serverErrorMessage.value = defaultServerErrorMessage;

      const placeOrderResponse: OrderDetails | ServerErrorResponse =
          await cartStore
              .placeOrder({
                name: form.name,
                address: form.address,
                phone: form.phone,
                email: form.email,
                ccNumber: form.ccNumber,
                ccExpiryMonth: form.ccExpiryMonth,
                ccExpiryYear: form.ccExpiryYear,
              })

      if ("error" in placeOrderResponse) {
        form.checkoutStatus = "SERVER_ERROR";
        serverErrorMessage.value = placeOrderResponse.message
        console.log("Error placing order", placeOrderResponse);
      } else {
        form.checkoutStatus = "OK";
        orderDetailsStore.setOrderDetails(placeOrderResponse as OrderDetails);
        await router.push({name: "confirmation-view"});
      }

    } catch (e) {
      form.checkoutStatus = "SERVER_ERROR";
      serverErrorMessage.value = defaultServerErrorMessage;
      console.log("Error placing order", e);
    }
  }
}

/* NOTE: For example yearFrom(0) == <current_year> */
function yearFrom(index: number) {
  return new Date().getFullYear() + index;
}
</script>

<style scoped>
/* TODO: Adapt these styles to your page */
.checkout-page {
  background: rgba(105, 100, 100, 0.1);
  color: #333333;
}
.checkout-page-body {
  display: flex;
  padding: 1em;
}

form {
  display: flex;
  flex-direction: column;
}

form > div {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 0.5em;
}

form > div > input,
form > div > select {
  margin-left: 0.5em;
  border: solid;
  border-color: #666666;
  border-radius: 4px;
  border-width: thin;
}

form > .error {
  color: red;
  text-align: right;
}

.checkoutStatusBox {
  margin: 1em;
  padding: 1em;
  text-align: center;
}

.complete-purchase {
  padding: 0.5em;
}

.input-container {
  display: flex;
  justify-content: space-between;
  flex-direction: column;
}

.error {
  font-style: italic; /* Italic font style */
  color: red; /* Red text color */
  font-size: 14px; /* Smaller font size (adjust as needed) */
  text-align: right; /* Align text to the right (end of the input box) */

}
</style>

<template>
  <div class="checkout-page">
    <!-- TODO: Add an HTML section to display when checking out with an empty cart -->
    <section class="checkout-page-body" v-if="cart.empty">
      <section style="display:flex; justify-content:space-around; flex-direction: column">
        <router-link  :to="{
          name: 'category-view',
          params: {
            name: categoryStore.categoryName,
          },
        }">
          <button class="button cta-button" style="background-color: var(--secondary-button-color);">Continue shopping</button>
        </router-link>
      <h4>Please add books to card to continue checkout.</h4>
    </section>
    </section>
    <section class="checkout-page-body" v-if="!cart.empty">
      <form @submit.prevent="submitOrder">
        <div>
          <label for="name">Name</label>
          <div class="input-container">
          <input
            type="text"
            size="20"
            id="name"
            name="name"
            v-model.lazy="v$.name.$model"
          />
        <CheckoutFieldError :field-name="v$.name" />
          </div>
        </div>

        <!-- TODO: Add address input and validation messages -->
        <div>
          <label for="address">Address</label>
          <div class="input-container">
          <input
              type="text"
              size="20"
              id="address"
              name="address"
              v-model.lazy="v$.address.$model"
          />
        <CheckoutFieldError :field-name="v$.address" />
        </div>
        </div>

        <div>
          <label for="phone">Phone</label>
          <div class="input-container">
          <input
            class="textField"
            type="text"
            size="20"
            id="phone"
            name="phone"
            v-model.lazy="v$.phone.$model"
          />
        <!-- TODO: Add phone validation message(s) -->
        <CheckoutFieldError :field-name="v$.phone" />
          </div>
        </div>

        <div>
          <label for="email">Email</label>
          <div class="input-container">
          <input type="text" size="20" id="email" name="email" v-model.lazy="v$.email.$model" />
          <CheckoutFieldError :field-name="v$.email" />
        </div>
      </div>

        <!-- TODO: Add email validation message(s) -->

        <div>
          <label for="ccNumber">Credit card</label>
          <div class="input-container">
          <input type="text" size="20" id="ccNumber" name="ccNumber" v-model.lazy="v$.ccNumber.$model" />
            <CheckoutFieldError :field-name="v$.ccNumber" />
        </div>
        </div>
        <!-- TODO: Add credit card validation message(s) -->


        <div>
          <label>Exp Date</label>
          <div class="input-container">
          <select v-model="v$.ccExpiryMonth" id="ccExpiryMonth" name="ccExpiryMonth">
            <option
              v-for="(month, index) in months"
              :key="index"
              :value="index + 1"
            >
              {{ month }} ({{ index + 1 }})
            </option>
          </select>
            <CheckoutFieldError :field-name="v$.ccExpiryMonth" />

            <!-- Done TODO: Complete this select tag for 'ccExpiryYear'. -->
            <select v-model="form.ccExpiryYear">
              <option
                  v-for="index in 16"
                  :key="index"
                  :value="yearFrom(index - 1)"
              >
                {{ yearFrom(index - 1) }}
              </option>
            </select>
            <CheckoutFieldError :field-name="v$.ccExpiryYear" />
        </div>
        </div>
        <!-- Done TODO (style): Use a single label for both month and date and put the on the same line. -->
        <!-- Done TODO (style): For example: Exp Date {Month} {Year}, with space between month/year selectors. -->
        <section style="margin-top: 20px">
        Subtotal: ${{ (cart.subtotal / 100).toFixed(2)}}
        </section>
        <section style="margin-top: 10px">Shipping: ${{ (cart.surcharge / 100).toFixed(2)}}</section>
        <section style="margin-top: 10px; margin-bottom: 20px">
          Total payable: <b>${{ (cart.subtotal / 100 + cart.surcharge / 100).toFixed(2) }}</b>
        </section>
        <div>
        <input
          type="submit"
          name="submit"
          class="button complete-purchase"
          :disabled="form.checkoutStatus === 'PENDING'"
          value="Complete Purchase"
        />
        </div>
        <!-- TODO (style): The submit button should not take up the entire width of the form. -->
        <!-- TODO (style): The submit button should be styled consistent with your own site. -->
      </form>
      <!-- TODO (style): Fix error message placement so they nearer to the correct fields. -->
      <!-- TODO (style): HINT: Use another <div> and label, input, and error, and use flexbox to style. -->

      <!-- Done TODO: Display the cart total, subtotal and surcharge. -->
      <section v-show="form.checkoutStatus !== ''" class="checkoutStatusBox">
        <div v-if="form.checkoutStatus === 'ERROR'" style="color: red">
          Error: Please fix the problems shown and try again.
        </div>

        <div v-else-if="form.checkoutStatus === 'PENDING'">Processing...</div>

        <div v-else-if="form.checkoutStatus === 'OK'">Order placed...</div>

        <div v-else>An unexpected error occurred, please try again.</div>
      </section>
    </section>
  </div>
</template>
