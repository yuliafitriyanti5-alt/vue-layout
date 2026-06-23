<template>
  <Layout>
    <div class="bg-white rounded-lg shadow p-6">
      <h2 class="text-3xl font-bold text-gray-800 mb-4">🏠 Home Page</h2>
      <p class="text-gray-600 mb-4">Selamat datang di aplikasi Vue 3 dengan Tailwind CSS!</p>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mt-6">
        <div class="bg-blue-100 p-4 rounded-lg">
          <h3 class="font-bold text-blue-800">Total Users</h3>
          <p class="text-2xl font-bold">1,234</p>
        </div>
        <div class="bg-green-100 p-4 rounded-lg">
          <h3 class="font-bold text-green-800">Products</h3>
          <p class="text-2xl font-bold">567</p>
        </div>
        <div class="bg-purple-100 p-4 rounded-lg">
          <h3 class="font-bold text-purple-800">Revenue</h3>
          <p class="text-2xl font-bold">$12,345</p>
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '@/components/layout/Layout.vue'
</script>