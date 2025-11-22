<script setup>
import { ref, onMounted } from 'vue'
import TodoList from './components/TodoList.vue'
</script>

<template>
  <div class="app">
    <h1>TODO List 应用</h1>
    <TodoList />
  </div>
</template>

<style scoped>
.app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
}
</style>