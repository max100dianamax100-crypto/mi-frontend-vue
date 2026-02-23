<template>
  <nav>
    <router-link to="/">Home</router-link> |
    <router-link to="/estadisticas">Estadísticas</router-link> |
    <router-link to="/usuario">Usuario</router-link>
  </nav>
  <router-view />
</template>

<style>
#app {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #4a148c;
  background-color: #fcfaff;
  min-height: 100vh;
}

nav {
  padding: 30px;
  background-color: #ffffff;
  box-shadow: 0 2px 10px rgba(106, 27, 154, 0.1);
  margin-bottom: 20px;
}

nav a {
  font-weight: bold;
  color: #9575cd;
  text-decoration: none;
  padding: 10px 15px;
  transition: all 0.3s;
}

nav a.router-link-exact-active {
  color: #6a1b9a;
  border-bottom: 3px solid #6a1b9a;
}

nav a:hover {
  color: #4a148c;
  background-color: #f3e5f5;
  border-radius: 8px;
}
</style>