
<template>
  <div class="page">
    <h1>Услуги</h1>

    <div class="cards">
      <div class="card">Разделка мяса</div>
      <div class="card">Производство колбас</div>
      <div class="card">Оптовые поставки</div>
      <div class="card">Вакуумная упаковка</div>
      <div class="card">Заморозка продукции</div>
    </div>
  </div>
</template>

<style scoped>
.cards {
    display: flex;
    justify-content: center;
    gap: 20px;
    padding: 1rem;
}

.card {
    text-align: center;
    width: 150px;
    padding: 20px;
    background: #478eda;
    color: whitesmoke;
    border-radius: 10px;
}
</style>