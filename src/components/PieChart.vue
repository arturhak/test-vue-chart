<template v-if="data">
  <Pie :data="data" :options="options"  class="pie"/>
</template>

<script setup lang="ts">
import { Pie } from 'vue-chartjs'
import { Chart as ChartJS, ArcElement, Tooltip, Legend } from 'chart.js'
import {defineProps} from "vue";

ChartJS.register(ArcElement, Tooltip, Legend)

defineProps<{
  data: any
  options?: any
}>()
</script>

<style>
.pie {
  width: 550px!important;
  height: 550px!important;
}
@media (max-width: 768px) {
  .pie {
    width: 300px!important;
    height: 300px!important;
  }
}
</style>
