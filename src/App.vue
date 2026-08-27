<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <main class="page">
    <h1>Static Page Test</h1>
    <p>A minimal Vue 3 + Vite static page.</p>
    <button type="button" @click="count++">
      Clicked {{ count }} times
    </button>
  </main>
</template>
