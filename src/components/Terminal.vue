<script setup>
import { ref, nextTick } from "vue"; // Dodano nextTick

const logs = ref(["SYSTEM STARTED....", "TYPE 'HELP' FOR COMMANDS"]);
const command = ref("");

const handleCommand = () => {
  const cmd = command.value.trim().toLowerCase();

  // Logujemy to co wpisał użytkownik
  logs.value.push(`guest@retro-front:~$ ${command.value}`);

  // Obsługa komend
  if (cmd === "help") {
    logs.value.push("AVAILABLE COMMANDS: HELP, STATUS, CLEAR, PROJECTS");
  } else if (cmd === "status") {
    logs.value.push("SYSTEM UP <> CHECKED <> READY TO USE");
  } else if (cmd === "clear") {
    logs.value = [];
  } else if (cmd === "projects") {
    // Poprawione z = na ===
    logs.value.push("STAY TUNED FOR PROJECTS...");
  } else if (cmd !== "") {
    logs.value.push(`COMMAND NOT FOUND: ${cmd}`);
  }

  command.value = ""; // Czyścimy input

  // Przewijanie na dół po dodaniu logów
  nextTick(() => {
    const el = document.querySelector(".output");
    if (el) el.scrollTop = el.scrollHeight; // Poprawione na scrollHeight
  });
};
</script>
<template>
  <div class="terminal-window">
    <div class="header">TERMINAL_V1.0.4_STABLE</div>

    <div class="output">
      <p v-for="(line, index) in logs" :key="index">
        <span class="prompt">></span> {{ line }}
      </p>
    </div>

    <div class="input-area">
      <span class="prompt">guest@retro-front:~$</span>
      <input
        v-model="command"
        @keyup.enter="handleCommand"
        class="retro-input"
        autofocus
      />
    </div>
  </div>
</template>

<style scoped>
/* Dodaj to do poprzednich styli */
.output {
  max-height: 400px;
  width: 500px;
  height: 400px;
  overflow-y: auto;
  margin-bottom: 10px;
  background: white;
}

.input-area {
  display: flex;
  gap: 10px;
}

.retro-input {
  background: white;
  border: none;
  color: #00ff00;
  font-family: inherit;
  font-size: inherit;
  outline: none;
  flex-grow: 1;
}

.prompt {
  color: #00ff00;
  font-weight: bold;
}
</style>
