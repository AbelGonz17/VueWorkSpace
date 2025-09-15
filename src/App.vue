<template>
  <header class="app-header">
    <h1>📝 Mi Lista de Tareas</h1>
    <p>Mantén tus pendientes bajo control y organizado</p>
    <button class="theme-toggle" @click="toggleTheme">
      {{ theme === 'light' ? '🌙 Dark Mode' : '☀️ Light Mode' }}
    </button>
  </header>

  <div class="container">
    <h1>Agrega tu tarea</h1>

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

    <p class="ti ti-notebook" style="font-weight: bold; color: #4caf50; margin-bottom: 15px">
      Tareas pendientes: {{ tasks.filter((t) => !t.done).length }}
    </p>
    <p class="ti ti-notes-off" style="font-weight: bold; color: #4caf50; margin-bottom: 15px">
      Tareas realizadas: {{ tasks.filter((t) => t.done).length }}
    </p>

    <ul>
      <li v-for="(task, index) in filteredTask()" :key="index" class="task-item">
        <span v-if="!task.editing" :class="{ done: task.done }" @dblclick="editTask(index)">
          {{ task.text }}
        </span>
        <input
          v-else
          v-model="task.text"
          @blur="stopEditing(task)"
          @keydown.enter="stopEditing(task)"
          class="edit-input"
        />
        <div class="button-group">
          <button class="ti ti-check" @click="toggleTask(index)"></button>
          <button @click="deleteTask(index)">❌</button>
        </div>
      </li>
    </ul>
  </div>

  <footer class="app-footer">
    <p>💡 Recuerda revisar tus tareas completadas antes de cerrar el día.</p>
    <p>Creado por Abel Gonzalez</p>
  </footer>
</template>

<script setup>
import { onMounted, ref, watch } from 'vue'

const newTask = ref('')
const tasks = ref([])
const filter = ref('all')
const theme = ref('light')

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
    return defineEmits //sale de la funcion si ya existe
  }

  tasks.value.push({ text: newTask.value, done: false })
  newTask.value = ''
}

function editTask(index) {
  const task = tasks.value[index]
  task.editing = true
  task.oldText = task.text
}

function stopEditing(task) {
  const newText = task.text.trim()

  // Si está vacío
  if (newText === '') {
    alert('La tarea no puede estar vacía')
    task.text = task.oldText // Restauramos el valor anterior
    task.editing = false
    return
  }

  // Verificar duplicados
  const duplicate = tasks.value.some(
    (t) => t !== task && t.text.trim().toLowerCase() === newText.toLowerCase(),
  )

  if (duplicate) {
    alert(`La tarea "${newText}" ya existe`)
    task.text = task.oldText // Restauramos el valor anterior
  }

  task.editing = false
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

function toggleTheme() {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
  localStorage.setItem('theme', theme.value)
}
// Marcar tarea completada
function toggleTask(index) {
  tasks.value[index].done = !tasks.value[index].done
}

// Eliminar tarea
function deleteTask(index) {
  if (confirm('¿Seguro que quieres eliminar esta tarea?')) {
    tasks.value.splice(index, 1)
  }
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

// Cargar tema al iniciar
onMounted(() => {
  const savedTheme = localStorage.getItem('theme')
  if (savedTheme) theme.value = savedTheme

  document.body.className = theme.value
})

// Guardar tema cada vez que cambia
watch(theme, (newTheme) => {
  document.body.className = newTheme
  localStorage.setItem('theme', newTheme)
})
</script>
<style>
.container {
  max-width: 450px;
  margin: 50px auto;
  padding: 30px;
  background: linear-gradient(145deg, #fefefe, #e0e0e0);
  border-radius: 15px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
  text-align: center;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  transition:
    background 0.3s,
    box-shadow 0.3s;

  opacity: 0;
  transform: translateY(-20px);
  animation: fadeIn 1.5s forwards;
  transition:
    background 0.3s,
    color 0.3s,
    box-shadow 0.3s;
}

@keyframes fadeIn {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.container:hover {
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.3);
}

.app-header {
  text-align: center;
  margin-bottom: 30px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.app-header h1 {
  font-size: 2.5rem;
  color: #4caf50;
}

.app-header p {
  font-size: 1rem;
  color: #555;
}

theme-toggle {
  margin-bottom: 20px;
  padding: 8px 15px;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  font-size: 14px;
  background: #f39c12;
  color: white;
  transition:
    transform 0.2s,
    background 0.3s;
}

.theme-toggle:hover {
  transform: scale(1.05);
  background: #e67e22;
}

p {
  display: inline-block;
  margin-right: 10px; /* Opcional: añade espacio entre ellos */
  border: 1px solid #ccc; /* Opcional: para ver los límites */
  padding: 5px; /* Opcional: para un poco de relleno */
  border-radius: 5px;
}

input {
  display: block;
  width: 85%;
  padding: 10px;
  margin: 15px auto;
  border-radius: 10px;
  border: 2px solid #ccc;
  font-size: 16px;
  text-align: center;
  transition:
    border-color 0.3s,
    box-shadow 0.3s;
}

input:focus {
  border-color: #4caf50;
  box-shadow: 0 0 8px rgba(76, 175, 80, 0.4);
  outline: none;
}

.edit-input {
  width: 70%;
  padding: 6px;
  font-size: 16px;
  border-radius: 8px;
  border: 2px solid #ccc;
}
.filtros button {
  background: #4caf50;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 6px 12px;
  cursor: pointer;
  font-size: 14px;
  transition:
    background 0.3s,
    transform 0.2s;
}

.filtros button:hover {
  background: #45a049;
  transform: scale(1.05);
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
  padding: 10px 15px;
  margin-bottom: 10px;
  border-radius: 12px;
  background: linear-gradient(90deg, #ffffff, #f0f0f0);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition:
    transform 0.2s,
    background 0.3s;
}

.task-item:hover {
  transform: scale(1.02);
  background: linear-gradient(90deg, #e0ffe0, #f0fff0);
}

.done {
  text-decoration: line-through;
  color: gray;
  opacity: 0.7;
}

delete {
  background: transparent;
  border: none;
  cursor: pointer;
  font-size: 18px;
  transition: transform 0.2s;
}

.button-group button {
  background: transparent;
  border: none;
  cursor: pointer;
  font-size: 18px;
  margin-left: 5px;
  transition:
    transform 0.2s,
    color 0.2s;
}

.button-group button:hover {
  transform: scale(1.2);
  color: #4caf50;
}

.app-footer {
  text-align: center;
  margin-top: 40px;
  font-size: 0.9rem;
  color: #888;
}
</style>
