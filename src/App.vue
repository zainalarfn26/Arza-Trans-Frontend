<template>
  <div class="app">
    <Navbar @navigate-home="showLanding" @navigate-to-section="handleSectionNavigation" />
    
    <div v-if="currentView === 'landing'">
      <HeroSection />
      <MobilSection @view-details="showCarDetails" />
      <AboutSection />
    </div>

    <div v-else-if="currentView === 'carDetail'">
      <CarDetail :carId="selectedCarId" />
    </div>

    <Footer />
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick } from 'vue'; // IMPOR nextTick
import Navbar from './components/partials/Navbar.vue';
import HeroSection from './components/landing/HeroSection.vue';
import MobilSection from './components/landing/MobilSection.vue';
import AboutSection from './components/landing/AboutSection.vue';
import Footer from './components/partials/Footer.vue';
import CarDetail from './components/details/CarDetail.vue';

const currentView = ref('landing');
const selectedCarId = ref(null);
const sectionToScroll = ref(null); // State untuk menyimpan ID section yang akan di-scroll

const showLanding = () => {
  currentView.value = 'landing';
  selectedCarId.value = null;
  // Perbarui URL tanpa reload (menggunakan History API)
  window.history.pushState({}, '', '/');
  sectionToScroll.value = null; // Reset section to scroll
};

const showCarDetails = (id) => {
  currentView.value = 'carDetail';
  selectedCarId.value = id;
  // Perbarui URL tanpa reload (menggunakan History API)
  window.history.pushState({}, '', `/car/${id}`);
  sectionToScroll.value = null; // Reset section to scroll
};

// FUNGSI BARU UNTUK MENANGANI NAVIGASI DARI NAVBAR
const handleSectionNavigation = async (sectionId) => {
  // Jika sudah di landing page, langsung scroll
  if (currentView.value === 'landing') {
    sectionToScroll.value = sectionId;
    // nextTick untuk memastikan DOM diperbarui sebelum scroll
    await nextTick();
    scrollToSection(sectionId);
  } else {
    // Jika belum di landing page, ganti view dulu ke landing
    currentView.value = 'landing';
    selectedCarId.value = null;
    window.history.pushState({}, '', '/');
    sectionToScroll.value = sectionId; // Set section yang akan di-scroll

    // Setelah view berganti dan DOM di-render ulang, baru scroll
    // nextTick di sini penting untuk menunggu komponen landing dirender
    await nextTick();
    scrollToSection(sectionId);
  }
};

// Fungsi untuk melakukan scrolling
const scrollToSection = (id) => {
  const element = document.getElementById(id);
  if (element) {
    // Memberi sedikit penundaan tambahan untuk memastikan semua rendering selesai
    // terutama jika ada animasi atau load gambar di section tersebut
    setTimeout(() => {
      element.scrollIntoView({ behavior: 'smooth' });
    }, 100); // Penundaan 100ms
  } else {
    console.warn(`Element with ID '${id}' not found for scrolling.`);
  }
};


onMounted(() => {
  const path = window.location.pathname;
  const match = path.match(/^\/car\/(\d+)$/);

  if (match && match[1]) {
    showCarDetails(parseInt(match[1]));
  } else {
    showLanding();
  }

  // Tambahkan listener untuk event popstate (misalnya saat tombol back/forward browser ditekan)
  window.addEventListener('popstate', async () => {
    const newPath = window.location.pathname;
    const newMatch = newPath.match(/^\/car\/(\d+)$/);
    if (newMatch && newMatch[1]) {
      showCarDetails(parseInt(newMatch[1]));
    } else {
      showLanding();
      // Jika kembali ke landing dari carDetail, dan ada hash di URL
      // Misalnya, jika user sebelumnya di /#mobil, lalu ke /car/1, lalu back
      const hash = window.location.hash.substring(1);
      if (hash) {
        // nextTick untuk memastikan App.vue sudah switch ke landing view
        await nextTick();
        scrollToSection(hash);
      }
    }
  });
});
</script>

<style>
/* Styling global Anda */
html { scroll-behavior: smooth; }
body { margin: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; line-height: 1.6; color: #333; }
</style>