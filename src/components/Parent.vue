<script setup>
import {ref} from "vue";
import Enfant from "./Enfant.vue";

const color = ref("red");
</script>

<template>
  <h1>Parent</h1>
  <p :style="{ color: color }">Hello</p>

  <!-- v-model avec la syntaxe simplifiée -->
  <Enfant v-model="color"/>
</template>
