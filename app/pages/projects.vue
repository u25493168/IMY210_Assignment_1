<template>
  <main>
    <h1>My Projects</h1>
    <NuxtLink to="/">Home</NuxtLink> | <NuxtLink to="/contact">Contact</NuxtLink>

    <div v-for="project in projects" :key="project.id">
      <hr />
      <h2>{{ project.title }}</h2>
      <p>{{ project.description }}</p>
    </div>
  </main>
</template>

<script setup>
useHead({ title: 'Projects | My Portfolio' })

const projects = [
  {
    id: 1,
    title: 'Project One',
    description: 'A brief description of this project. '

  },
  {
    id: 2,
    title: 'Project Two',
    description: 'A brief description of this project.'

  },
  {
    id: 3,
    title: 'Project Three',
    description: 'A brief description of this project.'

  }
]
</script>
<style scoped>
main {
  max-width: 700px;
  margin: 60px auto;
  font-family: 'Segoe UI', sans-serif;
  padding: 0 24px;
}

h1 {
  font-size: 2.2rem;
  color: #1a1a1a;
  margin-bottom: 4px;
}

nav {
  margin-bottom: 32px;
}

a {
  color: #4f46e5;
  text-decoration: none;
  font-weight: 500;
}

a:hover {
  text-decoration: underline;
}

.project {
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  padding: 20px 24px;
  margin-top: 20px;
  transition: box-shadow 0.2s;
}

.project:hover {
  box-shadow: 0 4px 16px rgba(0,0,0,0.08);
}

.project h2 {
  margin: 0 0 8px 0;
  color: #1a1a1a;
  font-size: 1.2rem;
}

.project p {
  color: #555;
  margin: 4px 0;
  line-height: 1.6;
  font-size: 0.95rem;
}

.project a {
  display: inline-block;
  margin-top: 12px;
  padding: 7px 18px;
  background: #4f46e5;
  color: white;
  border-radius: 5px;
  font-size: 0.85rem;
  font-weight: 600;
}

.project a:hover {
  background: #3730a3;
  text-decoration: none;
}
</style>