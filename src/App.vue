<script setup>
import HelloWorld from "./components/HelloWorld.vue";

import TheWelcome from "./components/TheWelcome.vue";

import Terminal from "./components/Terminal.vue";

import Header from "./components/Header.vue";
</script>
<template>
  <div class="app-container">
    <Header />
    <main class="content">
      <Terminal />
    </main>
  </div>
</template>

<style>
/* Styl globalny - usuwamy domyślne marginesy przeglądarki */
body {
  margin: 0;
  padding: 0;
  background-color: #050505; /* Bardzo ciemny szary/czarny */
  overflow: hidden; /* Zapobiega scrollowaniu całej strony, jeśli terminal ma swój scroll */
}
</style>

<style scoped>
.app-container {
  /* Kontener na całe okno */
  min-height: 100vh;
  width: 100vw;
  display: flex;
  flex-direction: column; /* Header na górze, terminal pod spodem */
  align-items: center;
  justify-content: center;
  padding: 20px;
  box-sizing: border-box;
}

.content {
  max-width: 1200px; /* Maksymalna szerokość dla czytelności */
  margin-top: 20px;
}
</style>
