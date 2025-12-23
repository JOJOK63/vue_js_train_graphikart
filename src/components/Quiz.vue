<script setup>

import ProgressionBar from "./composable/quiz/ProgressionBar.vue";
import Question from "./composable/quiz/Question.vue";
import Score from "./composable/quiz/Score.vue"
import {ref, onMounted, customRef} from "vue";
import jsonData from "../assets/quiz.json";


const data = ref(jsonData);
const currentIndex = ref(0)
const score = ref(0);
const maxScore = data.value.questions.length;
const successMessage = data.value.success_message;
const failureMessage = data.value.failure_message;
console.log("data :", data.value)

function updateScore() {
  score.value += 1;
  console.log("on passe dans le update score" + score.value)
}

function updateCurrentIndex() {
  currentIndex.value += 1;
  console.log("on passe dans le update current index " + currentIndex.value)
}

</script>

<template>
  <div v-if="data && data.questions" class="w-full h-screen flex flex-col justify-items-start items-center gap-4">
    <h1 class="bg-red-300">{{ data.title }}</h1>
    <ProgressionBar :max="maxScore" :progression="currentIndex"></ProgressionBar>
    <div>
      <Question
          v-if="currentIndex < maxScore"
          :key="currentIndex"
          :question="data.questions[currentIndex].question"
          :choices="data.questions[currentIndex].choices"
          :answer="data.questions[currentIndex].correct_answer"
          @incrementScore="updateScore"
          @incrementIndex="updateCurrentIndex"
      >
      </Question>
    </div>
    <Score v-if="currentIndex == maxScore"
           :score="score"
           :max-score="maxScore"
           :success-message="successMessage"
           :failure-message="failureMessage"
    >
    </Score>
  </div>
</template>

<style scoped>

</style>