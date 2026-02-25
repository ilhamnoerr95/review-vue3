<script setup lang="ts">
import { ref } from 'vue'

// props
const emit = defineEmits(['add'])
const text = ref<string>('')

const submit = () => {
  if (!text.value) return
  emit('add', text.value)
  text.value = ''
}
</script>

<template>
  <div class="input-wrapper">
    <input v-model="text" @keyup.enter="submit" type="text" placeholder="Add a new todo..." />
    <button @click="submit">Add</button>
  </div>
</template>
