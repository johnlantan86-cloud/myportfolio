<template>

<section id="about" class="about">

<div class="title">
  <h1>About Me</h1>
</div>

<div class="aboutcontent">

<div class="left">

<h2>
Creative Frontend Developer
</h2>

<p>
I am passionate about building modern and interactive web experiences
that solve real-world problems. I enjoy combining creativity with
technology to create websites that are both beautiful and functional.
</p>

<p>
My goal is to develop impactful digital solutions while continuously
improving my skills in frontend development, UI design, and web
technologies.
</p>

</div>

<div class="right">

<div class="card">
  <h1>2+</h1>
  <p>Projects Built</p>
</div>

<div class="card">
  <h1>Vue</h1>
  <p>Main Framework</p>
</div>

<div class="card">
  <h1>Creative</h1>
  <p>Problem Solver</p>
</div>

</div>

</div>

</section>

</template>

<style scoped>

.about{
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

.aboutcontent{
  display:flex;
  gap:50px;
  align-items:center;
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
  margin-bottom:20px;
  font-size:18px;
  color:#cbd5e1;
}

.right{
  flex:1;
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:20px;
}

.card{
  background:#1e293b;
  padding:40px;
  border-radius:20px;
  text-align:center;
  transition:0.3s;
}

.card:hover{
  transform:translateY(-10px);
}

.card h1{
  color:#38bdf8;
  font-size:40px;
  margin-bottom:10px;
}

</style>