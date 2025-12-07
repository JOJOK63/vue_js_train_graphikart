<template>
  <h1>todolist</h1>
  <div class="option-bar">
    <form v-on:submit.prevent="addTask">
      <input type="text" v-model="newTask" placeholder="nouvelle tâche" />
      {{ newTask }}
      <button>add</button>
    </form>
    <div>
      <input type="checkbox" />
    </div>
  </div>
  <div>
    <div v-if="todolist.length > 0" v-for="task in todolist" :key="task.title">
      <ul class="list-line"">
        <li>{{ task.title }}</li>
        <li>{{ task.completed }}</li>
        <li>{{ task.date }}</li>
        <input type="checkbox" :checked="setDone"/>
      </ul>
    </div>
    <div v-else>Aucune tâche à réaliser</div>
  </div>
</template>

<script setup>
import { ref } from "vue";

var todolist = ref([
  {
    title: "faire des cases à cocher",
    completed: false,
    date: 29051992,
  },
  {
    title: "faire des trucs",
    completed: true,
    date: 29051992,
  },
  {
    title: "une nouvelle tache",
    completed: false,
    date: 29051992,
  },
]);

var newTask = ref("");
const isDone = true;

const addTask = () => {
  console.log(newTask);
  console.log(todolist);
  todolist.value.push({
    title: newTask.value,
    completed: false,
    date: Date.now(),
  });
  newTask.value = "";
};

</script>

<style>
.option-bar {
  display: flex;
  justify-content: space-around;
  background-color: red;
}

.list-line {
  display: flex;
  justify-content: space-between;
  list-style: none;
  flex: 1;
}
.todo-done {
  text-decoration: line-through;
}
</style>
