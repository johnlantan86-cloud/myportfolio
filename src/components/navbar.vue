<template>

<nav class="navbar">

<div class="logo">
  John.dev
</div>

<button
class="menu"
type="button"
aria-label="Toggle navigation menu"
@click="showmenu = !showmenu"
>
&#9776;
</button>

<ul
class="navlinks"
:class="{active:showmenu}"
>

<li
v-for="item in navItems"
:key="item.id"
>
  <a
  :href="`#${item.id}`"
  :class="{ active: activeSection === item.id }"
  :aria-current="activeSection === item.id ? 'location' : undefined"
  @click="setActiveSection(item.id)"
  >
    {{ item.label }}
  </a>
</li>

</ul>

</nav>

</template>

<script setup>

import { onMounted, onUnmounted, ref } from 'vue'

const showmenu = ref(false)
const activeSection = ref('hero')

const navItems = [
  { id:'hero', label:'Home' },
  { id:'about', label:'About' },
  { id:'skills', label:'Skills' },
  { id:'projects', label:'Projects' },
  { id:'contact', label:'Contact' }
]

const setActiveSection = (id) => {
  activeSection.value = id
  showmenu.value = false
}

const updateActiveSection = () => {
  const scrollPosition = window.scrollY + 120
  let currentSectionId = 'hero'

  navItems.forEach((item) => {
    const section = document.getElementById(item.id)

    if (section && section.offsetTop <= scrollPosition) {
      currentSectionId = item.id
    }
  })

  activeSection.value = currentSectionId
}

onMounted(() => {
  updateActiveSection()
  window.addEventListener('scroll', updateActiveSection, { passive:true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', updateActiveSection)
})

</script>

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
  position:relative;
  text-decoration:none;
  color:white;
  transition:color 0.3s;
  padding-bottom:6px;
}

.navlinks a:hover,
.navlinks a.active{
  color:#38bdf8;
}

.navlinks a::after{
  content:'';
  position:absolute;
  left:0;
  bottom:0;
  width:100%;
  height:2px;
  background:#38bdf8;
  transform:scaleX(0);
  transform-origin:left;
  transition:transform 0.3s;
}

.navlinks a:hover::after,
.navlinks a.active::after{
  transform:scaleX(1);
}

.menu{
  display:none;
  font-size:30px;
  cursor:pointer;
  color:white;
  background:transparent;
  border:none;
  line-height:1;
}

:global(section[id]){
  scroll-margin-top:90px;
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
