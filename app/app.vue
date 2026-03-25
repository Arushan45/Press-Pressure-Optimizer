<template>
  <v-container fluid class="bg-grey-darken-4 text-white pa-6 rounded-xl">
    <v-row>
      <v-col cols="12">
        <h2 class="text-h4 font-weight-bold mb-2 text-primary">Press Pressure Optimizer</h2>
        <p class="text-subtitle-1 text-grey-lighten-1">Dynamic compaction control based on incoming powder moisture.</p>
      </v-col>
    </v-row>

    <v-row>
      <v-col cols="12" md="6">
        <v-card class="bg-grey-darken-3 pa-5 rounded-lg h-100" elevation="4">
          <h3 class="text-h6 mb-4">Live Sensor Inputs</h3>
          
          <div class="mb-6">
            <div class="d-flex justify-space-between mb-2">
              <span class="text-body-1">Powder Moisture (%)</span>
              <span class="text-h6 font-weight-bold text-info">{{ moisture.toFixed(1) }}%</span>
            </div>
            <v-slider
              v-model="moisture"
              :min="4.0"
              :max="8.0"
              :step="0.1"
              color="info"
              track-color="grey-darken-1"
              thumb-label
            ></v-slider>
          </div>

          <div class="mb-6">
            <div class="d-flex justify-space-between mb-2">
              <span class="text-body-1">Hydraulic Pressure (kg/cm²)</span>
              <span class="text-h6 font-weight-bold text-warning">{{ pressure }}</span>
            </div>
            <v-slider
              v-model="pressure"
              :min="300"
              :max="600"
              :step="5"
              color="warning"
              track-color="grey-darken-1"
              thumb-label
            ></v-slider>
          </div>

          <v-divider class="my-4 border-opacity-50"></v-divider>

          <h3 class="text-h6 mb-4">AI Prediction Outputs</h3>
          
          <div class="d-flex align-center justify-space-between mb-4">
            <span class="text-body-1">Predicted Green Density:</span>
            <v-chip size="large" :color="densityColor" variant="flat" class="font-weight-bold">
              {{ greenDensity.toFixed(2) }} g/cm³
            </v-chip>
          </div>

          <div class="d-flex align-center justify-space-between">
            <span class="text-body-1">Tile Status:</span>
            <v-chip size="large" :color="statusColor" variant="elevated" class="text-uppercase font-weight-bold">
              {{ tileStatus }}
            </v-chip>
          </div>
        </v-card>
      </v-col>

      <v-col cols="12" md="6">
        <v-card class="bg-grey-darken-3 pa-5 rounded-lg h-100 d-flex flex-column align-center justify-center" elevation="4">
          <h3 class="text-h6 mb-4 align-self-start">Operating Window</h3>
          
          <div class="position-relative bg-grey-darken-4 rounded border" style="width: 100%; height: 300px; overflow: hidden;">
            <svg width="100%" height="100%" viewBox="0 0 100 100" preserveAspectRatio="none" class="position-absolute">
              <polygon points="0,70 50,20 100,0 100,100 0,100" fill="rgba(76, 175, 80, 0.15)" />
            </svg>
            
            <div class="position-absolute text-caption text-grey pa-2" style="bottom: 0; left: 50%; transform: translateX(-50%);">Moisture &rarr;</div>
            <div class="position-absolute text-caption text-grey pa-2" style="top: 50%; left: 0; transform: translateY(-50%) rotate(-90deg); transform-origin: left center;">Pressure &rarr;</div>

            <div 
              class="position-absolute rounded-circle" 
              :style="dotStyle"
            ></div>
          </div>
          <div class="text-caption text-grey-lighten-1 mt-3 text-center">
            The moving dot represents the current machine state. Keep the dot within the green optimal zone to prevent defects.
          </div>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import { ref, computed } from 'vue'

// Reactive State
const moisture = ref(5.5)
const pressure = ref(400)

// Physics/Math Model
const greenDensity = computed(() => {
  // Density = (Pressure * 0.003) + (Moisture * 0.05) + 0.5
  return (pressure.value * 0.003) + (moisture.value * 0.05) + 0.5
})

// Status Logic
const tileStatus = computed(() => {
  if (pressure.value > (moisture.value * 85)) {
    return 'Micro-cracking (Springback)'
  } else if (greenDensity.value < 1.90) {
    return 'Low Strength (Crumbling)'
  } else {
    return 'Optimal'
  }
})

// Styling Computed Properties
const statusColor = computed(() => {
  if (tileStatus.value.includes('Micro-cracking')) return 'error'
  if (tileStatus.value.includes('Low Strength')) return 'warning'
  return 'success'
})

const densityColor = computed(() => {
  if (greenDensity.value >= 1.95 && greenDensity.value <= 2.05) return 'success'
  return 'grey-darken-1'
})

// Calculate dot position on the SVG graph mapping 
// X: Moisture (4.0 to 8.0) -> (0% to 100%)
// Y: Pressure (300 to 600) -> (100% to 0% inverted for screen coords)
const dotStyle = computed(() => {
  const xPercent = ((moisture.value - 4.0) / (8.0 - 4.0)) * 100
  const yPercent = 100 - (((pressure.value - 300) / (600 - 300)) * 100)
  
  return {
    left: `${Math.max(0, Math.min(100, xPercent))}%`,
    top: `${Math.max(0, Math.min(100, yPercent))}%`,
    width: '16px',
    height: '16px',
    backgroundColor: statusColor.value === 'success' ? '#4CAF50' : '#F44336',
    border: '2px solid white',
    transform: 'translate(-50%, -50%)',
    transition: 'all 0.3s ease-out',
    boxShadow: '0 0 10px rgba(255,255,255,0.5)'
  }
})
</script>