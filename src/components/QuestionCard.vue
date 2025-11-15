<template>
  <div class="card">
    <h2>{{ props.question.text }}</h2>

    <ul>
      <li v-for="opt in props.question.options" :key="opt">
        <!-- Disable the button once an answer has been chosen -->
        <button @click="select(opt)" :disabled="answered" class="option-btn">
          {{ opt }}
        </button>
      </li>
    </ul>

    <!-- Show immediate feedback -->
    <p v-if="feedback" class="feedback">{{ feedback }}</p>
  </div>
</template>

<script setup>
/* -------------------------------------------------
   Plain‑JS version – no `lang="ts"` and no type
   annotations. Everything works with Vue’s
   runtime prop validation.
   ------------------------------------------------- */
import { ref } from "vue";

/* ------------------- Props ---------------------- */
// eslint-disable-next-line
const props = defineProps({
  // The parent passes an object shaped like:
  // { text: String, options: Array, answer: String }
  question: {
    type: Object,
    required: true,
    validator(q) {
      // Very light runtime check – ensures the three keys exist
      return (
        typeof q.text === "string" &&
        Array.isArray(q.options) &&
        typeof q.answer === "string"
      );
    },
  },
});

/* ------------------- Emits ---------------------- */
// eslint-disable-next-line
const emit = defineEmits(["answered"]);

/* ------------------- Local state ---------------- */
const answered = ref(false); // disables buttons after a pick
const feedback = ref(""); // “✅ Correct!” or “❌ Wrong …”

/* ------------------- Click handler ------------- */
function select(option) {
  if (answered.value) return; // safety guard

  answered.value = true;

  const isCorrect = option === props.question.answer;
  feedback.value = isCorrect
    ? "✅ Correct!"
    : `❌ Wrong – the answer was "${props.question.answer}"`;

  // Show feedback briefly, then tell the parent to load the next question
  setTimeout(() => {
    emit("answered", option);

    // Reset UI for the next round (parent will replace the question data)
    answered.value = false;
    feedback.value = "";
  }, 1200);
}
</script>

<style scoped>
.card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 1.5rem;
  background: #fff;
}

/* Buttons look clickable but become inert after an answer */
.option-btn {
  width: 100%;
  margin: 0.3rem 0;
  padding: 0.6rem;
  border: 1px solid #aaa;
  border-radius: 4px;
  background: #f9f9f9;
  cursor: pointer;
  transition: background 0.2s;
}
.option-btn:hover:not(:disabled) {
  background: #eaeaea;
}
.option-btn:disabled {
  opacity: 0.6;
  cursor: default;
}

/* Simple feedback styling */
.feedback {
  margin-top: 0.8rem;
  font-weight: 500;
}
</style>
