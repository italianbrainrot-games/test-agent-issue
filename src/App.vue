<script setup>
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
  <div class="min-h-screen bg-gray-100 flex flex-col items-center justify-center p-4">
    <div class="flex space-x-8 mb-8">
      <a href="https://vite.dev" target="_blank" class="hover:scale-110 transition-transform">
        <img src="/vite.svg" class="w-32 h-32 drop-shadow-lg" alt="Vite logo" />
      </a>
      <a href="https://vuejs.org/" target="_blank" class="hover:scale-110 transition-transform">
        <img src="./assets/vue.svg" class="w-32 h-32 drop-shadow-lg" alt="Vue logo" />
      </a>
    </div>
    <div class="bg-white p-8 rounded-xl shadow-xl text-center">
      <h1 class="text-4xl font-bold text-gray-800 mb-4">Vue 3 + Tailwind CSS</h1>
      <HelloWorld msg="Vite + Vue" />
    </div>
  </div>
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
