<script setup>
const modelValue = defineModel() // Vue gère automatiquement le modèle pour nous
const emit = defineEmits()

function onColorInput(event) {
  emit('update:modelValue', event.target.value) // Mise à jour automatique de modelValue
}
</script>

<template>
  <h2>Enfant</h2>

  <input
      type="text"
      :value="modelValue"
      @input="onColorInput"
  />
</template>
