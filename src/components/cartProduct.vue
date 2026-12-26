<script setup>
import { useFavoritesStore } from "@/stores/favorites";
import { useCartStore } from "@/stores/cart";

const favoritesStore = useFavoritesStore();
const cartStore = useCartStore();

defineProps({
    product: Object,
});
</script>

<template>
    <div
        class="p-5 bg-slate-100 rounded-4xl flex items-start justify-between gap-10"
    >
        <div class="flex gap-4 flex-1">
            <div class="w-30 h-30 overflow-hidden">
                <img
                    :src="product.imageUrl"
                    alt=""
                    class="w-full h-full object-cover"
                />
            </div>
            <div class="pt-2">
                <h3 class="text-xl font-semibold mb-3">
                    {{ product.title }}
                </h3>
                <div class="flex gap-3 items-center">
                    <button
                        @click="favoritesStore.toggleFavorite(product)"
                        class="rounded-4xl bg-white shadow p-3 cursor-pointer hover:scale-110 transition"
                    >
                        <!-- Иконка like-outline -->
                        <svg
                            width="20"
                            height="20"
                            viewBox="0 0 20 20"
                            fill="none"
                            xmlns="http://www.w3.org/2000/svg"
                        >
                            <path
                                d="M10 17.5L8.8 16.4C4.5 12.5 1.7 10 1.7 6.9C1.7 4.4 3.7 2.5 6.2 2.5C7.6 2.5 9 3.2 10 4.3C11 3.2 12.4 2.5 13.8 2.5C16.3 2.5 18.3 4.4 18.3 6.9C18.3 10 15.5 12.5 11.2 16.4L10 17.5Z"
                                stroke="#263141"
                                stroke-width="1.25"
                                stroke-linecap="round"
                                stroke-linejoin="round"
                            />
                        </svg>
                    </button>
                    <button
                        @click="cartStore.removeFromCart(product.id)"
                        class="rounded-4xl bg-white shadow p-3 cursor-pointer hover:scale-110 transition"
                    >
                        <!-- Иконка trash-icon -->
                        <svg
                            width="20"
                            height="20"
                            viewBox="0 0 20 20"
                            fill="none"
                            xmlns="http://www.w3.org/2000/svg"
                        >
                            <path
                                d="M2.5 5H17.5M7 5V3.5C7 2.7 7.7 2 8.5 2H11.5C12.3 2 13 2.7 13 3.5V5M4.5 5L5.5 16C5.5 17.1 6.4 18 7.5 18H12.5C13.6 18 14.5 17.1 14.5 16L15.5 5M8 8V15M12 8V15"
                                stroke="#263141"
                                stroke-width="1.25"
                                stroke-linecap="round"
                                stroke-linejoin="round"
                            />
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <div class="pt-2">
            <b class="text-xl">
                {{ product.price.toLocaleString("ru-RU") }} ₽
            </b>
        </div>

        <div class="rounded-4xl bg-white p-1 flex items-center">
            <button
                class="cursor-pointer w-10 h-10 font-bold flex items-center justify-center rounded-4xl p-3 hover:bg-slate-200 transition"
                @click="cartStore.updateQuantity(product.id, -1)"
            >
                -
            </button>
            <span class="w-12 text-center">{{ product.quantity }}</span>
            <button
                class="cursor-pointer w-10 h-10 font-bold flex items-center justify-center rounded-4xl p-3 hover:bg-slate-200 transition"
                @click="cartStore.updateQuantity(product.id, 1)"
            >
                +
            </button>
        </div>
    </div>
</template>