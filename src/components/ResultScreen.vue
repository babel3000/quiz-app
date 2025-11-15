<template>
  <div class="result">
    <h2>Quiz Completed!</h2>
    <p>
      You scored <strong>{{ score }}</strong> out of <strong>{{ total }}</strong
      >.
    </p>
    <button @click="$emit('restart')">Play Again</button>
  </div>
</template>

<script setup>
// eslint-disable-next-line
defineProps({
  score: { type: Number, required: true },
  total: { type: Number, required: true },
});
</script>

<style scoped>
.result {
  text-align: center;
  margin-top: 2rem;
}
button {
  margin-top: 1rem;
  padding: 0.6rem 1.2rem;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>
