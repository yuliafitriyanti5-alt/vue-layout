<template>
  <Layout>
    <div class="bg-white rounded-lg shadow p-6">
      <h2 class="text-3xl font-bold text-gray-800 mb-4">ℹ️ About Page</h2>
      <p class="text-gray-600 mb-4">Ini adalah halaman About dari aplikasi Vue 3.</p>
      <div class="bg-yellow-50 border-l-4 border-yellow-400 p-4">
        <p class="text-yellow-700">
          <strong>Info:</strong> Aplikasi ini menggunakan Vue 3 + Tailwind CSS.
        </p>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '@/components/layout/Layout.vue'
</script>