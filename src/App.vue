<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4">Моя коллекция</h1>

    <!-- Форма добавления -->
    <div class="row">
      <div class="col-md-8 offset-md-2">
        <form @submit.prevent="addBook" class="mb-4 p-4 border rounded bg-light">
          <div class="mb-3">
            <label class="form-label">Название *</label>
            <input
              v-model="newBook.title"
              type="text"
              class="form-control"
              required
            />
          </div>
          
          <div class="mb-3">
            <label class="form-label">Описание *</label>
            <textarea
              v-model="newBook.description"
              class="form-control"
              rows="2"
              required
            ></textarea>
          </div>

          <div class="mb-3">
            <label class="form-label">Загрузить фото</label>
            <input
              ref="fileInput"
              @change="handleFileUpload"
              type="file"
              class="form-control"
              accept="image/*"
            />
          </div>

          <!-- Превью загруженного файла -->
          <div v-if="filePreview" class="mt-2 text-center">
            <p class="mb-1">Превью загруженного файла:</p>
            <img 
              :src="filePreview" 
              class="img-thumbnail" 
              style="max-height: 100px;"
              alt="Превью файла"
            />
            <button 
              @click="clearFilePreview" 
              type="button"
              class="btn btn-sm btn-outline-danger ms-2"
            >
              ✕
            </button>
          </div>

          <div class="mt-3">
            <button class="btn btn-success w-100" type="submit">
              + Добавить
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- Кнопки сортировки -->
    <div class="d-flex justify-content-center gap-2 mb-3">
      <button 
        @click="sortBy('title')" 
        class="btn btn-sm"
        :class="sortKey === 'title' ? 'btn-primary' : 'btn-outline-primary'"
      >
        Сортировать по названию
        <span v-if="sortKey === 'title' && hasSorted" class="ms-1">
          {{ sortDirection === 'asc' ? '↑' : '↓' }}
        </span>
      </button>
      <button 
        @click="sortBy('id')" 
        class="btn btn-sm"
        :class="sortKey === 'id' ? 'btn-secondary' : 'btn-outline-secondary'"
      >
        Сортировать по дате
        <span v-if="sortKey === 'id' && hasSorted" class="ms-1">
          {{ sortDirection === 'asc' ? '↑' : '↓' }}
        </span>
      </button>
    </div>

    <!-- Карточки книг -->
    <div class="row">
      <div
        v-for="book in sortedBooks"
        :key="book.id"
        class="col-md-4 col-sm-6 mb-4"
      >
        <div class="card h-100 shadow-sm">
          <!-- Отображение изображения -->
          <div class="card-img-top" style="height: 200px; background-color: #f8f9fa; overflow: hidden;">
            <!-- Если есть изображение и нет ошибки -->
            <img
              v-if="book.imageData && !book.imageError"
              :src="book.imageData"
              @error="book.imageError = true"
              class="w-100 h-100"
              style="object-fit: cover;"
              alt="Обложка"
            />
            <!-- Если есть изображение, но ошибка загрузки -->
            <div v-else-if="book.imageData && book.imageError" class="d-flex align-items-center justify-content-center h-100">
              <span class="text-muted">Ошибка загрузки</span>
            </div>
            <!-- Если нет изображения -->
            <div v-else class="d-flex align-items-center justify-content-center h-100">
              <span class="text-muted">Нет фото</span>
            </div>
          </div>
          
          <div class="card-body d-flex flex-column">
            <h5 class="card-title">{{ book.title }}</h5>
            <p class="card-text flex-grow-1">{{ book.description }}</p>
            
            <!-- Нижняя часть карточки с кнопкой удаления и датой -->
            <div class="d-flex justify-content-between align-items-center mt-2">
              <button
                @click="removeBook(book.id)"
                class="btn btn-sm btn-danger"
              >
                Удалить
              </button>
              <small class="text-muted">
                {{ formatDate(book.date) }}
              </small>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const books = ref([])
const fileInput = ref(null)

// Состояние формы
const newBook = ref({
  title: '',
  description: '',
  imageUrl: '',
})

const filePreview = ref(null)
const urlPreview = ref(null)
const urlError = ref('')

// Состояние сортировки
const sortKey = ref('id') // поле для сортировки
const sortDirection = ref('desc') // направление сортировки: 'asc' или 'desc'
const hasSorted = ref(false) // был ли хотя бы один клик по кнопкам сортировки

// Форматирование даты
const formatDate = (timestamp) => {
  const date = new Date(timestamp)
  const day = date.getDate().toString().padStart(2, '0')
  const month = (date.getMonth() + 1).toString().padStart(2, '0')
  const year = date.getFullYear()
  const hours = date.getHours().toString().padStart(2, '0')
  const minutes = date.getMinutes().toString().padStart(2, '0')
  
  return `${day}.${month}.${year} ${hours}:${minutes}`
}

const handleUrlError = () => {
  urlError.value = 'Не удалось загрузить изображение по ссылке'
  // Не очищаем превью, просто показываем ошибку
}

// Обработка загрузки файла
const handleFileUpload = (event) => {
  const file = event.target.files[0]
  if (file) {
    const reader = new FileReader()
    reader.onload = (e) => {
      filePreview.value = e.target.result
      // Очищаем URL, если выбран файл
      newBook.value.imageUrl = ''
      urlPreview.value = null
    }
    reader.readAsDataURL(file)
  }
}

const clearFilePreview = () => {
  filePreview.value = null
  if (fileInput.value) {
    fileInput.value.value = ''
  }
}

// Добавление
const addBook = () => {
  if (!newBook.value.title || !newBook.value.description) return

  // Определяем источник изображения
  let imageData = null
  
  if (filePreview.value) {
    // Используем загруженный файл
    imageData = filePreview.value
  } else if (newBook.value.imageUrl) {
    // Используем URL
    imageData = newBook.value.imageUrl
  }
  // Если ничего не выбрано, imageData остаётся null

  books.value.push({
    id: Date.now(),
    date: Date.now(), // добавляем дату создания
    title: newBook.value.title,
    description: newBook.value.description,
    imageData: imageData,
    imageError: false // для отслеживания ошибок загрузки
  })
  
  // Сброс формы
  newBook.value = { title: '', description: '', imageUrl: '' }
  clearFilePreview()
  urlPreview.value = null
  urlError.value = ''
}

const removeBook = (id) => {
  books.value = books.value.filter(book => book.id !== id)
}

// Сортировка с переключением направления
const sortBy = (key) => {
  // Отмечаем, что была сортировка
  hasSorted.value = true
  
  if (sortKey.value === key) {
    // Если сортируем по тому же полю, меняем направление
    sortDirection.value = sortDirection.value === 'asc' ? 'desc' : 'asc'
  } else {
    // Если сортируем по новому полю, устанавливаем новое поле и направление по умолчанию
    sortKey.value = key
    sortDirection.value = key === 'title' ? 'asc' : 'desc' // title по алфавиту (asc), дата новые сверху (desc)
  }
}

const sortedBooks = computed(() => {
  const sortedArray = [...books.value]
  
  if (sortKey.value === 'title') {
    sortedArray.sort((a, b) => {
      const comparison = a.title.localeCompare(b.title)
      return sortDirection.value === 'asc' ? comparison : -comparison
    })
  } else {
    // Сортировка по дате (используем поле date вместо id)
    sortedArray.sort((a, b) => {
      const comparison = a.date - b.date
      return sortDirection.value === 'asc' ? comparison : -comparison
    })
  }
  
  return sortedArray
})
</script>

<style scoped>
.card {
  transition: transform 0.2s;
}
.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.1) !important;
}
.img-thumbnail {
  max-width: 100%;
  height: auto;
}
.card-body {
  position: relative;
}
small.text-muted {
  font-size: 0.75rem;
  opacity: 0.8;
}
</style>