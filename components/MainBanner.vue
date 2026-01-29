<template>
  <section class="bg-color-motion text-white py-24">
    <div class="container mx-auto px-4 text-center">
      <h1 class="text-5xl font-bold mb-4">Bem-vindo à Nossa Landing Page</h1>
      <p class="text-xl mb-8">Crie experiências incríveis com Vue.js, Vite e Tailwind CSS</p>
        <NuxtLink 
          :to="{ path: '/contato', query: { origem: 'banner' } }"
          class="bg-green-800 text-white px-8 py-3 rounded-full font-semibold hover:bg-yellow-700 transition duration-200 inline-block"
        >
          Entre em Contato
        </NuxtLink>
    </div>
  </section>
</template>

<script setup>
// Componente sem lógica adicional por enquanto
</script>

<style scoped>
 .bg-color-motion {
   @apply bg-gradient-to-r from-yellow-500 via-yellow-600 to-yellow-700;
   background-size: 200% 200%;
   animation: gradientShift 5s ease infinite;
 }
 @keyframes gradientShift {
   0% { background-position: 0% 50%; }
   50% { background-position: 100% 50%; }
   100% { background-position: 0% 50%; }
 }
</style>
