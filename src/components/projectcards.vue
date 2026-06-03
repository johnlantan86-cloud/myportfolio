<script setup>

defineProps({
  title: String,
  description: String,
  image: String,
  tech: Array,
  demoUrl: { type: String, default: '' },
  githubUrl: { type: String, default: '' }
})

</script>

<template>

<div class="projectcard">

<img :src="image" alt="">

<div class="content">

<h1>{{ title }}</h1>

<p>
{{ description }}
</p>

<div class="tech">

<span
v-for="item in tech"
:key="item"
>
{{ item }}
</span>

</div>

<div class="buttons">

<a v-if="demoUrl" :href="demoUrl" target="_blank" rel="noopener" class="live">Live Demo</a>
<button v-else>Live Demo</button>

<a v-if="githubUrl" :href="githubUrl" target="_blank" rel="noopener" class="github">GitHub</a>
<button v-else class="github">GitHub</button>

</div>

</div>

</div>

</template>

<style scoped>

.projectcard{
  background:#1e293b;
  border-radius:20px;
  overflow:hidden;
  transition:0.3s;
}

.projectcard:hover{
  transform:translateY(-10px);
}

.projectcard img{
  width:100%;
  height:250px;
  object-fit:cover;
}

.content{
  padding:30px;
}

.content h1{
  margin-bottom:15px;
}

.content p{
  line-height:1.7;
  color:#cbd5e1;
}

.tech{
  display:flex;
  flex-wrap:wrap;
  gap:10px;
  margin:20px 0;
}

.tech span{
  background:#0f172a;
  padding:8px 15px;
  border-radius:30px;
  color:#38bdf8;
  font-size:14px;
}

.buttons{
  display:flex;
  gap:20px;
}

/* style anchors and buttons similarly */
.buttons a, .buttons button{
  padding:12px 20px;
  border:none;
  border-radius:10px;
  cursor:pointer;
  background:#38bdf8;
  color:white;
  text-decoration:none;
  display:inline-block;
}

.buttons .github{
  background:transparent;
  border:2px solid #38bdf8;
}

.buttons a.github{
  background:transparent;
  border:2px solid #38bdf8;
}

.buttons a.live{
  background:#38bdf8;
  color:white;
}

</style>