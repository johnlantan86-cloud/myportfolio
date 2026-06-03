<template>

<section id="skills" class="skills">

<div class="title">
  <h1>Skills</h1>
</div>

<div class="skillscontainer">

<div class="skillcard">

<h2>Frontend</h2>

<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
  <li>Vue.js</li>
</ul>

</div>

<div class="skillcard">

<h2>Tools</h2>

<ul>
  <li>Git</li>
  <li>GitHub</li>
  <li>VS Code</li>
  <li>Vite</li>
</ul>

</div>

<div class="skillcard">

<h2>Design</h2>

<ul>
  <li>Responsive Design</li>
  <li>UI/UX Basics</li>
  <li>Animations</li>
  <li>Layouts</li>
</ul>

</div>

</div>

</section>

</template>

<style scoped>

.skills{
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

.skillscontainer{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:30px;
}

.skillcard{
  background:#1e293b;
  padding:40px;
  border-radius:20px;
  transition:0.3s;
}

.skillcard:hover{
  transform:translateY(-10px);
}

.skillcard h2{
  margin-bottom:30px;
  color:#38bdf8;
}

.skillcard ul{
  list-style:none;
}

.skillcard li{
  margin-bottom:15px;
  font-size:18px;
  color:#cbd5e1;
}

</style>