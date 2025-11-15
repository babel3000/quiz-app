<template>
  <div id="app">
    <h1>Vue Quiz</h1>
    <QuizWrapper />
  </div>
</template>

<script setup>
import QuizWrapper from "@/components/QuizWrapper.vue";
</script>

<style scoped>
#app {
  max-width: 600px;
  margin: auto;
  padding: 2rem;
}
</style>
