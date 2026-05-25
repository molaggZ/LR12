<template>  
    <nav>
      <router-link to="/">Главная</router-link>
      <router-link to="/about">О нас</router-link>
      <router-link to="/services">Услуги</router-link>
      <router-link to="/contact">Контакты</router-link>
    </nav>
</template>

<style>
nav {
  background: rgb(23, 23, 23);
  padding: 1.5rem;
  display: flex;
  justify-content: center;
  gap: 10rem;
}

nav a {
  color: whitesmoke;
  text-decoration: none;
  font-weight: bold;
}

nav a:hover {
  color: #24c2e9;
}

nav a.router-link-active {
  color: #478eda;
}
</style>