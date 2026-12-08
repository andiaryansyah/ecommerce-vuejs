<template>
  <transition name="fade">
    <div
      v-if="showCartDrawer"
      @click="emit('closeCart')"
      class="fixed inset-0 bg-black/50 backdrop-blur-[2px] z-40"
    />
  </transition>

  <transition name="slide">
    <div
      v-if="showCartDrawer"
      class="fixed top-0 right-0 h-full w-full max-w-105 bg-white z-50 flex flex-col shadow-[-20px_0_60px_rgba(0,0,0,0.15)]"
    >
      <!-- Header -->
      <div
        class="flex justify-between items-center px-4 sm:px-6 py-5 border-b border-gray-100"
      >
        <div>
          <h3 class="font-bold text-[18px] tracking-tight">Keranjang</h3>
          <p class="text-[13px] text-gray-400 mt-0.5">
            {{ cartStore.count }} item • {{ cartStore.items.length }} produk
          </p>
        </div>
        <button
          @click="emit('closeCart')"
          class="w-10 h-10 rounded-full bg-gray-50 hover:bg-gray-100 flex items-center justify-center transition cursor-pointer"
          aria-label="Tutup keranjang"
        >
          <Icon icon="mdi:close" width="20" />
        </button>
      </div>

      <!-- Empty -->
      <div
        v-if="cartStore.items.length === 0"
        class="flex-1 flex flex-col items-center justify-center p-10 text-center"
      >
        <div
          class="w-24 h-24 rounded-full bg-gray-50 flex items-center justify-center mb-4"
        >
          <Icon icon="mdi:cart-outline" width="36" class="text-gray-300" />
        </div>
        <p class="text-[16px] font-semibold">Keranjang kosong</p>
        <p class="text-[14px] text-gray-400 mt-1 max-w-60">
          Tambahkan sepatu favoritmu untuk mulai belanja
        </p>
        <button
          @click="emit('closeCart')"
          class="mt-6 text-[14px] font-medium border rounded-full px-6 py-2.5 hover:bg-gray-50 cursor-pointer"
        >
          Lanjut Belanja
        </button>
      </div>

      <!-- List -->
      <div v-else class="flex-1 overflow-y-auto">
        <div
          v-for="item in cartStore.items"
          :key="item.id"
          class="flex gap-3 sm:gap-4 px-4 sm:px-6 py-5 border-b border-gray-100 last:border-0 overflow-hidden"
        >
          <img
            :src="getImage(item.product?.image_url)"
            :alt="item.product?.name"
            class="w-20 h-20 sm:w-28 sm:h-28 rounded-xl object-cover bg-gray-100 shrink-0"
            loading="lazy"
          />

          <div class="flex-1 min-w-0 flex flex-col">
            <div class="flex justify-between items-start gap-2">
              <h4 class="text-[16px] font-bold leading-snug line-clamp-2">
                {{ item.product?.name }}
              </h4>
              <button
                @click="cartStore.remove(item.id)"
                class="w-9 h-9 shrink-0 -mt-1 -mr-1 rounded-full flex items-center justify-center text-gray-400 hover:text-red-500 hover:bg-red-50 transition cursor-pointer"
                aria-label="Hapus dari keranjang"
              >
                <Icon icon="mdi:trash-can-outline" width="20" />
              </button>
            </div>

            <p class="text-[13px] text-gray-400 capitalize mt-0.5">
              {{ item.product?.brand }} • {{ item.product?.category?.name }}
            </p>
            <p class="text-[15px] font-bold mt-1.5">
              Rp {{ Number(item.product?.price || 0).toLocaleString("id-ID") }}
            </p>

            <div class="mt-3">
              <p
                v-if="
                  !getDisplaySize(item) && !cartStore.committingTempMap[item.id]
                "
                class="text-[12px] text-red-500 font-medium mb-1.5 flex items-center gap-1"
              >
                <Icon icon="mdi:alert-circle" width="14" /> Pilih size dulu
              </p>
              <p
                v-if="cartStore.committingTempMap[item.id]"
                class="text-[12px] text-gray-400 font-medium mb-1.5 flex items-center gap-1"
              >
                <span
                  class="w-3.5 h-3.5 border-2 border-gray-200 border-t-black rounded-full animate-spin"
                ></span>
                Menyimpan...
              </p>
              <select
                :value="getDisplaySize(item)"
                @change="onSizeChange(item, $event)"
                :disabled="
                  !!cartStore.committingTempMap[item.id] ||
                  !!cartStore.updatingSizeMap[item.id]
                "
                class="text-[14px] font-medium border rounded-lg px-3 py-2.5 bg-white w-full max-w-40 outline-none focus:border-black transition disabled:opacity-50 cursor-pointer"
                :class="
                  !getDisplaySize(item)
                    ? 'border-red-300 bg-red-50/50'
                    : 'border-gray-200'
                "
              >
                <option value="" hidden>Pilih Size</option>
                <option
                  v-for="v in item.product?.variants"
                  :key="v.id"
                  :value="String(v.size)"
                  :disabled="v.stock < 1"
                >
                  Size {{ v.size }}{{ v.stock < 1 ? " (habis)" : "" }}
                </option>
              </select>
            </div>

            <!-- Qty DOANG, tanpa Remove lagi — ini yang bikin gak meluber -->
            <div class="flex items-center mt-4">
              <div class="flex items-center gap-1 bg-gray-50 rounded-full p-1">
                <button
                  @click="cartStore.updateQty(item.id, item.quantity - 1)"
                  :disabled="
                    item.quantity <= 1 ||
                    !!cartStore.committingTempMap[item.id] ||
                    cartStore.updatingSizeMap[item.id]
                  "
                  class="w-9 h-9 rounded-full bg-white shadow-sm flex items-center justify-center text-[16px] transition disabled:opacity-30 active:scale-90 hover:bg-black hover:text-white cursor-pointer"
                  aria-label="Kurangi jumlah"
                >
                  -
                </button>
                <span class="text-[14px] w-8 text-center font-bold">{{
                  item.quantity
                }}</span>
                <button
                  @click="cartStore.updateQty(item.id, item.quantity + 1)"
                  :disabled="
                    !!cartStore.committingTempMap[item.id] ||
                    cartStore.updatingSizeMap[item.id] ||
                    !item.size ||
                    item.quantity >= getStock(item)
                  "
                  class="w-9 h-9 rounded-full bg-white shadow-sm flex items-center justify-center text-[16px] transition disabled:opacity-30 active:scale-90 hover:bg-black hover:text-white cursor-pointer"
                  aria-label="Tambah jumlah"
                >
                  +
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Footer -->
      <div
        v-if="cartStore.items.length"
        class="px-4 sm:px-6 py-5 border-t border-gray-100 bg-white shrink-0"
      >
        <div class="flex justify-between items-center gap-3 text-[15px] mb-4">
          <span class="text-gray-500 shrink-0"
            >Total ({{ cartStore.count }} item)</span
          >
          <span class="font-bold text-[16px] text-right"
            >Rp {{ Number(cartStore.total).toLocaleString("id-ID") }}</span
          >
        </div>
        <button
          :disabled="cartStore.isCheckoutDisabled"
          @click="goCheckout"
          class="w-full bg-[#0F172A] text-white rounded-full py-4 px-4 text-[15px] font-semibold disabled:bg-gray-100 disabled:text-gray-400 disabled:cursor-not-allowed transition-all active:scale-[0.98] cursor-pointer truncate"
        >
          <span v-if="cartStore.hasUnselectedSize"
            >Pilih size dulu untuk checkout</span
          >
          <span v-else
            >Checkout • Rp
            {{ Number(cartStore.total).toLocaleString("id-ID") }}</span
          >
        </button>
      </div>
    </div>
  </transition>
</template>

<script setup>
import { useRouter } from "vue-router";
import { Icon } from "@iconify/vue";
import { useCartStore } from "@/stores/cart.js";
import { useImage } from "@/composables/useImage.js";
import { ref, watch } from "vue";

const router = useRouter();
const cartStore = useCartStore();
const { getImage } = useImage();
defineProps({ showCartDrawer: Boolean });
const emit = defineEmits(["closeCart"]);

const goCheckout = () => {
  emit("closeCart");
  router.push("/checkout");
};

const isTemp = (id) => String(id).startsWith("temp_");
const localSizes = ref({});

watch(
  () => cartStore.items,
  (items) => {
    items.forEach((i) => {
      if (i.size && !isTemp(i.id)) {
        localSizes.value[i.id] = String(i.size);
      }
      if (isTemp(i.id) && i.size && cartStore.committingTempMap[i.id]) {
        localSizes.value[i.id] = String(i.size);
      }
    });
  },
  { immediate: true, deep: true },
);

const getStock = (item) => cartStore.getStockForItem(item);
const getDisplaySize = (item) => {
  if (localSizes.value[item.id] !== undefined) return localSizes.value[item.id];
  return item.size ? String(item.size) : "";
};

const onSizeChange = async (item, e) => {
  const v = e.target.value;
  if (!v) return;
  localSizes.value[item.id] = String(v);
  if (isTemp(item.id)) {
    try {
      await cartStore.commitTempWithSize(item.id, v);
    } finally {
      delete localSizes.value[item.id];
    }
  } else {
    cartStore.updateSize(item.id, v);
  }
};
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
.slide-enter-active,
.slide-leave-active {
  transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1);
}
.slide-enter-from,
.slide-leave-to {
  transform: translateX(100%);
}
</style>
