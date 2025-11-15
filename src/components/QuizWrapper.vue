<template>
  <div class="quiz-wrapper">
    <!-- Loading / error states -->
    <div v-if="loading" class="status">
      <p>Loading questions…</p>
    </div>

    <div v-else-if="error" class="status error">
      <p>❗ Oops – could not load the quiz.</p>
      <pre>{{ error }}</pre>
      <button @click="loadQuestions">Retry</button>
    </div>

    <!-- Normal quiz flow -->
    <div v-else>
      <QuestionCard
        v-if="!finished"
        :question="currentQuestion"
        @answered="handleAnswer"
      />

      <ResultWrapper
        v-else
        :score="score"
        :total="questions.length"
        @restart="resetQuiz"
      />
    </div>
  </div>
</template>

<script setup>
/* -------------------------------------------------
   Plain‑JS version – no TypeScript typings.
   Everything else (reactivity, lifecycle, fetch…) stays
   exactly the same.
   ------------------------------------------------- */
import { ref, computed, onMounted } from "vue";
import QuestionCard from "../components/QuestionCard.vue";
import ResultWrapper from "../components/ResultScreen.vue";

/* ------------------- Reactive state ------------------- */
const questions = ref([]); // will hold the fetched objects
const currentIndex = ref(0);
const score = ref(0);
const finished = ref(false);

const loading = ref(true); // true while we’re fetching
const error = ref(null); // holds any fetch‑error message

/* ------------------- Helper: Fisher‑Yates shuffle ----- */
function shuffle(arr) {
  const a = arr.slice();
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

/* ------------------- Load questions from the API ------ */
async function loadQuestions() {
  loading.value = true;
  error.value = null;

  try {
    const response = await fetch(
      "https://the-trivia-api.com/api/questions?limit=10"
    );

    if (!response.ok) {
      throw new Error(`HTTP ${response.status} – ${response.statusText}`);
    }

    const data = await response.json();

    /* The API returns objects shaped like:
       {
         category: "...",
         difficulty: "...",
         question: "...",
         correctAnswer: "...",
         incorrectAnswers: [...]
       }
       We massage them into the shape our components expect:
    */
    questions.value = data.map((item) => ({
      id: item.id ?? Math.random().toString(36).slice(2),
      text: item.question,
      options: shuffle([item.correctAnswer, ...item.incorrectAnswers]),
      answer: item.correctAnswer,
    }));
  } catch (e) {
    // `e` may be an Error or something else; guard against missing message
    error.value = e && e.message ? e.message : "Unknown error";
  } finally {
    loading.value = false;
  }
}

/* ------------------- Lifecycle ------------------------ */
onMounted(() => {
  loadQuestions();
});

/* ------------------- Computed & handlers ------------- */
const currentQuestion = computed(() => questions.value[currentIndex.value]);

function handleAnswer(selected) {
  if (selected === currentQuestion.value.answer) {
    score.value++;
  }

  if (currentIndex.value < questions.value.length - 1) {
    currentIndex.value++;
  } else {
    finished.value = true;
  }
}

function resetQuiz() {
  currentIndex.value = 0;
  score.value = 0;
  finished.value = false;
  loadQuestions(); // fetch a fresh batch when restarting
}
</script>

<style scoped>
.quiz-wrapper {
  max-width: 600px;
  margin: auto;
  padding: 1rem;
}

/* Simple status messages */
.status {
  text-align: center;
  margin-top: 2rem;
}
.error {
  color: #c00;
}
button {
  margin-top: 1rem;
  padding: 0.5rem 1rem;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>
