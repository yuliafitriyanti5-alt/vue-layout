<template>
  <aside class="bg-gray-800 text-white w-full md:w-64 min-h-screen p-6 shadow-lg">
    <nav>
      <h2 class="text-xl font-bold mb-6 text-center">Menu</h2>
      <ul class="space-y-2">
        <li>
          <RouterLink 
            to="/" 
            class="block px-4 py-2 rounded hover:bg-gray-700 transition"
            active-class="bg-blue-600"
          >
            <span class="flex items-center">
              <span class="mr-2">🏠</span>
              Home
            </span>
          </RouterLink>
        </li>
        <li>
          <RouterLink 
            to="/about" 
            class="block px-4 py-2 rounded hover:bg-gray-700 transition"
            active-class="bg-blue-600"
          >
            <span class="flex items-center">
              <span class="mr-2">ℹ️</span>
              About
            </span>
          </RouterLink>
        </li>
        <li>
          <RouterLink 
            to="/contact" 
            class="block px-4 py-2 rounded hover:bg-gray-700 transition"
            active-class="bg-blue-600"
          >
            <span class="flex items-center">
              <span class="mr-2">📧</span>
              Contact
            </span>
          </RouterLink>
        </li>
        <li>
          <RouterLink 
            to="/dashboard" 
            class="block px-4 py-2 rounded hover:bg-gray-700 transition"
            active-class="bg-blue-600"
          >
            <span class="flex items-center">
              <span class="mr-2">📊</span>
              Dashboard
            </span>
          </RouterLink>
        </li>
        <li>
          <RouterLink 
            to="/products" 
            class="block px-4 py-2 rounded hover:bg-gray-700 transition"
            active-class="bg-blue-600"
          >
            <span class="flex items-center">
              <span class="mr-2">🛍️</span>
              Products
            </span>
          </RouterLink>
        </li>
      </ul>
    </nav>
  </aside>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>

<style scoped>
/* Style khusus sidebar */
</style>