
<template>
  <div class="page">
    <h1>Контакты</h1>

    <form class="form">
      <input type="text" placeholder="Имя" />
      <input type="email" placeholder="Email" />
      <textarea placeholder="Сообщение"></textarea>
      <button>Отправить</button>
    </form>
  </div>
</template>

<style scoped>
.form {
  width: 300px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

input,
textarea {
  padding: 10px;
}

button {
  padding: 12px;
  border: none;
  background: #222;
  color: white;
  cursor: pointer;
}
</style>