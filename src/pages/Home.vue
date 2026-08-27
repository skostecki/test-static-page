<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <main class="page">
    <h1>Vue Static Demo</h1>
    <p>Simple demo page built with Vue 3 and Vite.</p>
    <button type="button" @click="count++">
      Clicks: {{ count }}
    </button>
    <p class="nav">
      <RouterLink to="/about">About</RouterLink>
    </p>
  </main>
</template>
