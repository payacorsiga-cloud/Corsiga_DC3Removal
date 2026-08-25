<script setup>
import { ref } from 'vue'

const emit = defineEmits(['event-submitted'])

const participantName = ref('')
const studentId = ref('')
const event = ref('')
const attendanceType = ref('on-site')
const email = ref('')

function submit() {
  const info = {
    participantName: participantName.value,
    studentId: studentId.value,
    event: event.value,
    attendanceType: attendanceType.value,
    email: email.value
  }
  emit('event-submitted', info)
}
</script>

<template>
  <h1>College Registration Form</h1><br>

  <form @submit.prevent="submit">

    <label>Participant Name</label><br>
    <input v-model="participantName" type="text" placeholder="Enter participant name" required /><br>

    <label>Student ID</label><br>
    <input v-model="studentId" type="text" placeholder="Enter student ID" required /><br>

    <label>Event</label><br>
    <select v-model="event" required>
      <option value="" disabled>Select event</option>
      <option>IT Week</option>
      <option>Technology Summit</option>
      <option>Student Leadership Seminar</option>
    </select><br>

    <label>Attendance Type</label><br>
    <input id="on-site" type="radio" value="on-site" v-model="attendanceType" /> <label for="on-site">On-Site</label>
    <input id="online" type="radio" value="online" v-model="attendanceType" /> <label for="online">Online</label><br>

    <label>Email</label><br>
    <input v-model="email" type="email" placeholder="Enter email" required /><br>

    <button type="submit">Register for Event</button>

  </form>
</template>
