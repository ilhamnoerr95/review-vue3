<script setup lang="ts">
const props = defineProps({
  todos: {
    type: Array,
    required: true,
  },
})
const emit = defineEmits(['remove'])
</script>

<template>
  <ul>
    <li v-for="todo in props.todos" :key="todo.id">
      {{ todo.text }}
      <button @click="emit('remove', todo.id)">Remove</button>
    </li>
  </ul>
</template>
