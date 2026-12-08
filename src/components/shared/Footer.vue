<template>
  <footer class="bg-[#0B132B] text-white/60 border-t-2 border-[#C5A880]">
    <div class="container mx-auto px-4">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 py-12">
        <!-- Brand -->
        <div>
          <h3 class="text-xl font-bold text-white mb-4">
            Haven <span class="text-[#C5A880]">Kicks</span>
          </h3>
          <p class="mb-5 text-sm leading-relaxed">
            Your ultimate source for premium footwear worldwide.
          </p>
          <div class="flex gap-2">
            <a
              v-for="(social, index) in socialLinks"
              :href="social.url"
              :key="index"
              class="w-9 h-9 flex items-center justify-center rounded-full bg-white/10 text-white hover:bg-[#C5A880] hover:text-[#0B132B] transition"
            >
              <Icon :icon="social.icon" class="w-4 h-4" />
            </a>
          </div>
        </div>

        <!-- Quick Links -->
        <div>
          <h3
            class="text-sm font-semibold tracking-widest uppercase text-white mb-4"
          >
            Quick Links
          </h3>
          <ul class="space-y-2.5 text-sm">
            <li v-for="link in quickLinks" :key="link.label">
              <RouterLink :to="link.to" class="hover:text-[#C5A880] transition">
                {{ link.label }}
              </RouterLink>
            </li>
          </ul>
        </div>

        <!-- Customer Service -->
        <div>
          <h3
            class="text-sm font-semibold tracking-widest uppercase text-white mb-4"
          >
            Customer Service
          </h3>
          <ul class="space-y-2.5 text-sm">
            <li v-for="link in customerService" :key="link.label">
              <RouterLink :to="link.to" class="hover:text-[#C5A880] transition">
                {{ link.label }}
              </RouterLink>
            </li>
          </ul>
        </div>

        <!-- Newsletter -->
        <div>
          <h3
            class="text-sm font-semibold tracking-widest uppercase text-white mb-4"
          >
            Newsletter
          </h3>
          <p class="mb-4 text-sm leading-relaxed">
            Subscribe to get updates on new arrivals and special offers
          </p>
          <form
            class="flex overflow-hidden rounded-full bg-white/10 border border-white/10 focus-within:border-[#C5A880] transition"
            @submit.prevent="subscribe"
          >
            <input
              v-model="email"
              type="email"
              placeholder="Your email address"
              class="px-4 py-2.5 w-full bg-transparent text-sm text-white placeholder:text-white/40 focus:outline-none"
              required
            />
            <button
              type="submit"
              class="bg-[#C5A880] hover:bg-[#D6BE9E] text-[#0B132B] text-sm font-semibold px-4 shrink-0 transition"
            >
              Subscribe
            </button>
          </form>
          <div class="mt-4 flex items-center text-sm">
            <Icon
              icon="fa6-solid:envelope"
              class="w-4 h-4 mr-2 text-[#C5A880]"
            />
            <span>support@havenkicks.com</span>
          </div>
        </div>
      </div>

      <!-- Footer Bottom -->
      <div
        class="border-t border-white/10 py-6 flex flex-col md:flex-row justify-between items-center gap-4"
      >
        <p class="text-xs">
          &copy; {{ new Date().getFullYear() }} Haven Kicks. All rights
          reserved.
        </p>
        <div class="flex items-center gap-3">
          <Icon
            v-for="(icon, index) in paymentIcons"
            :key="index"
            :icon="icon"
            class="h-6 w-8 opacity-80"
          />
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref } from "vue";
import { Icon } from "@iconify/vue";
import { RouterLink } from "vue-router";

const email = ref("");

const subscribe = () => {
  if (!email.value) return;
  // TODO: sambungin ke API newsletter kamu di sini
  alert(`Terima kasih! ${email.value} sudah terdaftar.`);
  email.value = "";
};

const quickLinks = ref([
  { label: "Home", to: "/" },
  { label: "Shop", to: "/products-list" },
  { label: "Sport", to: "/products-list?category=sport" },
  { label: "Casual", to: "/products-list?category=casual" },
]);

const customerService = ref([
  { label: "Contact Us", to: "/contact" },
  { label: "FAQs", to: "/faq" },
  { label: "Shipping Policy", to: "/shipping-policy" },
  { label: "Returns & Exchanges", to: "/returns" },
  { label: "Privacy Policy", to: "/privacy-policy" },
]);

const paymentIcons = ref(["logos:visa", "logos:mastercard", "logos:paypal"]);
const socialLinks = ref([
  { icon: "fa6-brands:facebook-f", url: "#" },
  { icon: "fa6-brands:x-twitter", url: "#" },
  { icon: "fa6-brands:instagram", url: "#" },
]);
</script>
