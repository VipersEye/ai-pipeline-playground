<template>
  <main class="login-page">
    <h1>Авторизация</h1>

    <form>
      <input type="text" placeholder="Логин" />
      <input type="password" placeholder="Пароль" />
      <button type="submit">Войти</button>
    </form>
  </main>
</template>

<style scoped>
.login-page {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 32px;
}
</style>
