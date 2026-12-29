<script setup>
import { ref } from 'vue'

const count = ref(0)
const status = ref('Проект успешно задеплоен на GitHub Pages!')
</script>

<template>
  <main class="container">
    <h1>Vue 3 + Vite 🚀</h1>
    <p class="status">{{ status }}</p>
    
    <div class="card">
      <button @click="count++">Счетчик кликов: {{ count }}</button>
    </div>
  </main>
</template>

<style scoped>
.container {
  font-family: system-ui, -apple-system, sans-serif;
  max-width: 600px;
  margin: 80px auto;
  text-align: center;
  padding: 20px;
}
.status {
  color: #42b883;
  font-weight: 600;
  margin-bottom: 24px;
}
button {
  background-color: #42b883;
  color: white;
  border: none;
  padding: 12px 24px;
  font-size: 16px;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.2s;
}
button:hover {
  background-color: #33a06f;
}
</style>
