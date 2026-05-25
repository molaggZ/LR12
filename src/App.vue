<script setup>
import MyHeader from './components/MyHeader.vue'
import MyFooter from './components/MyFooter.vue'
</script>

<template>
  <div id="app">
    <MyHeader />

    <div id="content">
      <router-view />
    </div>

    <MyFooter />
  </div>
</template>

<style>
router-view {
  height: 100%;
  flex: 1;
}

.page {
  width: 1000px;
  margin-left: auto;
  margin-right: auto;
  margin-top: 3rem;
  margin-bottom: 5rem;
}
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: whitesmoke;
}
h1 {
  font-size: 2rem;
}
h2 {
  font-weight: bold;
}
#content {
  flex-grow: 1;
}
#app {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}
</style>