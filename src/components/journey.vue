<template>

<section id="journey" class="journey">

<div class="title">
  <h1>My Journey</h1>
</div>

<div class="timeline">

<div class="timelineitem">

<div class="circle"></div>

<div class="content">
  <h2>Started Frontend Development</h2>

  <p>
    Began learning HTML, CSS, and JavaScript while exploring
    how websites and user interfaces work.
  </p>
</div>

</div>

<div class="timelineitem">

<div class="circle"></div>

<div class="content">
  <h2>Learned Vue.js</h2>

  <p>
    Started building interactive applications using Vue.js,
    reusable components, and routing systems.
  </p>
</div>

</div>

<div class="timelineitem">

<div class="circle"></div>

<div class="content">
  <h2>Built Tembera u Rwanda</h2>

  <p>
    Developed a tourism platform focused on showcasing
    Rwanda’s tourism experiences and destinations.
  </p>
</div>

</div>

<div class="timelineitem">

<div class="circle"></div>

<div class="content">
  <h2>Developing E-Commerce Platform</h2>

  <p>
    Currently building a scalable e-commerce system with
    modern frontend architecture and responsive UI.
  </p>
</div>

</div>

</div>

</section>

</template>

<style scoped>

.journey{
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

.timeline{
  position:relative;
  max-width:800px;
  margin:auto;
}

.timeline::before{
  content:'';
  position:absolute;
  left:20px;
  top:0;
  width:4px;
  height:100%;
  background:#38bdf8;
}

.timelineitem{
  position:relative;
  padding-left:70px;
  margin-bottom:60px;
}

.circle{
  width:20px;
  height:20px;
  background:#38bdf8;
  border-radius:50%;
  position:absolute;
  left:12px;
  top:10px;
}

.content{
  background:#1e293b;
  padding:30px;
  border-radius:20px;
}

.content h2{
  margin-bottom:15px;
}

.content p{
  color:#cbd5e1;
  line-height:1.7;
}

</style>