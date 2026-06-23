<template>
  <Layout>
    <div class="bg-white rounded-lg shadow p-6">
      <h2 class="text-3xl font-bold text-gray-800 mb-4">📊 Dashboard</h2>
      <p class="text-gray-600 mb-6">Selamat datang di dashboard! Berikut adalah statistik Anda:</p>
      
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 mb-6">
        <div class="bg-gradient-to-r from-blue-500 to-blue-600 text-white p-4 rounded-lg">
          <p class="text-sm opacity-80">Total Pengunjung</p>
          <p class="text-2xl font-bold">8,492</p>
          <p class="text-xs opacity-75">↑ 12% dari bulan lalu</p>
        </div>
        <div class="bg-gradient-to-r from-green-500 to-green-600 text-white p-4 rounded-lg">
          <p class="text-sm opacity-80">Pendapatan</p>
          <p class="text-2xl font-bold">$23,456</p>
          <p class="text-xs opacity-75">↑ 8% dari bulan lalu</p>
        </div>
        <div class="bg-gradient-to-r from-purple-500 to-purple-600 text-white p-4 rounded-lg">
          <p class="text-sm opacity-80">Orderan</p>
          <p class="text-2xl font-bold">342</p>
          <p class="text-xs opacity-75">↑ 15% dari bulan lalu</p>
        </div>
        <div class="bg-gradient-to-r from-red-500 to-red-600 text-white p-4 rounded-lg">
          <p class="text-sm opacity-80">Feedback</p>
          <p class="text-2xl font-bold">4.8 ★</p>
          <p class="text-xs opacity-75">Dari 1,234 review</p>
        </div>
      </div>
      
      <div class="bg-gray-100 p-4 rounded-lg">
        <h3 class="font-bold text-gray-700 mb-2">Aktivitas Terbaru</h3>
        <ul class="space-y-2">
          <li class="flex items-center justify-between bg-white p-3 rounded shadow-sm">
            <span>User A melakukan order</span>
            <span class="text-sm text-gray-500">2 menit lalu</span>
          </li>
          <li class="flex items-center justify-between bg-white p-3 rounded shadow-sm">
            <span>Produk baru ditambahkan</span>
            <span class="text-sm text-gray-500">15 menit lalu</span>
          </li>
          <li class="flex items-center justify-between bg-white p-3 rounded shadow-sm">
            <span>Review baru dari User B</span>
            <span class="text-sm text-gray-500">1 jam lalu</span>
          </li>
        </ul>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '@/components/layout/Layout.vue'
</script>