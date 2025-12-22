<script setup>
import {ref} from 'vue';

const percent = ref(50);
</script>

<template>
  <div class="flex gap-4">
    <label for="question"> Question :</label>
    <progress id="question" max="100" :value="percent"/>
    <span>{{ percent }}</span>
    <p></p>
  </div>
</template>

<style scoped>

</style>