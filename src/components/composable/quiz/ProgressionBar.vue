<script setup>
import {computed} from "vue";


const props = defineProps({
  progression: Number,
  max: Number
})
const percent = computed(() => {
  if (props.max === 0) return 0
  return Math.round((props.progression / props.max) * 100)
})
</script>

<template>
  <div class="flex gap-4">
    <label for="question"> Progression:</label>
    <progress id="question" :max="max" :value="progression"/>
    <span>{{ percent }}%</span>
    <p></p>
  </div>
</template>

<style scoped>

</style>