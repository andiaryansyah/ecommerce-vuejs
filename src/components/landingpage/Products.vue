<template>
  <section id="featured" class="py-14 md:py-20 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Header -->
      <div class="flex items-end justify-between mb-6 md:mb-8">
        <div>
          <h2 class="text-2xl md:text-3xl font-bold text-black tracking-tight">
            Featured Products
          </h2>
          <p class="text-sm text-gray-500 mt-1">Pilihan terbaik minggu ini</p>
        </div>

        <div class="flex items-center gap-2 shrink-0">
          <RouterLink
            to="/products-list"
            class="hidden sm:inline-flex text-sm font-semibold text-black hover:text-gray-600 underline underline-offset-4 mr-2"
          >
            View All
          </RouterLink>
          <button
            @click="scrollPrev"
            class="w-10 h-10 rounded-full border border-gray-300 flex items-center justify-center hover:bg-black hover:text-white hover:border-black transition disabled:opacity-30"
            :disabled="!canScrollLeft"
            aria-label="Previous"
          >
            ←
          </button>
          <button
            @click="scrollNext"
            class="w-10 h-10 rounded-full border border-gray-300 flex items-center justify-center hover:bg-black hover:text-white hover:border-black transition disabled:opacity-30"
            :disabled="!canScrollRight"
            aria-label="Next"
          >
            →
          </button>
        </div>
      </div>

      <!-- Carousel -->
      <div
        ref="scrollRef"
        @scroll="checkScroll"
        class="flex gap-4 md:gap-5 overflow-x-auto snap-x snap-mandatory scroll-smooth pb-2 -mx-4 px-4 sm:mx-0 sm:px-0 scrollbar-none [&::-webkit-scrollbar]:hidden"
      >
        <!-- SKELETON: tampil pas loading = true -->
        <template v-if="loading">
          <div
            v-for="i in 4"
            :key="'skeleton-' + i"
            class="shrink-0 w-60 sm:w-70 md:w-75 snap-start animate-pulse"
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
        </template>

        <template v-else>
          <article
            v-for="product in products"
            :key="product.id"
            @click="goToDetail(product)"
            class="group shrink-0 w-60 sm:w-70 md:w-75 snap-start cursor-pointer"
          >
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
                <span class="text-[13px] text-gray-600">
                  {{ Number(product.rating).toFixed(1) }}
                </span>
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

          <div
            v-if="!products?.length"
            class="w-full text-center text-gray-400 py-10 text-sm"
          >
            Belum ada produk featured.
          </div>
        </template>
      </div>

      <div class="sm:hidden mt-4 text-center">
        <RouterLink
          to="/products-list"
          class="text-sm font-semibold underline underline-offset-4"
        >
          View All Products
        </RouterLink>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, nextTick } from "vue";
import { useRouter } from "vue-router";
import { useImage } from "@/composables/useImage.js";

const props = defineProps({
  products: { type: Array, default: () => [] },
  loading: { type: Boolean, default: false },
});

const router = useRouter();
const { getImage } = useImage();
const scrollRef = ref(null);
const canScrollLeft = ref(false);
const canScrollRight = ref(false);

const goToDetail = (product) => {
  if (!product?.slug) return;
  router.push(`/products/${product.slug}`);
};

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

const checkScroll = () => {
  const el = scrollRef.value;
  if (!el) return;
  canScrollLeft.value = el.scrollLeft > 10;
  canScrollRight.value = el.scrollLeft < el.scrollWidth - el.clientWidth - 10;
};

const scrollByCard = (dir) => {
  const el = scrollRef.value;
  if (!el) return;
  const card = el.querySelector("article");
  const w = card ? card.offsetWidth + 20 : 300;
  el.scrollBy({ left: dir * w, behavior: "smooth" });
};
const scrollPrev = () => scrollByCard(-1);
const scrollNext = () => scrollByCard(1);

onMounted(() => {
  nextTick(checkScroll);
});
</script>
