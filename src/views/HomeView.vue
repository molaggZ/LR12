<template>
  <div class="page">
    <h1>Главная страница</h1>
    <h2>{{ message }}</h2>
  </div>
</template>

<script>
//options.api
export default {
  data() {
    return {
      message: 'Добро пожаловать',
    }
  },
}
</script>

<style scoped>
</style>