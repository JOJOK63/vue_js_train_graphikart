<script setup>
const props = defineProps({
  messageValue: String,    // pour le message
  colorValue: String     // pour la couleur
})

const emit = defineEmits([
  'update:messageValue',   // pour message
  'update:colorValue'    // pour couleur
])

function onMessageInput(event) {
  emit('update:messageValue', event.target.value)
}

function onColorInput(event) {
  emit('update:colorValue', event.target.value)
}
</script>

<template>
  <h2>Enfant</h2>
  <input
    type="text"
    :value="messageValue"
    placeholder="Message"
    @input="onMessageInput"
  />
  <input
    type="text"
    :value="colorValue"
    placeholder="Couleur"
    @input="onColorInput"
  />
</template>

<style scoped>
input {
  display: block;
  margin-bottom: 10px;
}
</style>
