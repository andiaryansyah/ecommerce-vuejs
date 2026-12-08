<template>
  <div class="max-w-7xl mx-auto px-4 py-8">
    <div v-if="loading" class="animate-pulse">
      <div class="h-4 bg-gray-200 rounded w-1/3 mb-8"></div>
      <div class="flex flex-col md:flex-row gap-10">
        <div class="md:w-1/2">
          <div class="w-full aspect-square bg-gray-200 rounded-[15px]"></div>
          <div class="flex gap-2.5 mt-4">
            <div
              v-for="i in 3"
              :key="i"
              class="w-20 h-20 bg-gray-200 rounded-lg"
            ></div>
          </div>
        </div>
        <div class="md:w-1/2 space-y-4">
          <div class="h-8 bg-gray-200 rounded w-3/4"></div>
          <div class="h-4 bg-gray-200 rounded w-1/4"></div>
          <div class="h-20 bg-gray-200 rounded"></div>
          <div class="h-8 bg-gray-200 rounded w-1/3"></div>
          <div class="h-10 bg-gray-200 rounded w-1/2"></div>
        </div>
      </div>
    </div>

    <!-- Not Found -->
    <div v-else-if="!product" class="text-center py-20">
      <p class="text-lg font-semibold">Produk tidak ditemukan</p>
      <RouterLink to="/products-list" class="text-blue-600 underline">
        Kembali ke Product List
      </RouterLink>
    </div>

    <div v-else>
      <nav class="text-sm text-gray-600 mb-8">
        <RouterLink to="/" class="hover:underline">Home</RouterLink> >
        <RouterLink to="/products-list" class="hover:underline"
          >Product List</RouterLink
        >
        >
        <span class="font-medium text-gray-800">{{ product.name }}</span>
      </nav>

      <div class="flex flex-col md:flex-row gap-10">
        <div class="flex flex-col items-center gap-4 md:w-1/2">
          <div
            class="relative w-full aspect-square bg-[#ebebeb] rounded-[15px] overflow-hidden"
          >
            <img
              :src="activeImage"
              :alt="product.name"
              class="w-full h-full object-cover"
              @error="$event.target.src = '/placeholder.png'"
            />
            <button
              @click="toggleWishlist"
              :aria-label="
                isWishlisted ? 'Hapus dari wishlist' : 'Tambah ke wishlist'
              "
              :class="[
                'absolute top-4 right-4 w-11 h-11 rounded-full bg-white shadow-md flex items-center justify-center transition active:scale-90 cursor-pointer',
                isWishlisted
                  ? 'text-red-500'
                  : 'text-gray-700 hover:text-red-500',
              ]"
            >
              <Icon
                :icon="isWishlisted ? 'mdi:heart' : 'mdi:heart-outline'"
                width="22"
              />
            </button>
          </div>
          <div v-if="allImages.length > 1" class="flex gap-2.5">
            <img
              v-for="(img, i) in allImages"
              :key="i"
              :src="img"
              @click="activeIndex = i"
              :class="[
                'w-20 h-20 rounded-lg object-cover cursor-pointer border-2',
                i === activeIndex
                  ? 'border-black'
                  : 'border-transparent opacity-70',
              ]"
              @error="$event.target.src = '/placeholder.png'"
            />
          </div>
          <p
            v-if="wishlistMessage"
            class="text-sm text-gray-600 font-medium -mt-2"
          >
            {{ wishlistMessage }}
          </p>
        </div>

        <!-- Info -->
        <div class="md:w-1/2">
          <h1 class="text-2xl md:text-3xl font-bold">{{ product.name }}</h1>
          <p class="text-gray-500 capitalize mt-1">
            {{ product.brand }} • {{ product.category?.name }}
          </p>

          <div
            v-if="Number(product.rating) > 0"
            class="flex items-center gap-1 mt-2"
          >
            <span class="text-yellow-400">★</span>
            <span class="text-gray-500">{{
              Number(product.rating).toFixed(1)
            }}</span>
          </div>

          <p class="mt-4 text-gray-700 leading-relaxed">
            {{ product.description }}
          </p>

          <div class="mt-6 text-3xl">
            <div class="font-bold">{{ formatPrice(discountedPrice) }}</div>
            <div>
              <span
                v-if="discountPercent > 0"
                class="text-gray-400 line-through text-xl ml-2"
              >
                {{ formatPrice(product.original_price || product.price) }}
              </span>
              <span
                v-if="discountPercent > 0"
                class="ml-2 text-sm bg-red-100 text-red-600 px-2 py-1 rounded"
              >
                {{ discountPercent }}% OFF
              </span>
            </div>
          </div>

          <!-- Size -->
          <div class="mt-6">
            <h3 class="font-semibold mb-2">
              Size
              <span
                v-if="selectedVariant"
                class="text-sm font-normal text-gray-500"
              >
                — Stok: {{ selectedVariant.stock }}
              </span>
            </h3>
            <div class="flex gap-2 flex-wrap">
              <button
                v-for="v in product.variants"
                :key="v.id"
                @click="selectVariant(v)"
                :disabled="v.stock === 0"
                :class="[
                  'border px-4 py-2 transition',
                  selectedVariant?.id === v.id
                    ? 'bg-black text-white border-black'
                    : 'border-gray-300 hover:bg-gray-100',
                  v.stock === 0
                    ? 'opacity-30 line-through cursor-not-allowed'
                    : 'cursor-pointer',
                ]"
              >
                {{ v.size }}
              </button>
            </div>
            <p v-if="!selectedVariant" class="text-sm text-red-500 mt-1">
              Pilih ukuran dulu
            </p>
          </div>

          <!-- Qty -->
          <div class="flex items-center gap-4 mt-6">
            <h3 class="font-semibold">Quantity</h3>
            <div class="flex border">
              <button @click="decQty" class="px-4 py-1 border-r cursor-pointer">
                -
              </button>
              <span class="px-4 py-1">{{ qty }}</span>
              <button @click="incQty" class="px-4 py-1 border-l cursor-pointer">
                +
              </button>
            </div>
            <span v-if="selectedVariant" class="text-sm text-gray-400"
              >Max {{ selectedVariant.stock }}</span
            >
          </div>

          <p v-if="cartMessage" class="mt-4 text-sm text-green-600 font-medium">
            {{ cartMessage }}
          </p>

          <div class="flex gap-4 mt-8">
            <button
              @click="handleAddToCart"
              :disabled="!selectedVariant || isAdding"
              class="flex-1 border border-black py-3 font-semibold hover:bg-gray-100 disabled:opacity-40 cursor-pointer"
            >
              {{ isAdding ? "Menambahkan..." : "Add to Cart" }}
            </button>
            <button
              @click="handleBuyNow"
              :disabled="!selectedVariant || isAdding"
              class="flex-1 bg-black text-white py-3 font-semibold hover:bg-gray-800 disabled:opacity-40 cursor-pointer"
            >
              Buy Now
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from "vue";
import { useRoute, useRouter } from "vue-router";
import { getProducts, getProductById } from "@/api/products.js";
import { cartByUser } from "@/api/cart.js";
import { useAuthStore } from "@/stores/auth";
import { useCartStore } from "@/stores/cart.js";
import { useImage } from "@/composables/useImage.js";
import { Icon } from "@iconify/vue";
import { useWishlistStore } from "@/stores/wishlist.js";

const route = useRoute();
const router = useRouter();
const auth = useAuthStore();
const cartStore = useCartStore();
const { getImage } = useImage();
const wishlistStore = useWishlistStore();

const product = ref(null);
const loading = ref(true);
const activeIndex = ref(0);
const selectedVariant = ref(null);
const qty = ref(1);
const isAdding = ref(false);
const cartMessage = ref("");
const wishlistMessage = ref("");

const discountPercent = computed(() =>
  Number(product.value?.discount_percent || 0),
);
const discountedPrice = computed(() => Number(product.value?.price || 0));

const isWishlisted = computed(() =>
  product.value ? wishlistStore.isWished(product.value.id) : false,
);

const toggleWishlist = () => {
  if (!product.value) return;
  if (!auth.token) return router.push("/login");

  wishlistStore.toggle(product.value);

  wishlistMessage.value = wishlistStore.isWished(product.value.id)
    ? "Disimpan ke wishlist ♥"
    : "Dihapus dari wishlist";
  setTimeout(() => (wishlistMessage.value = ""), 2000);
};

const allImages = computed(() => {
  if (!product.value) return [];
  const main = product.value.image_url
    ? [getImage(product.value.image_url)]
    : [];
  const gallery = (product.value.images || []).map((i) =>
    getImage(i.image_url),
  );
  return [...new Set([...main, ...gallery])];
});
const activeImage = computed(
  () => allImages.value[activeIndex.value] || "/placeholder.png",
);

const formatPrice = (v) =>
  new Intl.NumberFormat("id-ID", {
    style: "currency",
    currency: "IDR",
    maximumFractionDigits: 0,
  }).format(Number(v || 0));

const selectVariant = (v) => {
  selectedVariant.value = v;
  qty.value = 1;
  cartMessage.value = "";
};

const decQty = () => {
  if (qty.value > 1) qty.value--;
};
const incQty = () => {
  const max = selectedVariant.value ? Number(selectedVariant.value.stock) : 99;
  if (qty.value < max) qty.value++;
};

let fetchSeq = 0;

const fetchProduct = async () => {
  const mySeq = ++fetchSeq;
  const slug = route.params.slug;
  const isFirstLoad = !product.value;

  if (isFirstLoad) loading.value = true;
  selectedVariant.value = null;
  activeIndex.value = 0;
  qty.value = 1;
  cartMessage.value = "";
  wishlistMessage.value = "";

  try {
    let result = await getProductById(slug);
    let data = result?.data || result;
    if (mySeq !== fetchSeq) return;
    if (!data || !data.id) {
      const listRes = await getProducts({ per_page: 100 });
      const list = Array.isArray(listRes) ? listRes : listRes.data || [];
      data = list.find((p) => p.slug === slug);
      if (mySeq !== fetchSeq) return;
    }
    product.value = data || null;
  } catch {
    if (mySeq !== fetchSeq) return;
    try {
      const listRes = await getProducts({ per_page: 100 });
      const list = Array.isArray(listRes) ? listRes : listRes.data || [];
      if (mySeq !== fetchSeq) return;
      product.value = list.find((p) => p.slug === slug) || null;
    } catch {
      if (mySeq !== fetchSeq) return;
      product.value = null;
    }
  } finally {
    if (mySeq === fetchSeq) loading.value = false;
  }
};

const addToCartRequest = async () => {
  if (!auth.token) return router.push("/login");
  if (!selectedVariant.value) return false;
  isAdding.value = true;
  try {
    await cartByUser.add(
      product.value.id,
      selectedVariant.value.size,
      qty.value,
    );
    await cartStore.fetch();
    return true;
  } catch (e) {
    console.error(e);
    cartMessage.value =
      e?.response?.data?.message || "Gagal menambahkan ke cart. Coba lagi.";
    return false;
  } finally {
    isAdding.value = false;
  }
};

const handleAddToCart = async () => {
  const ok = await addToCartRequest();
  if (ok)
    cartMessage.value = `Berhasil! ${product.value.name} size ${selectedVariant.value.size} x${qty.value} masuk cart.`;
};

const handleBuyNow = async () => {
  const ok = await addToCartRequest();
  if (ok) router.push("/checkout");
};

onMounted(() => {
  fetchProduct();
  if (auth.token && !wishlistStore.hasFetched) wishlistStore.fetch(true);
});
watch(() => route.params.slug, fetchProduct);
</script>
