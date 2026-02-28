<template>
  <section id="mobil" class="mobil-section">
    <div class="container">
      <div class="section-header">
        <span class="section-badge">🚗 Armada Kami</span>
        <h2 class="section-title">Pilihan Mobil Terbaik untuk Anda</h2>
        <p class="section-subtitle">
          Temukan mobil impian Anda dari koleksi armada terawat dan berkualitas tinggi
        </p>
      </div>

      <div v-if="cars.length" class="car-grid">
        <div 
          v-for="car in cars" 
          :key="car.id" 
          class="car-card fade-in"
        >
          <div class="car-image-wrapper">
            <img 
              :src="getImageUrl(car.images?.[0])" 
              :alt="car.name" 
              class="car-image" 
            />
            <div class="car-badge">Tersedia</div>
          </div>
          
          <div class="car-content">
            <div class="car-header">
              <h4 class="car-name">{{ car.brand }} {{ car.name }}</h4>
              <div class="car-year">{{ car.year }}</div>
            </div>
            
            <p class="car-description">{{ car.description }}</p>
            
            <div class="car-footer">
              <div class="car-price">
                <span class="price-label">Mulai dari</span>
                <span class="price-value">{{ formatPrice(car.price) }}</span>
                <span class="price-period">/hari</span>
              </div>
              
              <button @click="emitViewDetails(car.id)" class="booking-button">
                <span>Lihat Detail</span>
                <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
                  <path d="M6 12L10 8L6 4" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>

      <div v-else class="loading-state">
        <div class="spinner"></div>
        <p>Memuat data mobil...</p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, defineEmits } from 'vue';

const cars = ref([]);
const emits = defineEmits(['view-details']);

const API_URL = 'http://localhost:8000/api/cars';
const IMAGE_BASE_URL = 'http://localhost:8000/storage/';

const getImageUrl = (filename) => {
  return filename
    ? `${IMAGE_BASE_URL}${filename}`
    : 'https://via.placeholder.com/400x250/667eea/ffffff?text=No+Image';
}

const formatPrice = (price) => {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0,
  }).format(price);
}

const emitViewDetails = (carId) => {
  emits('view-details', carId);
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
.mobil-section {
  padding: 5rem 0;
  background: linear-gradient(to bottom, #ffffff 0%, #f8f9fa 100%);
}

.section-header {
  text-align: center;
  max-width: 700px;
  margin: 0 auto 4rem;
}

.section-badge {
  display: inline-block;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.1), rgba(118, 75, 162, 0.1));
  color: #667eea;
  padding: 0.5rem 1.25rem;
  border-radius: 50px;
  font-size: 0.9rem;
  font-weight: 600;
  margin-bottom: 1rem;
  border: 1px solid rgba(102, 126, 234, 0.2);
}

.section-title {
  font-size: clamp(2rem, 4vw, 2.5rem);
  color: #2c3e50;
  margin-bottom: 1rem;
  font-weight: 800;
}

.section-subtitle {
  font-size: 1.1rem;
  color: #7f8c8d;
  line-height: 1.7;
}

.car-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 2rem;
  padding-bottom: 2rem;
}

.car-card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  border: 1px solid rgba(0, 0, 0, 0.05);
}

.car-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 40px rgba(102, 126, 234, 0.2);
}

.car-image-wrapper {
  position: relative;
  width: 100%;
  height: 220px;
  overflow: hidden;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.car-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.car-card:hover .car-image {
  transform: scale(1.1);
}

.car-badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  color: #2ecc71;
  padding: 0.4rem 0.9rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 600;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.car-content {
  padding: 1.5rem;
}

.car-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 0.75rem;
}

.car-name {
  font-size: 1.35rem;
  font-weight: 700;
  color: #2c3e50;
  margin: 0;
  line-height: 1.3;
}

.car-year {
  background: #f0f3f7;
  color: #667eea;
  padding: 0.3rem 0.7rem;
  border-radius: 8px;
  font-size: 0.85rem;
  font-weight: 600;
}

.car-description {
  color: #7f8c8d;
  margin: 0.75rem 0 1.5rem;
  font-size: 0.95rem;
  line-height: 1.6;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  text-overflow: ellipsis;
  min-height: 3rem;
}

.car-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 1rem;
  border-top: 1px solid #e9ecef;
}

.car-price {
  display: flex;
  flex-direction: column;
}

.price-label {
  font-size: 0.75rem;
  color: #95a5a6;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.price-value {
  font-size: 1.4rem;
  font-weight: 800;
  color: #2c3e50;
  line-height: 1.2;
}

.price-period {
  font-size: 0.85rem;
  color: #7f8c8d;
}

.booking-button {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  border: none;
  border-radius: 10px;
  padding: 0.75rem 1.25rem;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}

.booking-button:hover {
  transform: translateX(4px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.loading-state {
  text-align: center;
  padding: 4rem 2rem;
}

.spinner {
  width: 50px;
  height: 50px;
  margin: 0 auto 1rem;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #667eea;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.loading-state p {
  color: #7f8c8d;
  font-size: 1.1rem;
}

/* Responsive */
@media (max-width: 768px) {
  .mobil-section {
    padding: 4rem 0;
  }

  .car-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .car-footer {
    flex-direction: column;
    gap: 1rem;
    align-items: stretch;
  }

  .booking-button {
    width: 100%;
    justify-content: center;
  }
}
</style>