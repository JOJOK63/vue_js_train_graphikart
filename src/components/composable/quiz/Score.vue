<script setup>

defineProps({
  score: Number,
  maxScore: Number,
  currentIndex: Number,
  successMessage: String,
  failureMessage: String,
})
</script>

<template>
  <p> Votre score est de {{ score }}/{{ maxScore }}</p>

  <p v-if="score === maxScore">{{ successMessage }}</p>
  <p v-else>{{ failureMessage }}</p>
</template>

<style scoped>

</style>