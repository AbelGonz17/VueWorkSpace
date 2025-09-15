<template>
  <div class="container">
    <h1>Mi Lista de Tareas</h1>

    <input
      v-model="newTask"
      @keydown.enter="addTask"
      placeholder="Escribe una tarea y presiona Enter"
    />
    <div class="filtros">
      <button @click="filter = 'done'">Task Done</button>
      <button @click="filter = 'pending'">Undone task</button>
      <button @click="filter = 'all'">Todas</button>
    </div>

    <ul>
      <li v-for="(task, index) in filteredTask()" :key="index" class="task-item">
        <span :class="{ done: task.done }" @click="toggleTask(index)">
          {{ task.text }}
        </span>
        <div class="button-group">
          <button class="ti ti-check" @click="toggleTask(index)"></button>
          <button @click="deleteTask(index)">❌</button>
        </div>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { onMounted, ref, watch } from 'vue'

const newTask = ref('')
const tasks = ref([])
const filter = ref('all')

// Agregar tarea
function addTask() {
  if (newTask.value.trim() === '') return

  //some aqui lo que haces es que buscar que al menos uno del array conincida.
  const tareaExiste = tasks.value.some(
    (task) => task.text.trim().toLowerCase() === newTask.value.trim().toLowerCase(),
  )

  if (tareaExiste) {
    alert(`la tarea "${newTask.value}" ya esta agendada`)
    newTask.value = '' // se limpia el input
    return //sale de la funcion si ya existe
  }

  tasks.value.push({ text: newTask.value, done: false })
  newTask.value = ''
}

function filteredTask() {
  if (filter.value == 'done') {
    return tasks.value.filter((task) => task.done)
  } else if (filter.value == 'pending') {
    return tasks.value.filter((task) => !task.done)
  }
  return tasks.value
}
//verificar que la tarea no se duplique

// Marcar tarea completada
function toggleTask(index) {
  tasks.value[index].done = !tasks.value[index].done
}

// Eliminar tarea
function deleteTask(index) {
  tasks.value.splice(index, 1)
}

//Cargar tareas al inicio
onMounted(() => {
  const saved = localStorage.getItem('tasks')
  if (saved) {
    tasks.value = JSON.parse(saved)
  }
})

watch(
  tasks,
  (newTasks) => {
    localStorage.setItem('tasks', JSON.stringify(newTasks))
  },
  { deep: true },
)
</script>
<style>
.container {
  max-width: 400px;
  margin: 50px auto;
  padding: 30px;
  background-color: #fefefe;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 1);
  text-align: center;
  font-family: Arial, Helvetica, sans-serif;
}

input {
  display: block;
  width: 80%;
  padding: 5px;
  margin: 15px auto;
  border-radius: 5px;
  text-align: center;
  border: 1px solid #ccc;
  font-size: 16px;
}

.filtros button {
  background: transparent;
  border: none;
  cursor: pointer;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.filtros {
  display: flex;
  justify-content: center;
  gap: 5px;
  margin: 20px 0;
}

ul {
  list-style: none;
  padding: 0;
}

.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 10px;
  margin-bottom: 8px;
  border-radius: 5px;
  background-color: #f3f3f3;
  transition: background 0.2s;
}

.task-item:hover {
  background-color: #e2e2e2;
}

.done {
  text-decoration: line-through;
  color: gray;
}

delete {
  background: transparent;
  border: none;
  cursor: pointer;
  font-size: 18px;
  transition: transform 0.2s;
}

.button-group {
  background: transparent;
  gap: 5px;
  border: none;
  cursor: pointer;
  font-size: 18px;
  transition: transform 0.2s;
  display: flex;
}

button:hover {
  transform: scale(1, 1);
}
</style>
