<script setup>
defineProps({
  answers: [],
  checked: false
})
</script>

<template>
  <div v-for="answer in answers" class="flex items-center gap-2">
    <input type="radio" name="answer" id="answer">
    <label for="answer">{{ answer }}</label>
  </div>
</template>

<style scoped>

</style>