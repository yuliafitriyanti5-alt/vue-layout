<template>
  <Layout>
    <div class="bg-white rounded-lg shadow p-6">
      <h2 class="text-3xl font-bold text-gray-800 mb-4">📧 Contact Page</h2>
      <p class="text-gray-600 mb-4">Hubungi kami melalui form di bawah ini:</p>
      <form class="space-y-4 max-w-lg">
        <div>
          <label class="block text-sm font-medium text-gray-700">Nama</label>
          <input type="text" class="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500" placeholder="Masukkan nama Anda">
        </div>
        <div>
          <label class="block text-sm font-medium text-gray-700">Email</label>
          <input type="email" class="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500" placeholder="Masukkan email Anda">
        </div>
        <div>
          <label class="block text-sm font-medium text-gray-700">Pesan</label>
          <textarea rows="4" class="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500" placeholder="Tulis pesan Anda"></textarea>
        </div>
        <button type="submit" class="bg-blue-600 text-white px-6 py-2 rounded hover:bg-blue-700 transition">
          Kirim Pesan
        </button>
      </form>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '@/components/layout/Layout.vue'
</script>