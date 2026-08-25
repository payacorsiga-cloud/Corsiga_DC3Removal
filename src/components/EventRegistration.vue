<script setup>
import { ref } from 'vue'

const emit = defineEmits(['event-submitted'])

const participantName = ref('')
const studentId = ref('')
const event = ref('')
const attendanceType = ref('on-site')
const email = ref('')

function submit() {
  emit('event-submitted', {
    participantName: participantName.value,
    studentId: studentId.value,
    event: event.value,
    attendanceType: attendanceType.value,
    email: email.value
  })
  alert('Registration Submitted!')
  console.log(participantName.value, studentId.value, event.value, attendanceType.value, email.value)
}
</script>

<template>
  <h1>College Registration Form</h1><br>

  <form @submit.prevent="submit">

    <label>Participant Name</label><br>
    <input
      v-model="participantName"
      type="text"
      placeholder="Enter participant name"
      required
    ><br>

    <label>Student ID</label><br>
    <input
      v-model="studentId"
      type="text"
      placeholder="Enter student ID"
      required
    ><br>

    <label>Event</label><br>
    <select v-model="event" required>
      <option>IT Week</option>
      <option>Technology Summit</option>
      <option>Student Leadership Seminar</option>
    </select><br>

    <label>Attendance Type</label><br
    <input type="radio" id="on-site" value="on-site" v-model="attendanceType">
    <label for="on-site">On-Site</label>
    <input type="radio" id="online" value="online" v-model="attendanceType">
    <label for="online">Online</label><br>

    <label>Email</label><br>
    <input
      v-model="email"
      type="email"
      placeholder="Enter email"
      required
    ><br>

    <button>Register for Event</button>

  </form>

  <h3>Participant Name: {{ participantName }}</h3>
  <h3>Student ID: {{ studentId }}</h3>
  <h3>Event: {{ event }}</h3>
  <h3>Attendance Type: {{ attendanceType }}</h3>
  <h3>Email: {{ email }}</h3>
</template>