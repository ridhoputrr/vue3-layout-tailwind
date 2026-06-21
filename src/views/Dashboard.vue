<template>
  <Layout>
    <h2 class="text-2xl font-semibold mb-6">Dashboard</h2>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
      <div class="bg-white p-5 rounded-lg shadow">
        <h3 class="text-gray-500">Total Pengguna</h3>
        <p class="text-3xl font-bold text-blue-600">120</p>
      </div>

      <div class="bg-white p-5 rounded-lg shadow">
        <h3 class="text-gray-500">Halaman Aktif</h3>
        <p class="text-3xl font-bold text-green-600">4</p>
      </div>

      <div class="bg-white p-5 rounded-lg shadow">
        <h3 class="text-gray-500">Status</h3>
        <p class="text-3xl font-bold text-purple-600">Online</p>
      </div>
    </div>

    <div class="bg-white p-6 rounded-lg shadow">
      <h3 class="text-xl font-semibold mb-3">Informasi Praktikum</h3>
      <p class="text-gray-700">
        Halaman dashboard ini merupakan pengembangan dari praktikum layout Vue 3.
        Tampilan dibuat responsif menggunakan Tailwind CSS.
      </p>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '../components/Layout.vue'
</script>