<script setup>
import {ref, watch, watchEffect} from 'vue'
import {useTimer} from "./composable/useTimer.js";

const {time, reset} = useTimer()
const page = ref({
  title: ''
})

watchEffect(() => {
  document.title = page.value.title
})
</script>

<template>
  <h1>Watcheur / Observateur </h1>
  Temps écoulé : {{ time }}
  <button @click="reset">Reset</button>
  <input type="text" v-model="page.title">
</template>

<style scoped>

</style>