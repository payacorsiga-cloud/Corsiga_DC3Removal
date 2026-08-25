<script setup>
const props = defineProps({ registrationData: Object })
</script>

<template>
  <div>
    <div v-if="props.registrationData">
      {{ props.registrationData.participantName }} —
      {{ props.registrationData.studentId }} —
      {{ props.registrationData.event }} —
      {{ props.registrationData.attendanceType }} —
      {{ props.registrationData.email }}
    </div>
    <div v-else>No registration submitted.</div>
  </div>
</template>
