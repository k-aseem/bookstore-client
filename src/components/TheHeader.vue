<script setup lang="ts">
import TheHeaderDropdown from "@/components/TheHeaderDropdown.vue";
import { useCartStore} from "@/stores/cart";
const cartStore = useCartStore();
</script>

<style scoped>
header {
  background: var(--secondary-background-color);
  display: flex;
  padding: 1em;
  gap: 1em;
  justify-content: space-between;
}

.text-logo {
  font-family: var(--title-font-family);
  font-size: xx-large;
  color: black;
}

.search-bar {
  padding: 0.5em;
  margin-left: -2%;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.search-icon {
  margin-left: 0.1em;
  padding: 0.1em;
}

@media (max-width: 600px) {
  header {
    flex-direction: column;
  }
}

#leftHeader { width: 150px; }

#centerHeader {
  display: flex;
  flex-direction: row;
  font-size: 16px;
}

#rightHeader {
  width: 150px;
}

#rightHeader-top {
  display: flex;
  flex-direction: row;
  position: relative;
}

.cart-count {
  position: absolute;
  top: 0;
  right: 0;
  background-color: firebrick;
  color: white;
  padding: 2px 5px;
  border-radius: 50%; /* makes it a circle */
  font-size: small;
  transform: translate(-110%, -50%); /* this helps to position it right on the top right edge of the cart icon */
}

</style>

<template>
  <header class="container">
    <section id="leftHeader" class="bookstore-logo">
      <router-link to="/">
        <img
          src="/site-images/bookstore-logo.png"
          alt="The Book Hub Logo"
          width="120"
          height="auto"
        />
      </router-link>
    </section>
    <section class="title-and-search-bar">
      <h1>
        <router-link to="/" class="text-logo" style="text-decoration:none"> The Book Hub </router-link>
      </h1>
      <section id="centerHeader">
        <div class="container-row" >
          <div>
            <form action="category.html">
              <input type="text" class="search-bar" placeholder="Search for books"/><br />
              <!--
              <input type="submit" class="button search-button" value="Search" />
              -->
            </form>
          </div>
          <div>
            <a href="#">
        <img
            src="/utility-icon/search-icon.png"
            alt="search icon"
            width=30
            height="auto"
            class="search-icon"
        />
            </a>
        </div>
      </div>
      </section>
    </section>
    <section id="rightHeader" class="header-dropdown-and-cart">
      <div id="rightHeader-top">
        <img
            src="/utility-icon/user-icon.svg"
            alt="user icon"
            width="15"
            height="auto"
        />
        <p style="padding-left: 3%; padding-right: 12%;">Aseem</p>
        <router-link to="/cart">
          <img
              src="/utility-icon/shopping-cart.svg"
              alt="shopping cart icon"
              width="35"
              height="auto"
              style="position: relative;"
          />
          <div class="cart-count">{{ cartStore.count }}</div> <!-- this can be dynamically rendered based on your data -->
        </router-link>

      </div>
      <the-header-dropdown></the-header-dropdown>
    </section>
  </header>
</template>
