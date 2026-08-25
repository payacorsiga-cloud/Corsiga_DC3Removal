<script setup>
const props = defineProps({
  registrationData: { type: Object, default: null }
})
</script>

<template>
  <section>
    <h2>Event Registered</h2>

    <div v-if="registrationData">
      <p><strong>Participant Name:</strong> {{ registrationData.participantName }}</p>
      <p><strong>Student ID:</strong> {{ registrationData.studentId }}</p>
      <p><strong>Event:</strong> {{ registrationData.event }}</p>
      <p><strong>Attendance:</strong> {{ registrationData.attendanceType }}</p>
      <p><strong>Email:</strong> {{ registrationData.email }}</p>
    </div>

    <div v-else>
      <p>No registration submitted.</p>
    </div>
  </section>
</template>
