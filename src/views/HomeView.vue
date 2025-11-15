<script setup lang="ts">
import TheHomeCategoryList from "@/components/TheHomeCategoryList.vue";
</script>

<style scoped>
.home-page {
  display: flex;
  flex-direction: column;
}

.welcome-text {
  width: 100%;
  font-size: 1.5em;
  text-align: center;
}

.cta-button:hover {
  transform: scale(1.1);
  transition: transform 0.3s ease-in-out;
}

.category-image-items {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  gap: 1em;
  align-items: center;
}

.category-image-items a {
  text-align: center;
  cursor: pointer;
}

.category-image-items div {
  padding: 0.5em 0;
  background: rgba(0, 0, 0, 0.5); /* last # is percent opacity */
  color: white;
  transform: translateY(-2.25em);
  margin-bottom: -2em;
}
</style>
<template>
  <div class="home-page">
    <section class="welcome-text flow-content container" style="align-self: center;">
      <h3 style="padding-bottom: 1rem">Welcome to the Book Hub</h3>
      <router-link :to="'/category/New Releases'">
        <button class="button cta-button" style="background-color: #734EA1;">Buy Books</button>
      </router-link>
      <p style="font-size: x-large;">
        Check out these 2023 Best Sellers:
      </p>
    </section>
    <section class="category-images container" style="align-self: center;">
      <div class="category-image-items" style="align-items: center;">
        <a>
          <img
              src="/book-images/the-silent-patient.gif"
              alt="The Silent Patient"
              width="auto"
              height="200px"
          />
        </a>
        <a>
          <img
              src="/book-images/trust.gif"
              alt="Trust"
              width="auto"
              height="220px"
          />
        </a>
        <a>
          <img
              src="/book-images/remarkably-bright-creatures.gif"
              alt="Remarkably Bright Creatures"
              width="auto"
              height="220px"
          />
        </a>
      </div>
    </section>
  </div>
</template>
