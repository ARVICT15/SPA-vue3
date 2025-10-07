<template>
  <header>
    <div class="wrapper">
      <nav>
        <RouterLink to="/">v-if</RouterLink>
        <RouterLink to="/v-show">v-show</RouterLink>
        <RouterLink to="/v-for">v-for</RouterLink>
        <RouterLink to="/v-bind-key">:key</RouterLink>
        <RouterLink to="/team">Team</RouterLink>
      </nav>
    </div>
  </header>

  <main>
    <RouterView />
  </main>
</template>

<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<style scoped>
header {
  line-height: 1.5;
  max-height: 100vh;
  padding: 2rem;
  border-bottom: 1px solid #41b883;
}

nav {
  width: 100%;
  font-size: 1.2rem;
  text-align: center;
}

nav a.router-link-exact-active {
  color: #41b883;
  font-weight: bold;
}

nav a.router-link-exact-active:hover {
  background-color: transparent;
}

nav a {
  display: inline-block;
  padding: 0 1rem;
  border-left: 1px solid var(--color-border);
}

nav a:first-of-type {
  border: 0;
}

main {
  padding: 2rem;
}
</style>