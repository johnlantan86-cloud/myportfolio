<script setup>
import heroImage from '../assets/11321IMGm.png'
</script>

<template>

<section id="hero" class="hero">

<div class="left">

<h1>
Hi, I'm John
</h1>

<h2>
Frontend Developer
</h2>

<p>
I build modern interactive websites using Vue.js and JavaScript.
</p>

<div class="buttons">

<a href="#projects" class="viewbtn">View Projects</a>

<a href="#contact" class="contactbtn">Contact Me</a>

</div>

</div>

<div class="right">

<img
  :src="heroImage"
  alt="Profile photo"
>

</div>

</section>

</template>

<style scoped>

.hero{
  min-height:100vh;
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:0 10%;
  gap:50px;
}

.left{
  flex:1;
}

.left h1{
  font-size:70px;
}

.left h2{
  font-size:40px;
  color:#38bdf8;
  margin:10px 0;
}

.left p{
  font-size:20px;
  margin-top:20px;
  line-height:1.7;
}

.buttons{
  margin-top:30px;
  display:flex;
  gap:20px;
}

/* style anchors inside .buttons like buttons */
.buttons a, .buttons button{
  display:inline-block;
  padding:15px 30px;
  border:none;
  cursor:pointer;
  background:#38bdf8;
  color:white;
  border-radius:10px;
  font-size:16px;
  text-decoration:none;
}

.contactbtn{
  background:transparent;
  border:2px solid #38bdf8;
}

.right img{
  width:400px;
}

</style>