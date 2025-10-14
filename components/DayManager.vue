<script setup lang="ts">
import type { IWeekDay } from '@/models/IWeekDay '
import { ref, type Ref } from 'vue'
import DayCard from './DayCard.vue'

// Array reactivo de días
const days: Ref<IWeekDay[]> = ref([
  { id: 1, name: 'Lunes', selected: false },
  { id: 2, name: 'Martes', selected: false },
  { id: 3, name: 'Miércoles', selected: false },
  { id: 4, name: 'Jueves', selected: false },
  { id: 5, name: 'Viernes', selected: false },
  { id: 6, name: 'Sábado', selected: false },
  { id: 7, name: 'Domingo', selected: false },
])

// Función para seleccionar un día
const selectDay = (id: number) => {
  days.value = days.value.map((day) => ({
    ...day,
    selected: day.id === id,
  }))
}
</script>

<template>
  <div class="max-w-md mx-auto p-4">
    <h1 class="text-2xl font-bold mb-4 text-center">Gestor de Días de la Semana</h1>
    <div class="flex flex-wrap justify-center mb-6">
      <button
        v-for="day in days"
        :key="day.id"
        @click="selectDay(day.id)"
        class="m-1 px-3 py-1 rounded-lg border-2 transition-colors duration-300"
        :class="
          day.selected
            ? 'bg-purple-600 text-white border-purple-700'
            : 'bg-purple-200 text-purple-800 border-purple-400'
        "
      >
        {{ day.name }}
      </button>
    </div>
    <div class="grid grid-cols-2 gap-4">
      <DayCard v-for="day in days" :key="day.id" :day="day" />
    </div>
  </div>
</template>
