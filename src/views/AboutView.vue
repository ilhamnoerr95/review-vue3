<script setup lang="ts">
import { ref, computed, watch, onMounted, onBeforeMount } from 'vue'
import TodoInput from '@/components/TodoInput.vue'
import TodoList from '@/components/TodoList.vue'

// reactive state
const todos = ref<{ id: number; text: string; done: boolean }[]>([])
const loading = ref<boolean>(true)
const counter = ref<number>(0)

// computed property
const totalTodos = computed(() => todos.value.length)

// method
const addTodo = (todo: string) => {
  todos.value.push({
    id: Date.now(),
    text: todo,
    done: false,
  })
}

const removeTodo = (id: number) => {
  todos.value = todos.value.filter((t) => t.id !== id)
}

// watwch side effect
watch(
  todos,
  (newTodos) => {
    console.log('Todos updated:', newTodos)
  },
  { deep: true },
)

onBeforeMount(() => {
  console.log('Component is about to mount, initializing data...')
})
// lifescypcle
onMounted(() => {
  console.log('Component mounted, fetching initial todos...')
  // Simulate fetching data
  setTimeout(() => {
    todos.value = [
      { id: 1, text: 'Learn Vue 3', done: false },
      { id: 2, text: 'Build a todo app', done: false },
      { id: 3, text: 'Master Composition API', done: false },
    ]
    // loading selesai setelah data di-fetch
    loading.value = false
  }, 1000)
})
</script>

<template>
  <div style="padding: 20px">
    <h1>VUE 3 Mini Core Project</h1>
    <p>Counter: {{ counter }}</p>
    <button @click="counter++">+</button>
    <hr />

    <TodoInput @add="addTodo" />

    <div v-if="loading">Loading...</div>
    <TodoList v-else :todos="todos" @remove="removeTodo" />
    <p>Total Todos: {{ totalTodos }}</p>
  </div>
</template>

<style>
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    align-items: center;
  }
}
</style>
