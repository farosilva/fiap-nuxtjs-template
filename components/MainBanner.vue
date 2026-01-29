<template>
  <section class="bg-[#856412] text-white py-24">
    <div class="container mx-auto px-4 text-center">
      <h1 class="text-5xl font-bold mb-4">Bem-vindo à Nossa Landing Page</h1>
      <p class="text-xl mb-8">Crie experiências incríveis com Vue.js, Vite e Tailwind CSS</p>
        <NuxtLink 
          :to="{ path: '/contato', query: { origem: 'banner' } }"
          class="bg-yellow-600 text-white px-8 py-3 rounded-full font-semibold hover:bg-yellow-700 transition duration-200 inline-block"
        >
          Entre em Contato
        </NuxtLink>
    </div>
  </section>
</template>

<script setup>
// Componente sem lógica adicional por enquanto
</script>

<style scoped></style>
