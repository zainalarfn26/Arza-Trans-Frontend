<template>
  <div class="bg-blue-50 min-h-screen py-10 pt-16">
    <div v-if="car" class="container mx-auto px-4">
      <div class="card shadow-lg rounded-xl overflow-hidden">
        <div class="row g-0">
          <div class="col-md-6 p-4">
            <div v-if="car.images && car.images.length > 0">
              <div id="carouselExampleIndicators" class="carousel slide rounded-md overflow-hidden" data-bs-ride="carousel" style="height: 400px;">
                <div class="carousel-indicators">
                  <button type="button" data-bs-target="#carouselExampleIndicators" :data-bs-slide-to="index"
                          :class="{ 'active': index === 0 }" :aria-current="index === 0 ? 'true' : null"
                          :aria-label="'Slide ' + (index + 1)" v-for="(image, index) in car.images" :key="index"></button>
                </div>
                <div class="carousel-inner">
                  <div v-for="(image, index) in car.images" :key="index"
                       class="carousel-item rounded-md" :class="{ 'active': index === 0 }">
                    <img :src="getImageUrl(image)" class="d-block w-100 object-cover rounded-md" style="height: 400px;" :alt="car.name">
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
              <img src="https://via.placeholder.com/600x400?text=No+Image" class="d-block w-100 object-cover rounded-md" style="height: 400px;" alt="No Image">
            </div>
          </div>

          <div class="col-md-6 p-4">
            <h1 class="text-3xl font-bold text-gray-800 mb-3 leading-tight">{{ car.brand }} {{ car.name }}</h1>
            <p class="text-lg text-gray-600 mb-4">Tipe: <span class="font-semibold text-gray-700">{{ car.type ? car.type.name : 'N/A' }}</span></p>
            <p class="text-2xl font-semibold text-blue-600 mb-6">Harga: {{ formatPrice(car.price) }} / hari</p>

            <div class="mb-4">
              <h2 class="text-xl font-bold text-gray-800 mb-2">Deskripsi</h2>
              <p class="text-gray-700 leading-relaxed text-base">{{ car.description }}</p>
            </div>

            <div class="row g-3 mb-4">
              <div class="col-sm-6">
                <p class="text-gray-600 text-sm mb-0">Tahun Produksi:</p>
                <p class="text-gray-800 font-medium text-lg">{{ car.year }}</p>
              </div>
              <div class="col-sm-6">
                <p class="text-gray-600 text-sm mb-0">Status Ketersediaan:</p>
                <p class="text-gray-800 font-medium text-lg"
                   :class="car.status === 'available' ? 'text-green-600' : 'text-red-600'">
                   {{ car.status === 'available' ? 'Tersedia' : 'Tidak Tersedia' }}
                </p>
              </div>
            </div>

            <button @click="redirectToBookingFormPage"
                    class="btn btn-primary w-100 py-2 mt-3"
                    :disabled="car.status !== 'available'">
              {{ car.status === 'available' ? 'Booking Sekarang' : 'Mobil Tidak Tersedia' }}
            </button>

            <a :href="getWhatsAppLink()" target="_blank"
               class="btn btn-success w-100 py-2 mt-2 d-flex align-items-center justify-content-center gap-2">
               <i class="fab fa-whatsapp whatsapp-icon"></i> Hubungi via WhatsApp
            </a>
            </div>
        </div>
      </div>
    </div>
    <div v-else-if="loading" class="text-center py-10">
      <p class="text-xl text-gray-600 animate-pulse">Memuat detail mobil...</p>
    </div>
    <div v-else class="text-center py-10">
      <p class="text-xl text-red-500 font-semibold">Mobil tidak ditemukan atau terjadi kesalahan.</p>
      <a href="/" class="btn btn-secondary mt-4">
        Kembali ke Beranda
      </a>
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
/* Style Anda tetap sama */

.bg-blue-50 {
  padding-top: 7rem;
  padding-bottom: 2rem;
  background-color: #f0f8ff;
}

.card {
  border-radius: 1rem;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
}
.container {
  max-width: 1200px;
}

.object-cover {
  object-fit: cover;
}

h1 {
  font-size: 2.25rem;
  font-weight: 700;
  color: #1f2937;
}
.text-lg {
  font-size: 1.125rem;
}
.font-semibold {
  font-weight: 600;
}
.text-gray-600 {
  color: #4b5563;
}
.text-blue-600 {
  color: #2563eb;
}
.text-green-600 {
  color: #16a34a;
}
.text-red-600 {
  color: #dc2626;
}

.btn-primary {
  background-color: #2563eb;
  border-color: #2563eb;
}
.btn-primary:hover {
  background-color: #1d4ed8;
  border-color: #1d4ed8;
}

/* Gaya khusus untuk tombol WhatsApp */
.btn-success {
    background-color: #25d366; /* Warna hijau WhatsApp */
    border-color: #25d366;
    color: white;
}
.btn-success:hover {
    background-color: #1DA851; /* Warna hijau WhatsApp saat hover */
    border-color: #1DA851;
}
/* Ubah styling ini dari .whatsapp-icon (untuk img) ke .fa-whatsapp (untuk i) */
.whatsapp-icon {
    font-size: 24px; /* Ukuran ikon, sesuaikan */
    vertical-align: middle; /* Pastikan ikon sejajar dengan teks */
}

.btn-secondary {
    background-color: #e2e8f0;
    border-color: #e2e8f0;
    color: #1e40af;
}
.btn-secondary:hover {
    background-color: #bfdbfe;
    border-color: #bfdbfe;
}
.shadow-md {
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
}

.d-block.w-100 {
  display: block !important;
  width: 100% !important;
}
.object-cover {
    object-fit: cover !important;
}

/* CSS untuk sudut gambar melengkung (tetap sama) */
#carouselExampleIndicators .carousel-inner .carousel-item img {
  border-radius: 0.5rem;
}
#carouselExampleIndicators {
  border-radius: 0.5rem;
  overflow: hidden;
}
.carousel-item {
  overflow: hidden;
  border-radius: 0.5rem;
}
</style>