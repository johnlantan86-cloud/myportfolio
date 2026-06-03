<template>

<nav class="navbar">

<div class="logo">
  John.dev
</div>

<div
class="menu"
@click="showmenu = !showmenu"
>
☰
</div>

<ul
class="navlinks"
:class="{active:showmenu}"
>

<li><a href="#hero">Home</a></li>
<li><a href="#about">About</a></li>
<li><a href="#skills">Skills</a></li>
<li><a href="#projects">Projects</a></li>
<li><a href="#contact">Contact</a></li>

</ul>

</nav>

</template>
<style scoped>

.navbar{
  width:100%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:20px 10%;
  position:fixed;
  top:0;
  background:#0f172a;
  z-index:1000;
}

.logo{
  font-size:24px;
  font-weight:bold;
  color:#38bdf8;
}

.navlinks{
  display:flex;
  gap:30px;
  list-style:none;
}

.navlinks a{
  text-decoration:none;
  color:white;
  transition:0.3s;
}

.navlinks a:hover{
  color:#38bdf8;
}
.menu{
  display:none;
  font-size:30px;
  cursor:pointer;
}

@media(max-width:900px){

.menu{
  display:block;
}

.navlinks{
  position:absolute;
  top:80px;
  right:-100%;
  flex-direction:column;
  background:#1e293b;
  width:250px;
  padding:40px;
  transition:0.3s;
}

.navlinks.active{
  right:0;
}

.hero{
  flex-direction:column;
  text-align:center;
  padding-top:150px;
}

.aboutcontent,
.contactcontainer{
  flex-direction:column;
}

.left h1{
  font-size:50px;
}

.left h2{
  font-size:30px;
}

.right img{
  width:300px;
}

}

</style>

<script setup>

import { ref } from 'vue'

const showmenu = ref(false)

</script>