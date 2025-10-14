<script setup lang="ts">
import type { IWeekDay } from '@/models/IWeekDay '

const props = defineProps<{
  day: IWeekDay
}>()
</script>

<template>
  <div
    class="p-4 m-2 border-2 rounded-lg text-center transition-all duration-300 cursor-pointer"
    :class="{
      'border-purple-700 bg-purple-600 text-white': day.selected,
      'border-purple-400 bg-purple-200 text-purple-800': !day.selected,
    }"
  >
    <h2 class="text-lg font-semibold">{{ day.name }}</h2>
    <p class="text-sm">ID: {{ day.id }}</p>
    <p class="text-xs italic">Seleccionado: {{ day.selected }}</p>
  </div>
</template>
