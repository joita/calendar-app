<template>
  <v-container class="py-8 px-10 bg-grey-lighten-4" fluid>
    <v-row>
      <!-- HEADER -->
      <v-col cols="12" class="d-flex align-center justify-space-between mb-4">
        <h2 class="text-h5 font-weight-medium text-grey-darken-3">Event Planner</h2>

        <v-dialog max-width="500">
          <template #activator="{ props }">
            <v-btn
              v-bind="props"
              class="text-none"
              color="indigo"
              variant="flat"
              prepend-icon="mdi-plus"
            >
              Create Event
            </v-btn>
          </template>

          <template #default="{ isActive }">
            <v-card rounded="lg" elevation="3">
              <v-card-title class="text-h6 text-grey-darken-3">Create New Event</v-card-title>

              <v-divider></v-divider>

              <v-card-text>
                <v-text-field
                  v-model="title"
                  label="Title"
                  variant="outlined"
                  density="comfortable"
                  class="mb-3"
                  hide-details
                  clearable
                />
                <v-text-field
                  v-model="inicio"
                  label="Start Date"
                  variant="outlined"
                  density="comfortable"
                  type="datetime-local"
                  class="mb-3"
                  hide-details
                />
                <v-text-field
                  v-model="fin"
                  label="End Date"
                  variant="outlined"
                  density="comfortable"
                  type="datetime-local"
                  hide-details
                />
              </v-card-text>

              <v-card-actions class="px-4 pb-4">
                <v-spacer />
                <v-btn
                  text
                  variant="text"
                  color="grey-darken-1"
                  @click="isActive.value = false"
                >
                  Cancel
                </v-btn>
                <v-btn
                  color="indigo"
                  variant="flat"
                  @click="saveEventsOnStore"
                >
                  Save
                </v-btn>
              </v-card-actions>
            </v-card>
          </template>
        </v-dialog>
      </v-col>

      <!-- CALENDAR -->
      <v-col cols="9">
        <v-sheet elevation="2" rounded="lg" class="pa-4 bg-white">
          <v-calendar
            ref="calendar"
            v-model="today"
            :events="events"
            color="indigo"
            type="week"
            event-color="indigo-lighten-2"
          ></v-calendar>
        </v-sheet>
      </v-col>

      <!-- SIDEBAR -->
      <v-col cols="3">
        <v-sheet elevation="2" rounded="lg" class="pa-4 bg-white text-center">
          <p class="text-subtitle-1 mb-2 font-weight-medium text-grey-darken-3">Resumen</p>
          <div class="d-flex justify-center align-center mb-4">
            <span class="text-h6 text-green-darken-2 mx-2">SI: {{ sis }}</span>
            <span class="text-h6 text-red-darken-2 mx-2">NO: {{ nos }}</span>
          </div>
          <Bar :options="chartOptions" :data="chartData" />
        </v-sheet>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import axios from 'axios'
import { Bar } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale)

const calendar = ref(null)
const today = ref(new Date())
const weekday = ref([0, 1, 2, 3, 4, 5, 6])

const title = ref('')
const inicio = ref('')
const fin = ref('')

const sis = ref(0)
const nos = ref(0)
const events = ref([])

const chartOptions = {
  responsive: true,
  plugins: {
    legend: { display: false },
  },
}

const chartData = computed(() => ({
  labels: ['SI', 'NO'],
  datasets: [
    {
      data: [sis.value, nos.value],
      backgroundColor: ['#43a04733', '#e5393533'],
      borderColor: ['#43a047', '#e53935'],
      borderWidth: 1,
    },
  ],
}))

function getEventsOnStore() {
  axios
    .get('http://localhost:8000/events')
    .then((response) => {
      sis.value = 0
      nos.value = 0
      events.value = []
      response.data.forEach((e) => {
        if (e.titulo === 'SI') sis.value++
        else nos.value++
        events.value.push({
          title: e.titulo,
          start: new Date(e.inicio),
          end: new Date(e.fin),
          allDay: true,
        })
      })
    })
    .catch(console.error)
}

function saveEventsOnStore() {
  axios
    .post('http://localhost:8000/events', {
      title: title.value,
      start: inicio.value,
      end: fin.value,
    })
    .then(() => getEventsOnStore())
    .catch(console.error)
}

onMounted(() => getEventsOnStore())
</script>

<style scoped>
/* Minimalist theme adjustments */
.v-card {
  background-color: #fafafa !important;
}
.v-btn {
  border-radius: 10px;
  text-transform: none;
  letter-spacing: 0.2px;
}
.v-calendar {
  font-size: 13px;
}
.text-h5, .text-h6 {
  font-weight: 500;
}
</style>
