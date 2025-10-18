<script setup>
import { ref } from 'vue'
const nuevaTarea = ref('')
const nuevaCarpeta = ref('')
const carpetas = ref([
  {
    id: 1,
    nombre: 'Personal',
    tareas: [
      { id: 1, texto: 'Aprender Vue.js' },
      { id: 2, texto: 'Construir una app' }
    ]
  },
  {
    id: 2,
    nombre: 'Trabajo',
    tareas: [
      { id: 3, texto: 'Desplegar con Nginx' }
    ]
  }
]);
const carpetaSeleccionada = ref(carpetas.value[0].id);
const LOCAL_STORAGE_KEY = 'carpetas_vue';

function cargarCarpetas() {
  const carpetasGuardadas = localStorage.getItem(LOCAL_STORAGE_KEY);
  if (carpetasGuardadas) {
    carpetas.value = JSON.parse(carpetasGuardadas);
    carpetaSeleccionada.value = carpetas.value[0]?.id || null;
  }
}

function guardarCarpetas() {
  localStorage.setItem(LOCAL_STORAGE_KEY, JSON.stringify(carpetas.value));
}

cargarCarpetas();

function agregarTarea() {
  const carpeta = carpetas.value.find(c => c.id === carpetaSeleccionada.value);
  if (!carpeta || nuevaTarea.value.trim() === '') return;
  carpeta.tareas.push({ id: Date.now(), texto: nuevaTarea.value });
  nuevaTarea.value = '';
  guardarCarpetas();
}
function eliminarTarea(id) {
  const carpeta = carpetas.value.find(c => c.id === carpetaSeleccionada.value);
  if (!carpeta) return;
  carpeta.tareas = carpeta.tareas.filter(tarea => tarea.id !== id);
  guardarCarpetas();
}
function agregarCarpeta(nombre) {
  if (!nombre.trim()) return;
  carpetas.value.push({ id: Date.now(), nombre, tareas: [] });
  guardarCarpetas();
}
</script>

<template>
 <div class="app-container">
  <h1>Mi Lista de Tareas</h1>
  <div class="carpetas">
    <label>Carpetas:</label>
    <select v-model="carpetaSeleccionada">
      <option v-for="carpeta in carpetas" :key="carpeta.id" :value="carpeta.id">
        {{ carpeta.nombre }}
      </option>
    </select>
    <input v-model="nuevaCarpeta" placeholder="Nueva carpeta" />
    <button @click="agregarCarpeta(nuevaCarpeta); nuevaCarpeta = ''">Agregar carpeta</button>
  </div>
  <input v-model="nuevaTarea" @keyup.enter="agregarTarea" placeholder="Añadir nueva tarea">
  <button @click="agregarTarea">Agregar</button>
  <ul>
   <li v-for="tarea in carpetas.find(c => c.id === carpetaSeleccionada)?.tareas || []" :key="tarea.id">
    {{ tarea.texto }}
    <button @click="eliminarTarea(tarea.id)">Eliminar</button>
   </li>
  </ul>
 </div>
</template>

<style scoped>
.app-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 100vh;
  background: #f7f7f7;
  padding-top: 40px;
}
.carpetas {
  display: flex;
  align-items: center;
  margin-bottom: 24px;
  gap: 8px;
}
select, input {
  padding: 8px 12px;
  border-radius: 4px;
  border: 1px solid #ccc;
  font-size: 16px;
}
button {
  padding: 8px 16px;
  border-radius: 4px;
  border: none;
  background: #42b983;
  color: #fff;
  font-size: 16px;
  cursor: pointer;
  margin-left: 4px;
}
ul {
  list-style: none;
  padding: 0;
  margin-top: 32px;
  width: 100%;
  max-width: 400px;
}
li {
  background: #fff;
  margin-bottom: 16px;
  padding: 16px 20px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>
