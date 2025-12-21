<template>
  <h1>Todo</h1>
  <button @click="showTimer = !showTimer"> Afficher / masquer</button>
  <Timer v-if="showTimer"/>
  <form @submit.prevent="addTodo">
    <input type="text" v-model="newTodo"/> {{ newTodo }}
    <button type="submit"> clic</button>
    A faire <input type="checkbox" name="display-done-only" id="" v-model="onlyDone">
  </form>
  <div v-if="todolist.length === 0">
    pas de todo
  </div>

  <div v-else>
    <div v-for="todo in sortedTodos" :key="todo.id">
      <ul :style="{ display: 'flex' }"
          :class="{ done: todo.completed }">
        <li class="list-style">{{ todo.id }}</li>
        <Checkbox :label="todo.title" v-model="todo.completed"/>
      </ul>
    </div>
  </div>
  <p v-if="remainingTodos > 0">
    {{ remainingTodos }} tâche{{ remainingTodos > 1 ? 's' : '' }} à faire
  </p>

</template>


<script setup>
import {computed, onMounted, onUnmounted, ref} from "vue";
import Checkbox from "./Checkbox.vue";
import Timer from "./Timer.vue";

const todolist = ref([]);
const newTodo = ref("");
const onlyDone = ref(false);
const showTimer = ref(true);

onMounted(() => {
  fetch('https://jsonplaceholder.typicode.com/todos')
      .then(r => r.json())
      .then(v => todolist.value = v.map(todo => ({...todo, date: todo.id})))
})

function addTodo() {
  todolist.value.push({
    id: todolist.value.length + 1,
    title: newTodo.value,
    completed: false,
    date: new Date().toLocaleDateString(),
  })
  newTodo.value = "";
}

const sortedTodos = computed(() => {
  const sortedTodos = todolist.value.toSorted((a, b) => a.completed > b.completed ? 1 : -1)
  if (onlyDone.value === true) {
    return sortedTodos.filter(t => t.completed === false)
  }
  return sortedTodos
})

const remainingTodos = computed(() => {
  return todolist.value.filter(t => t.completed === false).length
})

</script>

<style>
.done {
  text-decoration: line-through;
  opacity: 0.6;
}

.list-style {
}

</style>
