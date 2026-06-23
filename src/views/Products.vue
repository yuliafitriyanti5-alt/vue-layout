<template>
  <Layout>
    <div class="bg-white rounded-lg shadow p-6">
      <h2 class="text-3xl font-bold text-gray-800 mb-4">🛍️ Products</h2>
      <p class="text-gray-600 mb-6">Daftar produk terbaru kami:</p>
      
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div v-for="product in products" :key="product.id" class="border rounded-lg overflow-hidden hover:shadow-lg transition">
          <div class="h-48 bg-gradient-to-br from-gray-200 to-gray-300 flex items-center justify-center">
            <span class="text-4xl">{{ product.icon }}</span>
          </div>
          <div class="p-4">
            <h3 class="font-bold text-lg">{{ product.name }}</h3>
            <p class="text-gray-600 text-sm">{{ product.description }}</p>
            <div class="flex items-center justify-between mt-3">
              <span class="text-xl font-bold text-blue-600">${{ product.price }}</span>
              <button class="bg-blue-600 text-white px-4 py-1 rounded hover:bg-blue-700 transition text-sm">
                Beli
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '@/components/layout/Layout.vue'

const products = [
  { id: 1, name: 'Laptop Pro', description: 'Laptop dengan performa tinggi', price: '1,299', icon: '💻' },
  { id: 2, name: 'Smartphone X', description: 'Smartphone terbaru dengan kamera 108MP', price: '899', icon: '📱' },
  { id: 3, name: 'Headphone Elite', description: 'Headphone dengan noise cancellation', price: '249', icon: '🎧' },
  { id: 4, name: 'Smartwatch S', description: 'Smartwatch dengan fitur kesehatan', price: '399', icon: '⌚' },
  { id: 5, name: 'Tablet Ultra', description: 'Tablet untuk produktivitas', price: '649', icon: '📋' },
  { id: 6, name: 'Speaker Bluetooth', description: 'Speaker portabel berkualitas tinggi', price: '149', icon: '🔊' },
]
</script>