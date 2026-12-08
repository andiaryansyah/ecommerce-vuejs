<template>
  <div class="min-h-screen flex flex-col bg-white">
    <Navbar
      :isLoggedIn="authStore.isAuthenticated"
      :user="authStore.user"
      @search="handleSearch"
      @cart="showCartDrawer = true"
      @logout="handleLogout"
    />

    <Cart
      :showCartDrawer="showCartDrawer"
      @closeCart="showCartDrawer = false"
    />

    <main class="flex-1">
      <RouterView />
    </main>
    <Footer />
  </div>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";
import Navbar from "@/components/shared/Navbar.vue";
import Footer from "@/components/shared/Footer.vue";
import Cart from "@/components/shared/Cart.vue";
import { useAuthStore } from "@/stores/auth";

const router = useRouter();
const authStore = useAuthStore();

const showCartDrawer = ref(false);

const handleSearch = (query) => {
  if (!query) return;
  router.push({ path: "/products-list", query: { q: query } });
};

const handleLogout = async () => {
  await authStore.logout();
  showCartDrawer.value = false;
  router.push("/login");
};
</script>
