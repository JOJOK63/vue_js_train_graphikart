<script setup>
import { ref } from "vue";
import Enfant from "./Enfant.vue";

const msg = ref("Hello");
const color = ref("red");
</script>

<template>
  <h1>Parent</h1>
  <p :style="{ color: color }">{{ msg }}</p>

  <!-- Deux v-model différents -->
  <Enfant
    v-model:messageValue="msg"
    v-model:colorValue="color"
  />
</template>
