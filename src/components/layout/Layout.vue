<template>
  <div class="flex flex-col min-h-screen">
    <Header />
    <div class="flex flex-1 flex-col md:flex-row">
      <Sidebar />
      <main class="flex-1 p-6 bg-gray-50">
        <slot />
      </main>
    </div>
  </div>
</template>

<script setup>
import Header from './Header.vue'
import Sidebar from './Sidebar.vue'
</script>

<style scoped>
/* Style khusus layout */
</style>