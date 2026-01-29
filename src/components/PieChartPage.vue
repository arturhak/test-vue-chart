<template>
  <div class="page">
    <h1>Круговая диаграмма</h1>

    <div class="container">
      <!-- Список секторов -->
      <div class="list">
        <ul>
          <li v-for="(item, index) in items" :key="index" class="list-item">
            <div class="list-item-text">
              <span>{{ item.label }}</span> <span>|</span> <span>{{ item.value }}%</span> <span>|</span>
              <span class="dot" :style="{ backgroundColor: item.color }"></span>
            </div>

            <div class="btn-group">
                <img
                    @click="editItem(index)"
                    src="../assets/icons/edit.svg"
                    alt="icon"
                    width="24"
                    height="24"
                    style="cursor: pointer"
                >
              <img
                  @click="deleteItem(index)"
                  src="../assets/icons/trash.svg"
                  alt="icon"
                  width="24"
                  height="24"
                  style="cursor: pointer"
              >
            </div>

          </li>
        </ul>
        <button class="add-btn" @click="openModal">Добавить сектор</button>
      </div>

      <!-- Диаграмма -->
      <div class="chart">
        <PieChart
            v-if="items.length"
            :data="chartData"
            :options="chartOptions"
        />
      </div>
    </div>

    <!-- Модальное окно -->
    <div v-if="showModal" class="modal-overlay">
      <div class="modal">
        <h3>{{ editIndex !== null ? 'Редактировать сектор' : 'Добавить сектор' }}</h3>
        <form @submit.prevent="submitForm">
          <div class="form-row">
            <label>Наименование</label>
            <input v-model="form.label" type="text" required/>
          </div>
          <div class="form-row">
            <label>Значение (%)</label>
            <input v-model.number="form.value" type="number" min="0" max="100" required/>
          </div>
          <!-- Chrome рендерится только когда showModal=true и form.color определен -->
          <div class="form-row">
            <label>Цвет</label>
            <Chrome :key="form.color" v-model="form.color"/>
          </div>
          <div class="modal-buttons">
            <button type="submit">{{ editIndex !== null ? 'Сохранить' : 'Добавить' }}</button>
            <button type="button" @click="closeModal">Отменить</button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import {ref, reactive, computed} from 'vue'
import PieChart from '@/components/PieChart.vue'
import {Chrome} from '@ckpack/vue-color'

// Тип сектора
type Sector = { label: string; value: number; color: string }

// Список секторов
const items = ref<Sector[]>([
  {label: 'Сектор-1', value: 25, color: '#ec407a'},
  {label: 'Сектор-2', value: 25, color: '#ffca28'},
  {label: 'Сектор-3', value: 25, color: '#26c6da'}
])

// Форма
const form = reactive({
  label: '',
  value: 0,
  color: {hex: '#5788d3'} // теперь объект
})

const showModal = ref(false)
const editIndex = ref<number | null>(null)

// Модальное окно
const openModal = () => {
  resetForm()
  showModal.value = true
}
const closeModal = () => {
  resetForm()
  showModal.value = false
  editIndex.value = null
}

// Сброс формы
const resetForm = () => {
  form.label = ''
  form.value = 0
  form.color.hex = '#5788d3' // всегда корректный HEX
}

// Добавление/редактирование
const submitForm = () => {
  const data: Sector = {
    label: form.label,
    value: form.value,
    color: form.color.hex || '#000000' // fallback на черный
  }
  if (editIndex.value !== null) items.value[editIndex.value] = data
  else items.value.push(data)
  closeModal()
}

// Редактирование
const editItem = (index: number) => {
  const item = items.value[index]
  form.label = item.label
  form.value = item.value
  form.color.hex = item.color || '#000000'
  editIndex.value = index
  showModal.value = true
}

// Удаление
const deleteItem = (index: number) => {
  items.value.splice(index, 1)
  if (editIndex.value === index) closeModal()
}

// Данные для диаграммы
const chartData = computed(() => ({
  labels: items.value.map(i => i.label),
  datasets: [
    {
      data: items.value.map(i => i.value),
      backgroundColor: items.value.map(i => i.color),
      borderWidth: 1
    }
  ]
}))

// Опции графика
const chartOptions = {
  responsive: true,
  animation: {duration: 600},
  plugins: {
    legend: {position: 'bottom'}
  }
}
</script>

<style scoped>
.page {
  width: 70%;
  margin: 0 auto;
  padding: 20px;

}

h1 {
  text-align: left
}

.container {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  width: 100%;
  justify-content: space-between
}

.list {
  display: flex;
  flex-direction: column
}

.list ul {
  list-style: none;
  padding-left: 0;
}

.list li {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 6px;
}

.dot {
  width: 25px;
  height: 25px;
  border-radius: 50%;
  display: inline-block;
}

.add-btn {
  margin-top: 10px;
  padding: 6px 12px;
  cursor: pointer;
  background-color: #1B84FF;
  border-radius: 8px;
  border: unset;
  height: 60px;
  width: 541px;
  font-family: Inter;
  font-weight: 400;
  font-size: 16px;
  line-height: 24px;
  letter-spacing: 0;
  color: #FFFFFF;
}

.chart {
  min-width: 300px;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.4);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 100;
}

.modal {
  background: #fff;
  padding: 20px;
  border-radius: 8px;
  width: 300px;
}

.modal h3 {
  margin-top: 0;

}

.form-row {
  margin-bottom: 10px;
  display: flex;
  flex-direction: column;
}

.form-row label {
  font-weight: 600;
  margin-bottom: 4px;
}

.modal-buttons {
  display: flex;
  justify-content: space-between;
  margin-top: 10px;
}

.modal-buttons button {
  padding: 6px 12px;
  cursor: pointer;
}

.list-item {
  display: flex;
  background-color: #DBDFE933;
  padding: 20px;
  justify-content: space-between;
  border-radius: 8px;

}
.list-item-text {
  font-family: Inter;
  font-weight: 400;
  line-height: 24px;
  letter-spacing: 0;
  display: flex;
  gap: 25px;
  color: #252F4A;;
  align-items: center;
}
.btn-group {
  display: flex;
  gap: 20px;
  align-items: center;
}

@media (max-width: 700px) {
  .container {
    flex-direction: column;
    align-items: center;
  }
}

@media (max-width: 1240px) {
  .page {
    width: 80%;
  }
}

@media (max-width: 540px) {
  .page {
    width: auto;
  }
}
@media (max-width: 768px) {
  .add-btn {
    width: unset;
  }
}
@media (max-width: 768px) {
  .list-item {
    padding: 16px;
  }
  .list-item-text {
    gap: 16px
  }
}
</style>
