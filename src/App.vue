<script setup>
import { ref, onMounted, watch } from 'vue'

const nuevaTarea = ref('')
const tareas = ref([])

// Cargar tareas del localStorage
onMounted(() => {
  const tareasGuardadas = localStorage.getItem('tareas')
  if (tareasGuardadas) {
    tareas.value = JSON.parse(tareasGuardadas)
  }
})

// Guardar tareas en localStorage cuando cambien
watch(tareas, (nuevoValor) => {
  localStorage.setItem('tareas', JSON.stringify(nuevoValor))
}, { deep: true })

function agregarTarea() {
  if (nuevaTarea.value.trim() === '') return
  tareas.value.push({ id: Date.now(), texto: nuevaTarea.value })
  nuevaTarea.value = ''
}

function eliminarTarea(id) {
  tareas.value = tareas.value.filter(tarea => tarea.id !== id)
}
</script>

<template>
  <div class="animated-background">
    <div class="todo-app">
      <h1 class="gradient-title"> Mi Lista de Tareas</h1>
      <div class="input-container">
        <input 
          v-model="nuevaTarea" 
          @keyup.enter="agregarTarea" 
          placeholder="Añadir nueva tarea"
          class="task-input"
        >
        <button @click="agregarTarea" class="add-button">Agregar</button>
      </div>
      <ul class="task-list">
        <li v-for="tarea in tareas" :key="tarea.id" class="task-item">
          <span class="task-text">{{ tarea.texto }}</span>
          <button @click="eliminarTarea(tarea.id)" class="delete-button">Eliminar</button>
        </li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.animated-background {
  min-height: 100vh;
  width: 100%;
  background: linear-gradient(-45deg, #ee7752, #e73c7e, #23a6d5, #23d5ab);
  background-size: 400% 400%;
  animation: gradient 15s ease infinite;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 2rem;
}

@keyframes gradient {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}

.todo-app {
  max-width: 600px;
  width: 100%;
  margin: 2rem auto;
  padding: 2.5rem;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1),
              0 4px 8px rgba(0, 0, 0, 0.05),
              0 0 0 1px rgba(255, 255, 255, 0.1);
}

.gradient-title {
  background: linear-gradient(45deg, #4dabf7, #ff6b6b);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  text-align: center;
  margin-bottom: 2rem;
  font-size: 2.2rem;
  font-weight: bold;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
}

.input-container {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.task-input {
  flex: 1;
  padding: 1rem;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  background: rgba(255, 255, 255, 0.9);
  box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.05);
  transition: all 0.3s ease;
}

.task-input:focus {
  outline: none;
  box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.05),
              0 0 0 3px rgba(77, 171, 247, 0.2);
}

.add-button {
  padding: 1rem 1.8rem;
  background: linear-gradient(45deg, #4dabf7, #2b96ed);
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  transition: all 0.3s ease;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.add-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 8px rgba(0, 0, 0, 0.15);
}

.task-list {
  padding: 0;
  margin: 0;
}

.task-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.2rem;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 10px;
  margin-bottom: 1rem;
  transition: all 0.3s ease;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.task-item:hover {
  transform: translateX(5px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.task-text {
  color: #2c3e50;
  font-size: 1.1rem;
  font-weight: 500;
}

.delete-button {
  padding: 0.6rem 1.2rem;
  background: linear-gradient(45deg, #ff6b6b, #ff5252);
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.9rem;
  font-weight: 600;
  transition: all 0.3s ease;
  box-shadow: 0 2px 4px rgba(255, 107, 107, 0.2);
}

.delete-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 6px rgba(255, 107, 107, 0.3);
}
</style>