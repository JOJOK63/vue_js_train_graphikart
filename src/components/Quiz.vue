<script setup>

import ProgressionBar from "./composable/quiz/ProgressionBar.vue";
import Question from "./composable/quiz/Question.vue";
import {ref, onMounted} from "vue";
import jsonData from "../assets/quiz.json";

const data = ref(null);
const questions = ref([])
const currentIndex = ref(0)
const score = ref(0);
data.value = jsonData;
console.log("data value =", data.value);
questions.value = jsonData.questions;
console.log(questions.value)
</script>

<template>
  <div class="w-full h-screen flex flex-col justify-items-start items-center gap-4">
    <h1 class="bg-red-300">{{ data.title }}</h1>
    <ProgressionBar></ProgressionBar>
    <div>
      <Question :question="questions[currentIndex].question" :answers="questions[currentIndex].choices"></Question>
    </div>
  </div>
</template>

<style scoped>

</style>