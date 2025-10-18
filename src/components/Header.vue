<template>
    <header class="sticky top-0 z-50 transition-all duration-300">
        <section :class="[w-full,isScrolled ? 'bg-gray-100/95 backdrop-blur shadow-md py-2' : 'bg-gray-100 py-4']">
            <div class="max-w-7x1 mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row items-center justify-between gap-3 md:gap-6">
                    <!-- Logo + mobile menu toggle -->
                     <div class="flex justify-between items-center w-full md:w-auto">
                        <a href="/" class="text-2x1 font-bold text-pink-600">ShopEase</a>
                        <button class="md:hidden text-gray-700 hover:text-indigo-600"
                        aria-label="Toggle mobile menu"
                        @click="isMobileMenuOpen = !isMobileMenuOpen"
                        >
                        <Icon icon="mdi:menu" class="w-6 h-6"/>
                        </button>
                     </div>


                     <!-- Search Bar -->
                      <form class="w-full md:flex-1 max-w-sm" role="search" aria-label="Site search">
                        <label class="relative w-full">
                            <input type="text" placeholder="Search ..." 
                            class="w-full px-3 py-2 text-xs border border-gray-300 rounded-full focus:outline-none 
                            focus:ring-2 focus:ring-indigo-500">

                            <button type="submit" class="absolet right-2 top-1/2 -translate-y-1/2 text-gray-500 hover:text-indigo-600"
                            aria-label="Search button"
                            >
                            <Icon icon="mdi:magnify" class="w-4 h-4"/>
                        </button>
                        </label>
                      </form>

                      <!-- Icons -->
                       <aside class="flex items-center justify-end space-x-4 w-full md:w-auto">
                        <button class="relative p-2 text-gray-700 hover:text-pink-600" aria-label="Wishlist">
                            <Icon icon="mdi:hearth-outline" class="w-5 h-5"/>
                            <span
                            class="absolute -top-1 right-1 bg-pink-500 text-white text-xs rounded-full h-5 w-5
                            flex items-center justify-center">3</span>
                        </button>
                        <button class="relative p-2 text-gray-700 hover:text-pink-600" aria-label="Wishlist">
                            <Icon icon="mdi:account-outline" class="w-5 h-5"/>
                            
                        </button>

                       </aside>
                </div>
            </div>
        </section>

        <!-- Navbar links -->
         <nav>
            <div>
                <ul>
                    
                </ul>
            </div>
         </nav>
    </header>
</template>

<script setup>
import {ref} from 'vue'
import { Icon } from '@iconify/vue';

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)


</script>