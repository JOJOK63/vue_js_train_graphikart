<script setup>

import Answer from "./Answer.vue";

const props = defineProps({
  question: String,
  answers: []
})

</script>

<template>
  <div class="flex flex-col gap-4">
    <h1>{{ question }}</h1>
    <Answer :answers="answers"></Answer>
    <div class="self-center">
      <button class="w-auto h-auto  uppercase bg-amber-100 p-2">valider</button>
    </div>
  </div>
</template>

<style scoped>
</style>