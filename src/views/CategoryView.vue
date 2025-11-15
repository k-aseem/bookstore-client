<script setup lang="ts">
import TheCategoryNav from "@/components/TheCategoryNav.vue";
import { useCategoryStore } from "@/stores/category";
import TheCategoryBookList from "@/components/TheCategoryBookList.vue";
import { useBookStore } from "@/stores/book";
import { useRoute } from "vue-router";
import {watch} from "vue";
import router from "@/router";
const bookStore = useBookStore();
const route = useRoute();
const categoryStore = useCategoryStore();
bookStore.fetchBooks(route.params.name as string);

watch(
    () => route.params.name,
    async (newName) => {
      try {
        await bookStore.fetchBooks(newName as string)
        categoryStore.setSelectedCategoryName(newName as string)
      } catch (e) {
        await router.push('/not-found')
      }
    },
    { immediate: true }
)

</script>

<style scoped></style>
<template>
  <div>
    <the-category-nav></the-category-nav>
    <the-category-book-list></the-category-book-list>
  </div>
</template>
