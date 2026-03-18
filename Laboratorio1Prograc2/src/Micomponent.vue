<template>
  <div class="contenedor">
    <!-- Sección de registro -->
    <section class="registro">
      <h2>Registro de Consumos</h2>
      <form @submit.prevent="agregarConsumo">
        <label for="cantidad">Cantidad (ml):</label>
        <input v-model.number="cantidad" type="number" id="cantidad" />
        <button type="submit">Registrar</button>
      </form>

      <h3>Lista de registros</h3>
      <ul>
        <li v-for="(registro, index) in registros" :key="index">
          {{ registro }} ml
        </li>
      </ul>
    </section>

    <!-- Sección de calculadora -->
    <section class="calculadora">
      <h2>Calculadora del Día</h2>
      <p v-if="total === 0">Aún no has registrado consumo.</p>
      <p v-else>Total consumido: <span class="resaltado">{{ total }} ml</span></p>

      <div v-if="registros.length > 0" class="estadisticas">
        <p>Promedio por registro: <span class="resaltado">{{ promedio }} ml</span></p>
        <p>Mínimo registrado: <span class="resaltado">{{ minimo }} ml</span></p>
        <p>Máximo registrado: <span class="resaltado">{{ maximo }} ml</span></p>
        <p>Meta diaria ({{ meta }} ml): 
          <span class="resaltado">{{ porcentajeMeta }}%</span>
        </p>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const cantidad = ref(0)
const registros = ref([])
const total = ref(0)
const meta = ref(2000) // meta diaria

// Cálculos derivados
const promedio = computed(() => {
  if (registros.value.length === 0) return 0
  return Math.round(total.value / registros.value.length)
})

const minimo = computed(() => {
  if (registros.value.length === 0) return 0
  return Math.min(...registros.value)
})

const maximo = computed(() => {
  if (registros.value.length === 0) return 0
  return Math.max(...registros.value)
})

const porcentajeMeta = computed(() => {
  if (meta.value === 0) return 0
  return Math.min(100, Math.round((total.value / meta.value) * 100))
})

function agregarConsumo() {
  if (!cantidad.value || cantidad.value <= 0) {
    alert('Ingresa una cantidad válida')
    return
  }
  registros.value.push(cantidad.value)
  total.value += cantidad.value
  cantidad.value = 0
}
</script>

<style scoped>
.contenedor {
  max-width: 600px;
  margin: 0 auto;
  font-family: Arial, sans-serif;
}

section {
  background: #f9f9f9;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

h2 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 15px;
}

form {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 20px;
}

label {
  font-weight: bold;
}

input {
  padding: 8px;
  border-radius: 5px;
  border: 1px solid #ccc;
  width: 120px;
}

button {
  padding: 8px 12px;
  border-radius: 5px;
  border: none;
  background-color: #3498db;
  color: white;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

button:hover {
  background-color: #2980b9;
}

ul {
  list-style-type: none;
  padding: 0;
  margin-top: 15px;
}

li {
  background: #ecf0f1;
  margin: 5px 0;
  padding: 8px;
  border-radius: 5px;
  text-align: center;
}

.resaltado {
  font-weight: bold;
  color: #27ae60;
}

.estadisticas {
  margin-top: 15px;
  text-align: center;
}
</style>
