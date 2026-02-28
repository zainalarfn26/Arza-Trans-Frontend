<template>
  <div class="car-detail-wrapper">
    <div v-if="car" class="detail-container">
      <div class="detail-card">
        <div class="detail-content">
          <!-- Kolom Gambar -->
          <div class="image-column">
            <div v-if="car.images && car.images.length > 0">
              <div id="carouselExampleIndicators" class="carousel-modern" data-bs-ride="carousel">
                <div class="carousel-indicators">
                  <button type="button" data-bs-target="#carouselExampleIndicators" :data-bs-slide-to="index"
                          :class="{ 'active': index === 0 }" :aria-current="index === 0 ? 'true' : null"
                          :aria-label="'Slide ' + (index + 1)" v-for="(image, index) in car.images" :key="index"></button>
                </div>
                <div class="carousel-inner">
                  <div v-for="(image, index) in car.images" :key="index"
                       class="carousel-item" :class="{ 'active': index === 0 }">
                    <img :src="getImageUrl(image)" class="carousel-img" :alt="car.name">
                  </div>
                </div>
                <button v-if="car.images.length > 1" class="carousel-control-prev" type="button" data-bs-target="#carouselExampleIndicators" data-bs-slide="prev">
                  <span class="carousel-control-prev-icon" aria-hidden="true"></span>
                  <span class="visually-hidden">Previous</span>
                </button>
                <button v-if="car.images.length > 1" class="carousel-control-next" type="button" data-bs-target="#carouselExampleIndicators" data-bs-slide="next">
                  <span class="carousel-control-next-icon" aria-hidden="true"></span>
                  <span class="visually-hidden">Next</span>
                </button>
              </div>
            </div>
            <div v-else>
              <img src="https://via.placeholder.com/600x400?text=No+Image" class="carousel-img" alt="No Image">
            </div>
          </div>

          <!-- Kolom Detail -->
          <div class="info-column">
            <div class="brand-badge">{{ car.brand }}</div>
            <h1 class="car-title">{{ car.name }}</h1>
            <p class="car-type">
              <i class="fas fa-car"></i>
              <span>{{ car.type ? car.type.name : 'N/A' }}</span>
            </p>
            <div class="price-tag">{{ formatPrice(car.price) }}<span class="price-period">/hari</span></div>

            <div class="description-box">
              <h2 class="section-title">Deskripsi</h2>
              <p class="description-text">{{ car.description }}</p>
            </div>

            <div class="info-grid">
              <div class="info-box">
                <p class="info-label">Tahun Produksi</p>
                <p class="info-value">{{ car.year }}</p>
              </div>
              <div class="info-box">
                <p class="info-label">Status Ketersediaan</p>
                <p class="info-value" :class="car.status === 'available' ? 'status-available' : 'status-unavailable'">
                   {{ car.status === 'available' ? 'Tersedia' : 'Tidak Tersedia' }}
                </p>
              </div>
            </div>

            <button @click="redirectToBookingFormPage"
                    class="btn-booking"
                    :disabled="car.status !== 'available'">
              {{ car.status === 'available' ? 'Booking Sekarang' : 'Mobil Tidak Tersedia' }}
            </button>

            <a :href="getWhatsAppLink()" target="_blank" class="btn-whatsapp">
               <i class="fab fa-whatsapp"></i> Hubungi via WhatsApp
            </a>
          </div>
        </div>
      </div>
    </div>
    <div v-else-if="loading" class="loading-state">
      <div class="spinner"></div>
      <p>Memuat detail mobil...</p>
    </div>
    <div v-else class="error-state">
      <i class="fas fa-exclamation-circle"></i>
      <p>Mobil tidak ditemukan atau terjadi kesalahan.</p>
      <a href="/" class="btn-back">Kembali ke Beranda</a>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue';
import axios from 'axios';

const props = defineProps({
  carId: {
    type: Number,
    required: true
  }
});

const car = ref(null);
const loading = ref(true);

const API_BASE_URL = 'http://localhost:8000';
const WHATSAPP_NUMBER = '6281556598590'; // Ganti dengan nomor WhatsApp Anda

const getImageUrl = (imagePath) => {
  return imagePath ? `${API_BASE_URL}/storage/${imagePath}` : 'https://via.placeholder.com/600x400?text=Gambar+Tidak+Tersedia';
};

const formatPrice = (price) => {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0,
  }).format(price);
};

const redirectToBookingFormPage = () => {
  if (car.value && car.value.status === 'available') {
    window.location.href = `${API_BASE_URL}/user/bookings/create/${car.value.id}`;
  }
};

const getWhatsAppLink = () => {
  const message = `Halo, saya tertarik dengan mobil ${car.value.brand} ${car.value.name} (Tahun ${car.value.year}, Harga Rp${formatPrice(car.value.price)}/hari) yang Anda iklankan. Apakah mobil ini masih tersedia?`;
  return `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;
};

const fetchCarDetails = async (id) => {
  loading.value = true;
  car.value = null;
  try {
    const response = await axios.get(`${API_BASE_URL}/api/cars/${id}`);
    car.value = response.data;
  } catch (error) {
    console.error('Gagal mengambil detail mobil:', error);
    car.value = null;
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  if (props.carId) {
    fetchCarDetails(props.carId);
  }
});

watch(car, (newCar) => {
  if (newCar && newCar.images && newCar.images.length > 0) {
    // Watcher ini umumnya tidak perlu diubah untuk Bootstrap Carousel.
  }
});
</script>

<style scoped>
.car-detail-wrapper {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 6rem 0 3rem;
}

.detail-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

.detail-card {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.detail-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0;
}

@media (max-width: 768px) {
  .detail-content {
    grid-template-columns: 1fr;
  }
}

.image-column {
  background: #f8f9fa;
  padding: 2rem;
}

.carousel-modern {
  border-radius: 15px;
  overflow: hidden;
  height: 380px;
}

.carousel-img {
  width: 100%;
  height: 380px;
  object-fit: cover;
  display: block;
}

.info-column {
  padding: 2rem;
}

.brand-badge {
  display: inline-block;
  padding: 0.4rem 1.2rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 20px;
  font-weight: 600;
  font-size: 0.85rem;
  margin-bottom: 0.75rem;
}

.car-title {
  font-size: 1.75rem;
  font-weight: 700;
  color: #1a202c;
  margin-bottom: 1rem;
  line-height: 1.2;
}

.car-type {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  color: #718096;
  font-size: 1rem;
  margin-bottom: 1.5rem;
}

.car-type i {
  color: #667eea;
  font-size: 1.3rem;
}

.car-type span {
  font-weight: 600;
}

.price-tag {
  font-size: 2rem;
  font-weight: 700;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 1.5rem;
}

.price-period {
  font-size: 1rem;
  font-weight: 500;
  color: #718096;
}

.description-box {
  background: #f8f9fa;
  padding: 1.25rem;
  border-radius: 12px;
  margin-bottom: 1.25rem;
  border-left: 4px solid #667eea;
}

.section-title {
  font-size: 1.1rem;
  font-weight: 700;
  color: #1a202c;
  margin-bottom: 0.5rem;
}

.description-text {
  color: #4a5568;
  line-height: 1.7;
  margin: 0;
}

.info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.info-box {
  background: #f8f9fa;
  padding: 1rem;
  border-radius: 12px;
  transition: transform 0.3s ease;
}

.info-box:hover {
  transform: translateY(-3px);
}

.info-label {
  color: #718096;
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 0.4rem;
}

.info-value {
  color: #1a202c;
  font-size: 1.1rem;
  font-weight: 700;
  margin: 0;
}

.status-available {
  color: #10b981;
}

.status-unavailable {
  color: #ef4444;
}

.btn-booking {
  width: 100%;
  padding: 1rem;
  background: linear-gradient(135deg, #10b981 0%, #059669 100%);
  color: white;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-bottom: 1rem;
}

.btn-booking:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(16, 185, 129, 0.4);
}

.btn-booking:disabled {
  background: linear-gradient(135deg, #9ca3af 0%, #6b7280 100%);
  cursor: not-allowed;
  opacity: 0.6;
}

.btn-whatsapp {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
  width: 100%;
  padding: 1rem;
  background: #25d366;
  color: white;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.3s ease;
}

.btn-whatsapp:hover {
  background: #1da851;
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(37, 211, 102, 0.4);
  color: white;
}

.btn-whatsapp i {
  font-size: 1.2rem;
}

.loading-state,
.error-state {
  text-align: center;
  padding: 4rem 2rem;
  color: white;
}

.spinner {
  width: 50px;
  height: 50px;
  margin: 0 auto 1.5rem;
  border: 4px solid rgba(255, 255, 255, 0.3);
  border-top-color: white;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.loading-state p,
.error-state p {
  font-size: 1.1rem;
  margin: 1rem 0;
}

.error-state i {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.btn-back {
  display: inline-block;
  margin-top: 1.5rem;
  padding: 0.75rem 2rem;
  background: white;
  color: #667eea;
  border-radius: 10px;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.3s ease;
}

.btn-back:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(255, 255, 255, 0.3);
  color: #667eea;
}
</style>