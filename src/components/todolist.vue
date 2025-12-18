<template>
  <h1>Todo</h1>


  <form @submit.prevent="addTodo">
    <input type="text" v-model="newTodo"/> {{ newTodo }}
    <button type="submit"> clic</button>
    A faire <input type="checkbox" name="display-done-only" id="" v-model="onlyDone">
  </form>
  <div v-if="todolist.length === 0">
    pas de todo
  </div>

  <div v-else>
    <div v-for="todo in todolist" :key="todo.id">
      <ul v-show="!onlyDone || todo.completed"
          :style="{ display: 'flex' }"
          :class="{ done: todo.completed }">
        <li class="list-style">{{ todo.id }}</li>
        <li class="list-style">{{ todo.title }}</li>
        <li class="list-style">{{ todo.completed ? '✔️' : '❌' }}</li>
        <li class="list-style">{{ todo.date }}</li>
        <li><input type="checkbox" name="done" id="done" v-model="todo.completed">done</li>
      </ul>
    </div>
  </div>

</template>


<script setup>
import {ref} from "vue";

const todolist = ref([
  {
    id: 1,
    title: "faire des cases à cocher",
    completed: false,
    date: "29/05/1992",
  },
  {
    id: 2,
    title: "faire des trucs",
    completed: true,
    date: "29/05/1992",
  },
  {
    id: 3,
    title: "une nouvelle tache",
    completed: false,
    date: "29/05/1992",
  },
]);
const newTodo = ref("");
const onlyDone = ref(false);

function addTodo() {
  todolist.value.push({
    id: todolist.value.length + 1,
    title: newTodo.value,
    completed: false,
    date: new Date().toLocaleDateString(),
  })
  newTodo.value = "";
}
</script>

<style>
.done {
  text-decoration: line-through;
  opacity: 0.6;
}

.list-style {
  flex: 1;
}

</style>
