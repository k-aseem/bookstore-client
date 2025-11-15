<script setup lang="ts">
</script>
<style>
#not-found{
  display:flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-around;
  text-align: center;
  padding:1rem;
}
</style>
<template>
  <div id="not-found">
  <h3>Can't find your page!</h3>
  <p>Click below to go back to home page.</p>
  <router-link
  :to="{
  name: 'home',
  }">
  <button class="button">Home Page</button>
  </router-link>
  </div>
</template>