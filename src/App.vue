<script setup>
import { ref } from 'vue'
import EventForm from './components/EventForm.vue'
import EventDisplay from './components/EventDisplay.vue'

const registrationData = ref(null)

function handleRegistration(info) {
  registrationData.value = info
}
</script>

<template>
  
  <EventForm @event-submitted="handleRegistration" />

  <EventDisplay :registrationData="registrationData" />
</template>