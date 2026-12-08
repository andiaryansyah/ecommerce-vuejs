<template>
  <div class="bg-white min-h-screen">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 md:py-12">
      <header
        class="flex flex-col md:flex-row md:items-end md:justify-between gap-5 mb-8 md:mb-10"
      >
        <div>
          <h2 class="text-2xl md:text-3xl font-bold tracking-tight">
            Products
            <span class="text-sm font-normal text-gray-400"
              >({{ pagination.total }} produk)</span
            >
          </h2>
          <p class="text-sm text-gray-500 mt-1">Koleksi lengkap HavenKicks</p>
        </div>

        <!-- Filter: Categories + Sub -->
        <div
          class="grid grid-cols-2 sm:flex sm:flex-wrap sm:items-center gap-3 md:gap-4"
        >
          <label class="flex items-center gap-2 min-w-0">
            <span class="hidden sm:inline text-[13px] text-gray-500 shrink-0"
              >Category</span
            >
            <select
              v-model="selectedCategory"
              @change="onFilterChange"
              class="flex-1 sm:flex-none min-w-0 px-3 py-2.5 text-[14px] font-medium rounded-full border border-gray-300 bg-white outline-none focus:border-black cursor-pointer truncate"
            >
              <option value="">All Categories</option>
              <option value="sport">Sport</option>
              <option value="casual">Casual</option>
            </select>
          </label>

          <label class="flex items-center gap-2 min-w-0">
            <span class="hidden sm:inline text-[13px] text-gray-500 shrink-0"
              >Sub</span
            >
            <select
              v-model="selectedSubCategory"
              @change="onFilterChange"
              class="flex-1 sm:flex-none min-w-0 px-3 py-2.5 text-[14px] font-medium rounded-full border border-gray-300 bg-white outline-none focus:border-black cursor-pointer truncate"
            >
              <option value="">All Sub</option>
              <option value="lifestyle">Lifestyle</option>
              <option value="running">Running</option>
              <option value="classic">Classic</option>
              <option value="fashion">Fashion</option>
              <option value="outdoor">Outdoor</option>
              <option value="streetwear">Streetwear</option>
            </select>
          </label>
        </div>
      </header>

      <!-- SKELETON -->
      <div
        v-if="loading"
        class="grid grid-cols-2 lg:grid-cols-3 gap-4 md:gap-5"
      >
        <div
          v-for="i in 6"
          :key="'skeleton-' + i"
          class="animate-pulse"
          aria-hidden="true"
        >
          <div class="aspect-4/5 bg-gray-200 rounded-xl"></div>
          <div class="pt-3 space-y-2">
            <div class="h-4 bg-gray-200 rounded w-3/4"></div>
            <div class="h-3 bg-gray-200 rounded w-1/2"></div>
            <div class="h-3 bg-gray-200 rounded w-1/4"></div>
            <div class="h-4 bg-gray-200 rounded w-1/3 mt-1"></div>
          </div>
        </div>
      </div>

      <div v-else-if="!products.length"><NoData /></div>

      <ul v-else class="grid grid-cols-2 lg:grid-cols-3 gap-4 md:gap-5">
        <li v-for="product in products" :key="product.id">
          <article @click="goToDetail(product)" class="group cursor-pointer">
            <div
              class="relative aspect-4/5 bg-[#f5f5f5] rounded-xl overflow-hidden"
            >
              <img
                :src="getImage(product.image_url)"
                :alt="product.name"
                loading="lazy"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                @error="$event.target.src = '/placeholder.png'"
              />
              <span
                v-if="Number(product.discount_percent) > 0"
                class="absolute top-3 left-3 bg-red-600 text-white text-[12px] font-bold px-2.5 py-1 rounded-full"
              >
                -{{ product.discount_percent }}%
              </span>
            </div>

            <div class="pt-3 space-y-1">
              <h3
                class="font-semibold text-[15px] md:text-base text-black leading-tight line-clamp-1 group-hover:underline"
              >
                {{ product.name }}
              </h3>

              <p class="text-[13px] text-gray-500 capitalize line-clamp-1">
                {{ categoryLabel(product) }}
              </p>

              <div
                v-if="Number(product.rating) > 0"
                class="flex items-center gap-1"
              >
                <span class="text-yellow-400 text-sm leading-none">★</span>
                <span class="text-[13px] text-gray-600">{{
                  Number(product.rating).toFixed(1)
                }}</span>
              </div>
              <div v-else class="h-4.5"></div>

              <p class="text-[15px] md:text-base font-bold text-black pt-0.5">
                {{ formatPrice(product.price) }}
                <span
                  v-if="
                    Number(product.discount_percent) > 0 &&
                    product.original_price
                  "
                  class="text-[13px] font-normal text-gray-400 line-through ml-1.5"
                >
                  {{ formatPrice(product.original_price) }}
                </span>
              </p>
            </div>
          </article>
        </li>
      </ul>

      <!-- PAGINATION -->
      <div
        v-if="pagination.last_page > 1"
        class="flex items-center justify-center gap-3 mt-10"
      >
        <button
          @click="goToPage(pagination.current_page - 1)"
          :disabled="pagination.current_page === 1"
          class="w-10 h-10 rounded-full border border-gray-300 flex items-center justify-center hover:bg-black hover:text-white hover:border-black transition disabled:opacity-30 cursor-pointer"
        >
          ←
        </button>
        <nav class="flex gap-2">
          <button
            v-for="p in visiblePages"
            :key="p"
            @click="typeof p === 'number' && goToPage(p)"
            :class="[
              'w-10 h-10 rounded-full text-sm font-medium transition cursor-pointer',
              p === pagination.current_page
                ? 'bg-black text-white'
                : 'border border-gray-300 hover:border-black',
            ]"
          >
            {{ p }}
          </button>
        </nav>
        <button
          @click="goToPage(pagination.current_page + 1)"
          :disabled="pagination.current_page === pagination.last_page"
          class="w-10 h-10 rounded-full border border-gray-300 flex items-center justify-center hover:bg-black hover:text-white hover:border-black transition disabled:opacity-30 cursor-pointer"
        >
          →
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from "vue";
import { useRoute, useRouter } from "vue-router";
import NoData from "@/components/shared/NoData.vue";
import { getProducts } from "@/api/products.js";
import { useImage } from "@/composables/useImage.js";

const route = useRoute();
const router = useRouter();
const products = ref([]);
const loading = ref(true);
const pagination = ref({ current_page: 1, last_page: 1, total: 0 });
const selectedCategory = ref(route.query.category || "");
const selectedSubCategory = ref(route.query.sub || "");

const { getImage } = useImage();

const categoryLabel = (product) => {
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

const goToDetail = (product) => {
  if (!product?.slug) return;
  router.push(`/products/${product.slug}`);
};

const fetchProducts = async () => {
  loading.value = true;
  try {
    const page = Number(route.query.page) || 1;
    const res = await getProducts({
      page,
      per_page: 8,
      category: selectedCategory.value || undefined,
      sub: selectedSubCategory.value || undefined,
    });
    if (Array.isArray(res)) {
      products.value = res;
      pagination.value = { current_page: 1, last_page: 1, total: res.length };
    } else {
      products.value = res.data;
      pagination.value = {
        current_page: res.current_page,
        last_page: res.last_page,
        total: res.total,
      };
    }
  } finally {
    loading.value = false;
  }
};

const goToPage = (page) => {
  if (page < 1 || page > pagination.value.last_page) return;
  router.push({ query: { ...route.query, page } });
  window.scrollTo({ top: 0, behavior: "smooth" });
};

const onFilterChange = () => {
  router.push({
    query: {
      page: 1,
      category: selectedCategory.value || undefined,
      sub: selectedSubCategory.value || undefined,
    },
  });
};

const visiblePages = computed(() => {
  const total = pagination.value.last_page,
    cur = pagination.value.current_page;
  if (total <= 5) return Array.from({ length: total }, (_, i) => i + 1);
  if (cur <= 3) return [1, 2, 3, "...", total];
  if (cur >= total - 2) return [1, "...", total - 2, total - 1, total];
  return [1, "...", cur, "...", total];
});

watch(() => route.query, fetchProducts, { deep: true });
onMounted(fetchProducts);
</script>
