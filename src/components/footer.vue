<template>

<footer class="footer">

<h1>
John.dev
</h1>

<p>
Building modern digital experiences.
</p>

<div class="socials">

<a href="">GitHub</a>
<a href="">LinkedIn</a>
<a href="">Twitter</a>

</div>

<p class="copy">
© 2026 All Rights Reserved
</p>

</footer>

</template>

<style scoped>

.footer{
  background:#020617;
  padding:60px 10%;
  text-align:center;
}

.footer h1{
  color:#38bdf8;
  margin-bottom:20px;
}

.footer p{
  color:#cbd5e1;
}

.socials{
  display:flex;
  justify-content:center;
  gap:30px;
  margin:30px 0;
}

.socials a{
  text-decoration:none;
  color:white;
  transition:0.3s;
}

.socials a:hover{
  color:#38bdf8;
}

.copy{
  margin-top:20px;
}

</style>