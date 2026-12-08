<template>
  <div class="bg-white min-h-screen">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 md:py-12">
      <div class="flex items-end justify-between mb-8 md:mb-10">
        <div>
          <h1 class="text-2xl md:text-3xl font-bold tracking-tight">
            Wishlist
          </h1>
          <p class="text-sm text-gray-500 mt-1">
            {{ wishlistStore.count }} produk disimpan
          </p>
        </div>
        <RouterLink
          to="/products-list"
          class="shrink-0 text-sm font-semibold underline underline-offset-4 hover:text-gray-600"
        >
          Lanjut Belanja
        </RouterLink>
      </div>

      <div
        v-if="wishlistStore.loading && wishlistStore.items.length === 0"
        class="grid grid-cols-2 lg:grid-cols-3 gap-4 md:gap-5"
      >
        <div v-for="n in 6" :key="n" class="animate-pulse" aria-hidden="true">
          <div class="aspect-4/5 bg-gray-200 rounded-xl"></div>
          <div class="pt-3 space-y-2">
            <div class="h-4 bg-gray-200 rounded w-3/4"></div>
            <div class="h-3 bg-gray-200 rounded w-1/2"></div>
            <div class="h-3 bg-gray-200 rounded w-1/4"></div>
            <div class="h-4 bg-gray-200 rounded w-1/3 mt-1"></div>
          </div>
        </div>
      </div>

      <div
        v-else-if="wishlistStore.items.length === 0"
        class="py-24 flex flex-col items-center text-center"
      >
        <div
          class="w-20 h-20 rounded-full bg-gray-100 flex items-center justify-center mb-4"
        >
          <Icon icon="mdi:heart-outline" width="36" class="text-gray-300" />
        </div>
        <h3 class="font-semibold text-[16px]">Wishlist kosong</h3>
        <p class="text-sm text-gray-400 mt-1 max-w-65">
          Simpan produk favoritmu disini untuk dibeli nanti
        </p>
        <RouterLink
          to="/products-list"
          class="mt-6 h-11 px-6 bg-black text-white rounded-full flex items-center justify-center text-sm font-medium hover:bg-gray-800"
        >
          Cari Produk
        </RouterLink>
      </div>

      <div v-else class="grid grid-cols-2 lg:grid-cols-3 gap-4 md:gap-5">
        <div
          v-for="item in wishlistStore.items"
          :key="item.id"
          class="group"
          :class="
            removingIds.has(item.id)
              ? 'opacity-0 scale-95'
              : 'opacity-100 scale-100'
          "
          style="transition: all 0.25s ease"
        >
          <article @click="goToDetail(item)" class="cursor-pointer">
            <div
              class="relative aspect-4/5 bg-[#f5f5f5] rounded-xl overflow-hidden"
            >
              <img
                v-if="item.product?.image_url"
                :src="getImage(item.product.image_url)"
                :alt="item.product?.name"
                loading="lazy"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                @error="$event.target.src = '/placeholder.png'"
              />
              <span
                v-if="Number(item.product?.discount_percent) > 0"
                class="absolute top-3 left-3 bg-red-600 text-white text-[12px] font-bold px-2.5 py-1 rounded-full"
              >
                -{{ item.product.discount_percent }}%
              </span>
              <button
                @click.stop="removeWishlist(item)"
                aria-label="Hapus dari wishlist"
                class="absolute top-3 right-3 w-9 h-9 rounded-full bg-white shadow-md flex items-center justify-center text-red-500 transition active:scale-90 cursor-pointer"
              >
                <Icon icon="mdi:heart" width="18" />
              </button>
            </div>

            <div class="pt-3 space-y-1">
              <h3
                class="font-semibold text-[15px] md:text-base text-black leading-tight line-clamp-1 group-hover:underline"
              >
                {{ item.product?.name || "Product" }}
              </h3>
              <p class="text-[13px] text-gray-500 capitalize line-clamp-1">
                {{ categoryLabel(item.product) }}
              </p>
              <div
                v-if="Number(item.product?.rating) > 0"
                class="flex items-center gap-1"
              >
                <span class="text-yellow-400 text-sm leading-none">★</span>
                <span class="text-[13px] text-gray-600">{{
                  Number(item.product.rating).toFixed(1)
                }}</span>
              </div>
              <div v-else class="h-4.5"></div>
              <p class="text-[15px] md:text-base font-bold text-black pt-0.5">
                {{ formatPrice(item.product?.price) }}
                <span
                  v-if="
                    Number(item.product?.discount_percent) > 0 &&
                    item.product?.original_price
                  "
                  class="text-[13px] font-normal text-gray-400 line-through ml-1.5"
                >
                  {{ formatPrice(item.product.original_price) }}
                </span>
              </p>
            </div>
          </article>

          <div class="flex gap-2 mt-3">
            <button
              @click="addToCart(item)"
              :disabled="addingIds.has(item.id)"
              class="flex-1 h-11 rounded-full bg-black text-white text-sm font-medium hover:bg-gray-800 transition disabled:opacity-50 flex items-center justify-center gap-1.5 cursor-pointer"
            >
              <Icon icon="mdi:cart-outline" width="18" />
              {{ addingIds.has(item.id) ? "Menambah..." : "Keranjang" }}
            </button>
          </div>
          <p
            v-if="cartMessages[item.id]"
            class="text-[13px] text-green-600 font-medium mt-2"
          >
            {{ cartMessages[item.id] }}
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { useRouter } from "vue-router";
import { Icon } from "@iconify/vue";
import { useWishlistStore } from "@/stores/wishlist.js";
import { useCartStore } from "@/stores/cart.js";
import { cartByUser } from "@/api/cart.js";
import { useImage } from "@/composables/useImage.js";

const router = useRouter();
const wishlistStore = useWishlistStore();
const cartStore = useCartStore();
const { getImage } = useImage();

const removingIds = ref(new Set());
const addingIds = ref(new Set());
const cartMessages = ref({});

const categoryLabel = (product) => {
  if (!product) return "";
  const brand = product.brand || "";
  const cat = product.category?.name || "";
  const parent = product.category?.parent?.name || "";
  const catPart = parent && parent !== cat ? `${parent} / ${cat}` : cat;
  return [brand, catPart].filter(Boolean).join(" • ");
};

const formatPrice = (price) => {
  return new Intl.NumberFormat("id-ID", {
    style: "currency",
    currency: "IDR",
    maximumFractionDigits: 0,
  }).format(Number(price || 0));
};

const goToDetail = (item) => {
  const slug = item.product?.slug;
  if (!slug) return;
  router.push(`/products/${slug}`);
};

const removeWishlist = async (item) => {
  removingIds.value.add(item.id);
  try {
    await wishlistStore.removeByItem(item);
  } catch (e) {
    console.error(e);
  } finally {
    removingIds.value.delete(item.id);
  }
};

const addToCart = async (item) => {
  const product = item.product;
  if (!product) return;

  const firstAvailable = (product.variants || []).find(
    (v) => Number(v.stock) > 0,
  );
  if (!firstAvailable) {
    goToDetail(item);
    return;
  }

  addingIds.value.add(item.id);
  try {
    await cartByUser.add(product.id, String(firstAvailable.size), 1);
    await cartStore.fetch();
    cartMessages.value[item.id] = `Masuk cart • Size ${firstAvailable.size}`;
    setTimeout(() => delete cartMessages.value[item.id], 2500);
  } catch (e) {
    console.error(e);
    cartMessages.value[item.id] =
      e?.response?.data?.message || "Gagal menambah ke cart.";
  } finally {
    addingIds.value.delete(item.id);
  }
};

onMounted(() => {
  if (!wishlistStore.hasFetched) wishlistStore.fetch(true);
});
</script>
