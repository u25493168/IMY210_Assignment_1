<template>
  <main>
    <h1>My Name</h1>
    <p>Computer Science Student @ University of Pretoria</p>
    <NuxtLink to="/projects">View My Projects</NuxtLink> |
    <NuxtLink to="/contact">Get In Touch</NuxtLink>
  </main>
</template>

<script setup>
useHead({ title: 'Home | My Portfolio' })
</script>

<style scoped>
main {
  max-width: 600px;
  margin: 80px auto;
  text-align: center;
  font-family: 'Segoe UI', sans-serif;
  padding: 0 24px;
}

img {
  width: 130px;
  height: 130px;
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid #4f46e5;
  margin-bottom: 20px;
}

h1 {
  font-size: 2.2rem;
  color: #1a1a1a;
  margin-bottom: 6px;
}

p {
  color: #666;
  line-height: 1.7;
  margin-bottom: 10px;
}

p:first-of-type {
  color: #4f46e5;
  font-weight: 600;
  font-size: 0.95rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

a {
  display: inline-block;
  margin: 16px 6px 0;
  padding: 10px 22px;
  background: #4f46e5;
  color: white;
  text-decoration: none;
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.9rem;
  transition: background 0.2s;
}

a:hover {
  background: #3730a3;
}
</style>