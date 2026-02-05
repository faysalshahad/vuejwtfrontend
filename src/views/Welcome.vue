<template>
  <div>
    <h2>Welcome Page</h2>
    <p>{{ message }}</p>
  </div>
</template>

<script setup>
import axios from 'axios'
import { ref, onMounted } from 'vue'

const message = ref('')

onMounted(async () => {
//   const res = await axios.get('http://localhost:8082/api/welcome', {
 const res = await axios.get('http://localhost:8081/auth/welcome', {
    headers: {
      Authorization: `Bearer ${localStorage.getItem('token')}`
    }
  })

  message.value = res.data
})
</script>
