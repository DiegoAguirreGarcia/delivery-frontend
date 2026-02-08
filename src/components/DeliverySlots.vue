<script setup>
import { ref, onMounted } from 'vue'

const BASE_URL = 'http://localhost:8080'


const selectedZoneId = ref(null)
const slots = ref([])
const loading = ref(false)
const error = ref(null)
const successMessage = ref(null)
const zones = ref([])


const fetchZones = async () => {
  const response = await fetch(`${BASE_URL}/api/zones`)
  const data = await response.json()

  if (!data.success) {
    throw new Error(data.message)
  }

  zones.value = data.response
  selectedZoneId.value = zones.value[0]?.id
}

// Obtener slots por zona
const fetchSlots = async () => {
  loading.value = true
  error.value = null
  successMessage.value = null

  if (!selectedZoneId.value) {
    slots.value = []
    loading.value = false
    return
  }

  try {
    const response = await fetch(
      `${BASE_URL}/api/slots?zoneId=${selectedZoneId.value}`
    )

    const data = await response.json()

    if (!data.success) {
      throw new Error(data.message)
    }

    slots.value = data.response
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

// Reservar slot
const reserveSlot = async (slotId) => {
  error.value = null
  successMessage.value = null

  try {
    const response = await fetch(`${BASE_URL}/api/slots/reserve`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ slotId })
    })

    const data = await response.json()

    if (!data.success) {
      throw new Error(data.message)
    }

    successMessage.value = data.message
    fetchSlots()
  } catch (err) {
    error.value = err.message
  }
}

onMounted(async () => {
  await fetchZones()
  if (selectedZoneId.value) {
    fetchSlots()
  }
})
</script>

<template>
  <div class="container">
    <h1>Reserva de Ventanas de Despacho</h1>

    <!-- Zona -->
    <div class="field">
      <label>Zona geográfica</label>
      <div v-if="zones.length > 0">
        <select v-model="selectedZoneId" @change="fetchSlots">
          <option v-for="zone in zones" :key="zone.id" :value="zone.id">
            {{ zone.name }}
          </option>
        </select>
      </div>
      <div v-else>
        <select disabled>
          <option>No hay zonas disponibles</option>
        </select>
      </div>
    </div>

    <!-- Mensajes -->
    <p v-if="loading">Cargando...</p>
    <p v-if="error" class="error">{{ error }}</p>
    <p v-if="successMessage" class="success">{{ successMessage }}</p>

    <!-- Slots -->
    <div v-if="slots.length" class="slots">
      <div v-for="slot in slots" :key="slot.id" class="slot">
        <div>
          <strong>Fecha:</strong>
          {{ new Date(slot.startTime).toLocaleDateString() }}
        </div>
        <div>
          <strong>Horario:</strong>
          {{ new Date(slot.startTime).toLocaleTimeString() }} -
          {{ new Date(slot.endTime).toLocaleTimeString() }}
        </div>
        <div>
          <strong>Costo:</strong> ${{ slot.cost }}
        </div>
        <div>
          <strong>Cupos disponibles:</strong>
          {{ slot.capacity - slot.reservedCount }}
        </div>

        <button :disabled="slot.capacity - slot.reservedCount === 0" @click="reserveSlot(slot.id)">
          Reservar
        </button>
      </div>
    </div>

    <p v-else-if="!loading">No hay ventanas disponibles</p>
  </div>
</template>

<style scoped>
.container {
  max-width: 600px;
  margin: 2rem auto;
  font-family: Arial, sans-serif;
}

.field {
  margin-bottom: 1rem;
}

select {
  width: 100%;
  padding: 0.5rem;
}

.slots {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.slot {
  border: 1px solid #ddd;
  padding: 1rem;
  border-radius: 4px;
}

button {
  margin-top: 0.5rem;
  padding: 0.5rem;
}

button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.error {
  color: #c0392b;
}

.success {
  color: #27ae60;
}
</style>
