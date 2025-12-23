<script setup>
import {ref, onMounted} from "vue";

const quiz = ref(null)
const state = ref('loading')

onMounted(() => {
  fetch('/quiz.json')
      .then(r => {
        if (r.ok) {
          return r.json()
        }
        throw new Error('Impossible de récupérer le json')
      })
      .then(data => {
        quiz.value = data
        state.value = "idle"
      })
      .catch(e => {
            state.value = 'error'
          }
      )
})
</script>

<template>
  <div v-if="state === 'error'">
    <p>Impossible de charger le quiz</p>
  </div>
  <div v-else-if="state === 'loading'">
    <p>Chargement...</p>
  </div>
  <div v-else>
    {{ quiz }}
  </div>
</template>


<style scoped>

</style>