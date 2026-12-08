<template>
  <ShopLayout v-if="route.meta.layout === 'shop'" />
  <RouterView v-else />
</template>

<script setup>
import { onMounted, watch } from "vue";
import { useRoute } from "vue-router";
import { useAuthStore } from "@/stores/auth";
import { useCartStore } from "@/stores/cart";
import { useWishlistStore } from "@/stores/wishlist.js";
import ShopLayout from "./app/layouts/ShopLayout.vue";

const route = useRoute();
const auth = useAuthStore();
const cartStore = useCartStore();
const wishlistStore = useWishlistStore();

const loadUserData = () => {
  if (!auth.token) return;
  if (!wishlistStore.hasFetched) wishlistStore.fetch(true);
  if (cartStore.items.length === 0) cartStore.fetch();
};

onMounted(() => {
  loadUserData();
});

watch(
  () => auth.token,
  (token) => {
    if (token) loadUserData();
  },
);
</script>
