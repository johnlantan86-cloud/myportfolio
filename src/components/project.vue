<script setup>

import ProjectCard from './projectcards.vue'

const projects = [

{
  title:'Tembera u Rwanda',
  description:'A tourism platform showcasing Rwanda’s beauty, national parks, tourism destinations, and travel experiences through a modern interactive interface.',
  image:'https://images.unsplash.com/photo-1516026672322-bc52d61a55d5',
  tech:['Vue.js','CSS','JavaScript'],
  demoUrl: 'https://internership-home-work-1-1.onrender.com',
  githubUrl: ''
},

{
  title:'E-Commerce Platform',
  description:'A modern e-commerce website with product listings, shopping cart functionality, responsive layouts, and interactive user experience.',
  image:'https://images.unsplash.com/photo-1556740749-887f6717d7e4',
  tech:['Vue.js','CSS','JavaScript'],
  demoUrl: 'https://ecourmours.onrender.com'
}

]

</script>

<template>

<section id="projects" class="projects">

<div class="title">
  <h1>Projects</h1>
</div>

<div class="projectscontainer">

<ProjectCard

v-for="project in projects"
:key="project.title"

:title="project.title"
:description="project.description"
:image="project.image"
:tech="project.tech"
:demoUrl="project.demoUrl"
:githubUrl="project.githubUrl"

/>

</div>

</section>

</template>

<style scoped>

.projects{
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

.projectscontainer{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(350px,1fr));
  gap:40px;
}

</style>
