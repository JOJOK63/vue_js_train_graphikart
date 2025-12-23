<script setup>
import {ref, watch} from "vue";
import Answer from "./Answer.vue";

const props = defineProps({
  question: String,
  choices:
      {
        type: Array
      },
  answer: String
})

const emits = defineEmits([
  'incrementScore',
  'incrementIndex'
])

const choice = ref(null);
watch(() => props.question, () => {
  choice.value = null;
});

function compareResponse(userResponse) {
  if (props.answer === userResponse) {
    emits('incrementScore')
    emits('incrementIndex')
  } else {
    emits('incrementIndex')
  }
  choice.value = null
}

</script>

<template>
  <div class="flex flex-col gap-4">
    <h1>{{ question }}</h1>
    <Answer :choices="choices" v-model:choice="choice"
            @update:choice="compareResponse(props.answer, $event)"
    ></Answer>

  </div>
</template>

<style scoped>
</style>