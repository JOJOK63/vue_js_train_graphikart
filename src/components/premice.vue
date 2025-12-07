<template>
  <div>
    <h1 v-html="firstname"></h1>
    <p :hidden="count < 10">{{ count }}</p>
    <button v-on:click="decrement">-</button>
    <button @click="increment">+</button>
    <button @click="sortMovies">Réorganiser</button>
    <div v-show="count > 2 && count < 5">valeur entre 2 et 5</div>
    <div v-if="count > 5">chiffre plus grand que 5</div>
    <div v-else>vous avez cliqué moins de 5 fois</div>
    <div>
      <ul>
        <li v-for="movie in movies" :key="movie">
          {{ movie }} <button @click="deleteMovie(movie)">delete</button>
        </li>
      </ul>
    </div>
    <hr />
    <div>
      <form action="" @submit.prevent="addMovie">
        <input type="text" placeholder="Nouveau film" v-model="movieName" />
        {{ movieName }}
        <button>ADD</button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const movies = ref(["matrix", "coucov", "allo", "coucou"]);
const movieName = ref("");
const firstname = "<span>Demo</span>";
const count = ref(0);
console.log(count);
function increment(e) {
  count.value++;
}

function decrement() {
  count.value--;
}

const deleteMovie = (movie) => {
  movies.value = movies.value.filter((m) => m != movie);
};

const sortMovies = () => {
  movies.value.sort((a, b) => (a > b ? 1 : -1));
  console.log("ok");
};

const addMovie = (event) => {
  movies.value.push(movieName.value);
  movieName.value = "";
};
</script>

<style></style>
