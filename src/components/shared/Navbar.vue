<template>
  <header
    class="sticky top-0 z-40 w-full bg-[#0B132B] border-b border-white/10 shadow-[0_10px_40px_rgba(11,19,43,0.35)]"
  >
    <section
      :class="[
        'w-full transition-all duration-300',
        isScrolled ? 'py-2.5' : 'py-3.5',
      ]"
    >
      <div class="max-w-full mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between gap-4">
          <!-- LEFT -->
          <div class="flex items-center gap-3">
            <button
              v-if="isDashboard"
              @click="emit('toggleSidebar')"
              class="w-9 h-9 flex items-center justify-center rounded-xl bg-white/10 hover:bg-white/20 text-white transition"
            >
              <Icon icon="mdi:menu" class="w-5 h-5" />
            </button>
            <button
              v-else
              @click="isMobileMenuOpen = !isMobileMenuOpen"
              class="md:hidden w-9 h-9 flex items-center justify-center rounded-xl bg-white/10 hover:bg-white/20 text-white transition"
            >
              <Icon icon="mdi:menu" class="w-5 h-5" />
            </button>
            <RouterLink
              to="/"
              class="text-xl font-bold tracking-tight text-white"
              v-if="!isDashboard"
            >
              Haven <span class="text-[#C5A880]">Kicks</span>
            </RouterLink>
          </div>

          <!-- CENTER -->
          <nav
            v-if="!isDashboard"
            class="hidden md:flex items-center gap-8 text-sm font-medium"
          >
            <button
              @click="goHome"
              :class="[
                'relative py-1 transition hover:text-white after:absolute after:bottom-0 after:left-0 after:h-0.5 after:bg-[#C5A880] after:transition-all cursor-pointer',
                isHomeActive
                  ? 'text-white font-semibold after:w-full'
                  : 'text-white/60 after:w-0',
              ]"
            >
              Home
            </button>
            <button
              @click="goToProducts"
              :class="[
                'relative py-1 transition hover:text-white after:absolute after:bottom-0 after:left-0 after:h-0.5 after:bg-[#C5A880] after:transition-all cursor-pointer',
                isProductsActive
                  ? 'text-white font-semibold after:w-full'
                  : 'text-white/60 after:w-0',
              ]"
            >
              Products
            </button>
            <button
              @click="goToSection('about')"
              :class="[
                'relative py-1 transition hover:text-white after:absolute after:bottom-0 after:left-0 after:h-0.5 after:bg-[#C5A880] after:transition-all cursor-pointer',
                isAboutActive
                  ? 'text-white font-semibold after:w-full'
                  : 'text-white/60 after:w-0',
              ]"
            >
              About Us
            </button>
            <button
              @click="goToSection('contact')"
              :class="[
                'relative py-1 transition hover:text-white after:absolute after:bottom-0 after:left-0 after:h-0.5 after:bg-[#C5A880] after:transition-all cursor-pointer',
                isContactActive
                  ? 'text-white font-semibold after:w-full'
                  : 'text-white/60 after:w-0',
              ]"
            >
              Contact
            </button>
          </nav>

          <!-- RIGHT -->
          <div class="flex items-center gap-1.5">
            <button
              @click="goToWishlist"
              class="relative w-9 h-9 flex items-center justify-center rounded-full bg-white/10 hover:bg-[#C5A880] hover:text-[#0B132B] text-white transition cursor-pointer"
            >
              <Icon icon="mdi:heart-outline" class="w-5 h-5" />
              <span
                v-if="displayWishlistCount > 0"
                class="absolute -top-1 -right-1 bg-red-700 text-white text-[10px] min-w-4.5 h-4.5 px-1 flex items-center justify-center rounded-full font-bold shadow-sm"
                >{{ displayWishlistCount }}</span
              >
            </button>
            <div>
              <button
                v-if="isLoggedIn"
                @click="emit('cart')"
                class="relative w-9 h-9 flex items-center justify-center rounded-full bg-white/10 hover:bg-[#C5A880] hover:text-[#0B132B] text-white transition cursor-pointer"
              >
                <Icon icon="mdi:cart-outline" class="w-5 h-5" />
                <span
                  v-if="displayCartCount > 0"
                  class="absolute -top-1 -right-1 bg-red-700 text-white text-[10px] min-w-4.5 h-4.5 px-1 flex items-center justify-center rounded-full font-bold shadow-sm"
                  >{{ displayCartCount }}</span
                >
              </button>
              <RouterLink
                v-else
                to="/login"
                class="relative w-9 h-9 flex items-center justify-center rounded-full bg-white/10 hover:bg-[#C5A880] hover:text-[#0B132B] text-white transition"
              >
                <Icon icon="mdi:cart-outline" class="w-5 h-5" />
              </RouterLink>
            </div>
            <div class="w-px h-6 bg-white/15 mx-1 hidden sm:block"></div>
            <div v-if="isLoggedIn" class="relative ml-1" ref="profileRef">
              <button
                @click="showProfile = !showProfile"
                class="flex items-center gap-2.5 pl-1 pr-3 py-1 rounded-full bg-white/10 hover:bg-white/20 transition"
              >
                <img
                  v-if="user?.avatar || user?.photo"
                  :src="getImage(user.avatar || user.photo)"
                  :alt="user?.name"
                  class="w-8 h-8 rounded-full object-cover border border-white/20 shadow-sm"
                />
                <div
                  v-else
                  class="w-8 h-8 rounded-full bg-[#C5A880] text-[#0B132B] flex items-center justify-center font-bold text-xs shadow-sm"
                >
                  {{ user?.name?.charAt(0)?.toUpperCase() || "U" }}
                </div>
                <span
                  class="hidden sm:block text-sm font-medium text-white max-w-25 truncate"
                  >{{ user?.name }}</span
                >
                <Icon
                  icon="mdi:chevron-down"
                  class="w-4 h-4 text-white/50 hidden sm:block"
                  :class="showProfile ? 'rotate-180' : ''"
                />
              </button>
              <div
                v-if="showProfile"
                class="absolute right-0 mt-3 w-64 bg-white rounded-2xl shadow-xl border border-slate-200 p-2 z-50 overflow-hidden animate-in fade-in"
              >
                <div class="px-3 py-3 flex items-center gap-3">
                  <img
                    v-if="user?.avatar || user?.photo"
                    :src="getImage(user.avatar || user.photo)"
                    class="w-10 h-10 rounded-full object-cover"
                  />
                  <div
                    v-else
                    class="w-10 h-10 rounded-full bg-[#0B132B] text-white flex items-center justify-center font-bold"
                  >
                    {{ user?.name?.charAt(0)?.toUpperCase() }}
                  </div>
                  <div class="flex-1 min-w-0">
                    <p class="text-sm font-semibold truncate">
                      {{ user?.name }}
                    </p>
                    <p class="text-xs text-slate-500 truncate">
                      {{ user?.email }}
                    </p>
                  </div>
                </div>
                <div class="h-px bg-slate-100 my-1"></div>
                <RouterLink
                  to="/user/account/profile"
                  @click="showProfile = false"
                  class="flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium hover:bg-slate-100 transition"
                >
                  <Icon
                    icon="mdi:account-outline"
                    class="w-5 h-5 text-slate-500"
                  />
                  My Profile
                </RouterLink>
                <RouterLink
                  to="/user/settings"
                  @click="showProfile = false"
                  class="flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium hover:bg-slate-100 transition"
                >
                  <Icon icon="mdi:cog-outline" class="w-5 h-5 text-slate-500" />
                  Settings
                </RouterLink>
                <div class="h-px bg-slate-100 my-1"></div>
                <button
                  @click="
                    emit('logout');
                    showProfile = false;
                  "
                  class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium text-red-600 hover:bg-red-50 transition"
                >
                  <Icon icon="mdi:logout" class="w-5 h-5" /> Logout
                </button>
              </div>
            </div>
            <div v-else class="flex gap-2 ml-1">
              <RouterLink
                to="/login"
                class="h-9 px-5 flex items-center rounded-full bg-[#C5A880] text-[#0B132B] text-sm font-semibold hover:bg-[#D6BE9E] transition shadow-sm"
                >Login</RouterLink
              >
            </div>
          </div>
        </div>

        <!-- Mobile Menu -->
        <div
          v-if="isMobileMenuOpen && !isDashboard"
          class="md:hidden mt-3 bg-white/5 border border-white/10 rounded-2xl p-2 space-y-1"
        >
          <button
            v-for="link in shopLinks"
            :key="link.label"
            @click="handleMobileLink(link)"
            :class="[
              'w-full text-left block px-4 py-3 rounded-xl text-sm font-medium hover:bg-white/10 hover:text-white',
              isShopLinkActive(link)
                ? 'bg-white/10 text-white font-semibold border-l-2 border-[#C5A880]'
                : 'text-white/80',
            ]"
          >
            {{ link.label }}
          </button>
        </div>
      </div>
    </section>
  </header>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from "vue";
import { RouterLink, useRoute, useRouter } from "vue-router";
import { Icon } from "@iconify/vue";
import { useWishlistStore } from "@/stores/wishlist.js";
import { useCartStore } from "@/stores/cart.js";
import { useImage } from "@/composables/useImage.js";

const props = defineProps({
  isLoggedIn: Boolean,
  user: Object,
  cartCount: { type: Number, default: 0 },
  wishlistCount: { type: Number, default: 0 },
});

const emit = defineEmits([
  "toggleSidebar",
  "search",
  "wishlist",
  "cart",
  "logout",
]);

const isScrolled = ref(false);
const isMobileMenuOpen = ref(false);
const showProfile = ref(false);
const profileRef = ref(null);
const route = useRoute();
const router = useRouter();
const { getImage } = useImage();

// --- HYBRID ACTIVE STATE ---
const isHomeActive = computed(() => route.path === "/" && !route.hash);
const isProductsActive = computed(() => route.path === "/products-list");
const isAboutActive = computed(
  () => route.path === "/" && route.hash === "#about",
);
const isContactActive = computed(
  () => route.path === "/" && route.hash === "#contact",
);

const scrollToSection = (id) => {
  const el = document.getElementById(id);
  if (!el) return;
  const top = el.getBoundingClientRect().top + window.scrollY - 80;
  window.scrollTo({ top, behavior: "smooth" });
};

const goHome = () => {
  isMobileMenuOpen.value = false;
  if (route.path !== "/") {
    router.push({ path: "/" });
  } else {
    router.replace({ path: "/", hash: "" });
    window.scrollTo({ top: 0, behavior: "smooth" });
  }
};

const goToProducts = () => {
  isMobileMenuOpen.value = false;
  if (route.path === "/products-list") {
    window.scrollTo({ top: 0, behavior: "smooth" });
  } else {
    router.push({ path: "/products-list" });
  }
};

const goToSection = (id) => {
  isMobileMenuOpen.value = false;
  if (route.path === "/") {
    router.replace({ path: "/", hash: `#${id}` });
    setTimeout(() => scrollToSection(id), 50);
  } else {
    router.push({ path: "/", hash: `#${id}` });
  }
};

const shopLinks = [
  { label: "Home", type: "route", to: "/" },
  { label: "Products", type: "route", to: "/products-list" },
  { label: "About Us", type: "section", id: "about" },
  { label: "Contact", type: "section", id: "contact" },
];

const isShopLinkActive = (link) => {
  if (link.type === "section") {
    return route.path === "/" && route.hash === `#${link.id}`;
  }
  if (link.to === "/") return isHomeActive.value;
  if (link.to === "/products-list") return isProductsActive.value;
  return false;
};

const handleMobileLink = (link) => {
  if (link.type === "section") {
    goToSection(link.id);
  } else if (link.label === "Home") {
    goHome();
  } else if (link.label === "Products") {
    goToProducts();
  } else {
    isMobileMenuOpen.value = false;
    router.push(link.to);
  }
};

const wishlistStore = useWishlistStore();
const cartStore = useCartStore();

const displayWishlistCount = computed(() => wishlistStore.count);
const displayCartCount = computed(() => cartStore.count);

const goToWishlist = () => {
  isMobileMenuOpen.value = false;
  if (!props.isLoggedIn) return router.push("/login");
  router.push("/user/shopping/wishlist");
};

const isDashboard = computed(
  () => route.path.startsWith("/admin") || route.path.startsWith("/user"),
);

const handleScroll = () => {
  isScrolled.value = window.scrollY > 10;
};
const handleClickOutside = (e) => {
  if (profileRef.value && !profileRef.value.contains(e.target))
    showProfile.value = false;
};

const loadCounts = () => {
  if (!props.isLoggedIn) return;
  if (!wishlistStore.hasFetched) wishlistStore.fetch(true);
  if (cartStore.items.length === 0) cartStore.fetch();
};

onMounted(() => {
  window.addEventListener("scroll", handleScroll);
  document.addEventListener("click", handleClickOutside);
  loadCounts();
});

watch(
  () => props.isLoggedIn,
  (loggedIn) => {
    if (loggedIn) loadCounts();
  },
);

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
  document.removeEventListener("click", handleClickOutside);
});
</script>
