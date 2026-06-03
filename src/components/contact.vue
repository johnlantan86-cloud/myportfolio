<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const message = ref('')
const status = ref('')
const statusType = ref('')

const recipient = 'ndashimyejohn82@gmail.com'

const validateEmail = (value) => {
  const pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  return pattern.test(value)
}

const submitForm = () => {
  status.value = ''
  statusType.value = ''

  if (!name.value.trim() || !email.value.trim() || !message.value.trim()) {
    status.value = 'Please fill in all fields.'
    statusType.value = 'error'
    return
  }

  if (!validateEmail(email.value)) {
    status.value = 'Please enter a valid email address.'
    statusType.value = 'error'
    return
  }

  const subject = encodeURIComponent(`Portfolio contact from ${name.value}`)
  const body = encodeURIComponent(
    `Name: ${name.value}\nEmail: ${email.value}\n\n${message.value}`
  )
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl
  status.value = 'Your email client is opening. If it does not, please use the email address above.'
  statusType.value = 'success'
}
</script>

<template>

<section id="contact" class="contact">

<div class="title">
  <h1>Contact Me</h1>
</div>

<div class="contactcontainer">

<div class="left">

<h2>
Let's Work Together
</h2>

<p>
Feel free to contact me for collaborations,
projects, or opportunities.
</p>

<div class="info">

<p>Email: ndashimyejohn82@gmail.com</p>
<p>GitHub: github.com/john</p>
<p>Location: Rwanda</p>

</div>

</div>

<div class="right">

<form @submit.prevent="submitForm">

<input
 v-model="name"
 type="text"
 placeholder="Your Name"
>

<input
 v-model="email"
 type="email"
 placeholder="Your Email"
>

<textarea
 v-model="message"
 placeholder="Your Message"
></textarea>

<button type="submit">
Send Message
</button>

<div v-if="status" :class="['form-status', statusType]">
  {{ status }}
</div>

</form>

</div>

</div>

</section>

</template>

<style scoped>

.contact{
  min-height:100vh;
  padding:100px 10%;
}

.title{
  text-align:center;
  margin-bottom:70px;
}

.title h1{
  font-size:50px;
  color:#38bdf8;
}

.contactcontainer{
  display:flex;
  gap:50px;
}

.left{
  flex:1;
}

.left h2{
  font-size:40px;
  margin-bottom:20px;
}

.left p{
  line-height:1.8;
  color:#cbd5e1;
}

.info{
  margin-top:30px;
}

.info p{
  margin-bottom:15px;
}

.right{
  flex:1;
}

form{
  display:flex;
  flex-direction:column;
  gap:20px;
}

input,
textarea{
  padding:20px;
  border:none;
  border-radius:10px;
  background:#1e293b;
  color:white;
  font-size:16px;
}

textarea{
  height:200px;
  resize:none;
}

button{
  padding:18px;
  border:none;
  border-radius:10px;
  background:#38bdf8;
  color:white;
  cursor:pointer;
  font-size:18px;
}

.form-status{
  padding:15px 20px;
  border-radius:10px;
  font-size:15px;
  line-height:1.5;
}

.form-status.error{
  background:#fef2f2;
  color:#b91c1c;
}

.form-status.success{
  background:#ecfccb;
  color:#15803d;
}

</style>