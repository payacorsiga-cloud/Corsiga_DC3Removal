<script setup>
import { ref } from 'vue'
import EventDisplay from './components/EventDisplay.vue'

const props = defineProps(['name', 'course'])

const emit = defineEmits(['send'])

const email = ref('')
const age = ref('')
const address = ref('')

function sendData() {
  emit('send', {
    name: props.name,
    course: props.course,
    email: email.value,
    age: age.value,
    address: address.value
  })
}
</script>

<template>

  <h2>Child Component</h2>

  
  <h3>Name: {{ name }}</h3>
  <h3>Course: {{ course }}</h3>

  <input
    v-model="email"
    type="email"
    placeholder="Email"
  ><br>

  <input
    v-model="age"
    type="number"
    placeholder="Age"
  ><br>

  <input
    v-model="address"
    type="text"
    placeholder="Address"
  ><br>

  
  <button @click="sendData">
    Send to Parent
  </button>

</template>