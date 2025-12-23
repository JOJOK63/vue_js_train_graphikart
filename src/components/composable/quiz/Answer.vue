<script setup>
import {ref, watch} from "vue";

const props = defineProps({
  choices:
      {
        type: Array,
      },
  choice: String
})


const emit = defineEmits([
  'update:choice'
])

const radioChoice = ref(props.choice);

function validateChoice() {
  emit("update:choice", radioChoice.value)
}

watch(() => props.choice, (newVal) => {
  radioChoice.value = newVal;
});

</script>

<template>
  <div v-for="(answer, index) in choices" :key="index" class="flex items-center gap-2">
    <input type="radio" :id="`answer-${index}`" :value='answer' v-model="radioChoice">
    <label :for="`answer-${index}`">{{ answer }}</label>
  </div>
  <div class="self-center">
    <button
        :disabled="!radioChoice"
        :class="[
    'w-auto h-auto uppercase p-2',
    radioChoice ? 'bg-amber-100 hover:bg-amber-200 cursor-pointer' : 'bg-gray-300 text-gray-500 cursor-not-allowed'
  ]"
        @click="validateChoice">
      valider
    </button>
  </div>
</template>

<style scoped>

</style>