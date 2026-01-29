<template>
  <div class="demo">
    <CircularProgress
        :value="Number(value)"
    />

    <input type="range" min="0" max="100" v-model="value" />

    <PieChartPage />

  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import CircularProgress from './CircularProgress.vue'
import PieChartPage from "./PieChartPage.vue";

const value = ref(0)
</script>

<style scoped>
.demo {
  display: flex;
  flex-direction: column;
  gap: 16px;
  align-items: center;
}
</style>
