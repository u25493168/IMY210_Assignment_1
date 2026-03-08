<template>
  <!-- Student Name: [Your Name] | Student Number: [Your Student Number] -->
  <main>
    <h1>Contact Me</h1>
    <NuxtLink to="/">Home</NuxtLink> | <NuxtLink to="/projects">Projects</NuxtLink>

    <p>Email: youremail@students.up.ac.za</p>
    <p>University of Pretoria, Pretoria, South Africa</p>

    <form
      name="contact"
      method="POST"
      data-netlify="true"
      netlify-honeypot="bot-field"
    >
      <input type="hidden" name="form-name" value="contact" />
      <p hidden><label>Don't fill this out: <input name="bot-field" /></label></p>

      <p>
        <label>Name: <input type="text" name="name" required /></label>
      </p>
      <p>
        <label>Email: <input type="email" name="email" required /></label>
      </p>
      <p>
        <label>Subject: <input type="text" name="subject" required /></label>
      </p>
      <p>
        <label>Message: <textarea name="message" rows="5" required></textarea></label>
      </p>
      <p>
        <button type="submit">Send Message</button>
      </p>
    </form>
  </main>
</template>

<script setup>
// pages/contact.vue
// Student Name: [Your Name] | Student Number: [Your Student Number]
useHead({ title: 'Contact | My Portfolio' })
</script>


<style scoped>
main {
  max-width: 500px;
  margin: 60px auto;
  font-family: 'Segoe UI', sans-serif;
  padding: 0 24px;
}

h1 {
  font-size: 2.2rem;
  color: #1a1a1a;
  margin-bottom: 4px;
}

p {
  color: #666;
  font-size: 0.95rem;
  margin: 4px 0;
}

a {
  color: #4f46e5;
  text-decoration: none;
  font-weight: 500;
}

a:hover {
  text-decoration: underline;
}

form {
  margin-top: 28px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

label {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 0.85rem;
  font-weight: 600;
  color: #374151;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

input, textarea {
  padding: 10px 12px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 1rem;
  font-family: inherit;
  color: #1a1a1a;
  transition: border-color 0.2s;
  box-sizing: border-box;
}

input:focus, textarea:focus {
  outline: none;
  border-color: #4f46e5;
}

button {
  padding: 11px 28px;
  background: #4f46e5;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  align-self: flex-start;
  transition: background 0.2s;
}

button:hover {
  background: #3730a3;
}
</style>