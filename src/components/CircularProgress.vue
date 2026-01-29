<template>
  <div
      class="progress"
      role="progressbar"
      :aria-valuenow="normalizedValue"
      aria-valuemin="0"
      aria-valuemax="100"
  >
    <svg
        :width="size"
        :height="size"
        :viewBox="`0 0 ${size} ${size}`"
    >
      <!-- background -->
      <circle
          class="bg"
          :cx="center"
          :cy="center"
          :r="radius"
          :stroke-width="stroke"
      />

      <!-- progress -->
      <circle
          class="bar"
          :cx="center"
          :cy="center"
          :r="radius"
          :stroke-width="stroke"
          :stroke-dasharray="circumference"
          :stroke-dashoffset="dashOffset"
          :stroke="fillColor"
      />
    </svg>

    <span class="label">{{ centerContent }}</span>
  </div>
</template>

<script setup lang="ts">
import { computed, defineProps } from 'vue'

interface Props {
  value: number
  size?: number
  stroke?: number
}

const props = defineProps<Props>()

const size = computed(() => props.size ?? 150)
const stroke = computed(() => props.stroke ?? 5)

const normalizedValue = computed(() =>
    Math.min(100, Math.max(0, props.value))
)

const center = computed(() => size.value / 2)
const radius = computed(() => (size.value - stroke.value) / 2)
const circumference = computed(() => 2 * Math.PI * radius.value)

const dashOffset = computed(() =>
    circumference.value * (1 - normalizedValue.value / 100)
)

// Цвет по диапазонам
const fillColor = computed(() => {
  const v = normalizedValue.value
  if (v <= 25) return '#5788d3'
  if (v <= 50) return '#f3060c'
  if (v <= 75) return 'rgba(187,136,21,0.95)'
  return '#11b630'
})

// Контент в центре
const centerContent = computed(() => {
  const v = normalizedValue.value
  if (v <= 25) return `${v}%`
  if (v <= 50) return '✖'
  if (v <= 75) return '!'
  return '✔'
})
</script>

<style scoped>
.progress {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

svg {
  transform: rotate(-90deg);
}

circle {
  fill: none;
  transition: stroke-dashoffset 0.6s ease, stroke 0.4s ease;
}

.bg {
  stroke: #e5e7eb;
}

.label {
  position: absolute;
  font-weight: 600;
  font-size: 16px;
}
</style>
