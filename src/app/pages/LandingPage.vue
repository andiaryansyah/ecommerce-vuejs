<template>
  <div>
    <Hero />
    <Products :products="featuredProducts" :loading="isLoadingFeatured" />
    <Categories />
    <Offers />
    <About />
    <Contact />
    <!-- <Footer /> -->
  </div>
  <Cart
    :cartItems="cartItems"
    :showCartDrawer="showCartDrawer"
    @closeCart="showCartDrawer = false"
  />
</template>

<script setup>
import { ref, onMounted, watch, nextTick } from "vue";
import { useRouter, useRoute } from "vue-router";
import { useAuthStore } from "@/stores/auth";
import { useWishlistStore } from "@/stores/wishlist.js";
import { cartByUser } from "@/api/cart.js";
import { getProducts } from "@/api/products.js";

import Hero from "@/components/landingpage/Hero.vue";
import Products from "@/components/landingpage/Products.vue";
import Categories from "@/components/landingpage/Categories.vue";
import Offers from "@/components/landingpage/Offers.vue";
import About from "@/components/landingpage/About.vue";
import Contact from "@/components/landingpage/Contact.vue";
import Cart from "@/components/shared/Cart.vue";

const router = useRouter();
const route = useRoute();

const auth = useAuthStore();
const wishlistStore = useWishlistStore();

const cartItems = ref([]);
const showCartDrawer = ref(false);
const featuredProducts = ref([]);
const isLoadingFeatured = ref(true);

const fetchCart = async () => {
  if (!auth.token) {
    cartItems.value = [];
    return;
  }
  try {
    const result = await cartByUser.getAll();
    cartItems.value = result.items || [];
  } catch {
    cartItems.value = [];
  }
};

const fetchFeaturedProducts = async () => {
  isLoadingFeatured.value = true;
  try {
    const res = await getProducts();
    const raw = Array.isArray(res) ? res : res.data || [];
    featuredProducts.value = raw.slice(0, 8).map((p) => ({
      ...p,
      price: Number(p.price),
      image_url: p.image_url || p.image || "/placeholder.png",
      rating: Number(p.rating || 5),
    }));
  } catch (e) {
    console.error(e);
  } finally {
    isLoadingFeatured.value = false;
  }
};

const scrollToHash = async () => {
  if (!route.hash) return;
  await nextTick();
  setTimeout(() => {
    const id = route.hash.replace("#", "");
    const el = document.getElementById(id);
    if (el) {
      const top = el.getBoundingClientRect().top + window.scrollY - 80;
      window.scrollTo({ top, behavior: "smooth" });
    }
  }, 150);
};

onMounted(() => {
  fetchCart();
  wishlistStore.fetch(true);
  fetchFeaturedProducts();
  scrollToHash();
});

watch(
  () => route.hash,
  () => {
    scrollToHash();
  },
);
</script>
