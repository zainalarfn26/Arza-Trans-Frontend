<template>
  <section id="mobil" class="mobil-section">
    <h2 class="section-title">Mobil Tersedia</h2>

    <div v-if="cars.length" class="car-grid">
      <div v-for="car in cars" :key="car.id" class="car-card">
        <img :src="getImageUrl(car.images?.[0])" :alt="car.name" class="car-image" />
        <div class="car-content">
          <h4>{{ car.brand }} - {{ car.name }}</h4>
          <p class="car-description">{{ car.description }}</p>
          <p><strong>Tahun:</strong> {{ car.year }} | <strong>{{ formatPrice(car.price) }}</strong></p>
          <button @click="emitViewDetails(car.id)" class="booking-button">
            Lihat Detail
          </button>
        </div>
      </div>
    </div>

    <div v-else class="section-title">Memuat data mobil...</div>
  </section>
</template>

<script setup>
import { ref, onMounted, defineEmits } from 'vue'; // IMPORT defineEmits

const cars = ref([]);
const emits = defineEmits(['view-details']); // Definisikan event yang akan di-emit

const API_URL = 'http://localhost:8000/api/cars';
const IMAGE_BASE_URL = 'http://localhost:8000/storage/';

const getImageUrl = (filename) => {
  return filename
    ? `${IMAGE_BASE_URL}${filename}`
    : 'https://via.placeholder.com/300x180';
}

const formatPrice = (price) => {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0,
  }).format(price);
}

// Fungsi ini TIDAK lagi melakukan full page reload
const emitViewDetails = (carId) => {
  emits('view-details', carId); // Mengirimkan event ke komponen induk (App.vue)
}

onMounted(async () => {
  try {
    const res = await fetch(API_URL);
    if (!res.ok) {
      throw new Error(`HTTP error! status: ${res.status}`);
    }
    const data = await res.json();
    cars.value = data;
  } catch (err) {
    console.error('Gagal mengambil data mobil:', err);
  }
});
</script>

<style scoped>
/* Styling for the MobilSection component */
.mobil-section {
  padding: 4rem 2rem;
  background: #fff;
}

.section-title {
  text-align: center;
  font-size: 2rem;
  color: #2c3e50;
  margin-bottom: 2rem;
}

.car-grid {
  display: flex;
  overflow-x: auto; /* Enables horizontal scrolling */
  gap: 1.5rem;
  padding-bottom: 1rem;
  scroll-snap-type: x mandatory; /* Improves scroll experience */
  -webkit-overflow-scrolling: touch; /* For smoother scrolling on iOS */
}

.car-card {
  min-width: 280px; /* Minimum width for each card */
  flex-shrink: 0; /* Prevents cards from shrinking */
  scroll-snap-align: start; /* Aligns cards when scrolling */
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
  background: white;
  transition: transform 0.3s, box-shadow 0.3s;
}

.car-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

.car-image {
  width: 100%;
  height: 180px;
  object-fit: cover; /* Ensures image covers the area without distortion */
}

.car-content {
  padding: 1.2rem;
}

h4 {
  font-size: 1.25rem;
  color: #34495e;
  margin-bottom: 0.5rem;
}

.car-description {
  color: #7f8c8d;
  margin: 1rem 0;
  font-size: 0.95rem;
  line-height: 1.5;
  /* Optional: Limit description to a few lines */
  display: -webkit-box;
  -webkit-line-clamp: 3; /* Show up to 3 lines */
  -webkit-box-orient: vertical;
  overflow: hidden;
  text-overflow: ellipsis;
}

p strong {
  color: #2c3e50;
}

.booking-button {
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.75rem 1.5rem;
  width: 100%;
  font-weight: 550;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 1rem;
}

.booking-button:hover {
  background-color: #2980b9;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

/* Scrollbar styling for webkit browsers */
.car-grid::-webkit-scrollbar {
  height: 8px;
}
.car-grid::-webkit-scrollbar-thumb {
  background: #ccc;
  border-radius: 10px;
}
.car-grid::-webkit-scrollbar-track {
  background: transparent;
}

@media (max-width: 480px) {
  .booking-button {
    padding: 0.6rem 1rem;
    font-size: 0.9rem;
  }
}
</style>