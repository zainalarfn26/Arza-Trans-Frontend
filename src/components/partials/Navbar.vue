<template>
  <nav class="navbar-wrapper">
    <div class="navbar">
      <div class="navbar-header">
        <div class="navbar-brand">
          <strong>ARZA Trans</strong>
        </div>
        <button class="menu-toggle" @click="toggleMenu" :class="{ 'is-active': isMenuOpen }">
          <span class="icon-bar"></span>
          <span class="icon-bar"></span>
          <span class="icon-bar"></span>
        </button>
      </div>

      <div :class="['nav-menu', { 'is-open': isMenuOpen }]">
        <a href="javascript:void(0)" class="nav-link" @click="handleNavLinkClick('hero')">Beranda</a>
        <a href="javascript:void(0)" class="nav-link" @click="handleNavLinkClick('mobil')">Mobil</a>
        <a href="javascript:void(0)" class="nav-link" @click="handleNavLinkClick('tentang')">Tentang</a>

        <button @click="handleLogin" class="login-button">
          <span class="button-text">Login</span>
          <span class="button-icon"></span>
        </button>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref, defineEmits } from 'vue'; // IMPOR defineEmits

const isMenuOpen = ref(false);
const emits = defineEmits(['navigate-to-section', 'navigate-home']); // Definisikan event yang akan di-emit

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};

const closeMenu = () => {
  isMenuOpen.value = false;
};

const handleLogin = () => {
  window.location.href = "http://localhost:8000/login";
};

// FUNGSI BARU UNTUK NAVIGASI LINK
const handleNavLinkClick = (sectionId) => {
  closeMenu(); // Tutup menu mobile
  emits('navigate-to-section', sectionId); // Emit event ke App.vue
};
</script>

<style scoped>
/* Gaya CSS Anda tetap sama */

/* Styling untuk Navbar secara keseluruhan, mengambang di tengah atas */
.navbar-wrapper {
  position: fixed;
  top: 1.5rem; /* Jarak dari atas halaman */
  left: 0;
  right: 0;
  z-index: 1000; /* Pastikan di atas konten lain */
  display: flex;
  justify-content: center; /* Pusatkan navbar di tengah halaman */
  padding: 0 1.5rem; /* Padding samping */
  box-sizing: border-box; /* Pastikan padding tidak menambah lebar */
  background: transparent; /* Latar belakang transparan */
}

/* Kotak navbar yang berisi logo dan menu */
.navbar {
  padding: 0.75rem 2rem;
  background: #fff; /* Latar belakang putih */
  display: flex;
  flex-direction: row; /* Desktop: item sejajar */
  justify-content: space-between; /* Brand di kiri, menu di kanan */
  align-items: center; /* Sejajarkan item secara vertikal */
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1); /* Bayangan */
  border-radius: 50px; /* Sudut sangat membulat */
  max-width: 1200px; /* Lebar maksimum navbar */
  width: 100%; /* Mengambil lebar penuh dari parent (navbar-wrapper) */
}

/* Header navbar (berisi brand dan toggle menu burger) */
.navbar-header {
  display: flex;
  justify-content: space-between; /* Untuk mobile, brand di kiri, burger di kanan */
  align-items: center;
}

/* Gaya teks brand/logo */
.navbar-brand {
  font-size: 1.5rem;
  color: #2c3e50;
}

/* --- Gaya Toggle Burger Icon --- */
.menu-toggle {
  display: none; /* Sembunyikan secara default di desktop */
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.5rem;
  z-index: 1001; /* Pastikan di atas menu saat terbuka */
}

/* Baris-baris ikon burger */
.icon-bar {
  display: block;
  width: 25px;
  height: 3px;
  background-color: #2c3e50;
  margin: 5px 0;
  transition: all 0.3s ease; /* Transisi untuk animasi burger ke X */
}

/* Animasi Hamburger ke X saat aktif */
.menu-toggle.is-active .icon-bar:nth-child(1) {
  transform: rotate(-45deg) translate(-5px, 6px);
}
.menu-toggle.is-active .icon-bar:nth-child(2) {
  opacity: 0; /* Menghilangkan baris tengah */
}
.menu-toggle.is-active .icon-bar:nth-child(3) {
  transform: rotate(45deg) translate(-5px, -6px);
}

/* --- Gaya Navigasi Menu (Desktop) --- */
.nav-menu {
  display: flex; /* Default display untuk desktop (link sejajar) */
  gap: 1.5rem; /* Jarak antar link */
  align-items: center;
}

/* Gaya untuk setiap link navigasi */
.nav-link {
  color: #2c3e50;
  text-decoration: none;
  transition: color 0.3s;
  padding: 0.5rem 0;
}

.nav-link:hover {
  color: #3498db;
}

/* Gaya tombol login */
.login-button {
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  padding: 0.5rem 1rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s ease;
  font-weight: 500;
}

.login-button:hover {
  background-color: #2980b9;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.button-icon {
  display: flex;
  align-items: center;
}

/* --- Media Queries untuk Responsif (Mobile: layar <= 768px) --- */
@media (max-width: 768px) {
  .navbar-wrapper {
    top: 1rem; /* Sedikit lebih dekat ke atas pada layar kecil */
    padding: 0 1rem; /* Kurangi padding samping */
  }

  .navbar {
    flex-direction: column; /* Ubah navbar menjadi kolom di mobile */
    align-items: flex-start; /* Sejajarkan item ke kiri */
    padding: 0.75rem 1rem;
    border-radius: 20px; /* Sedikit kurang membulat pada layar kecil agar tidak aneh */
  }

  .navbar-header {
    /* DI MOBILE, navbar-header HARUS MENGAMBIL 100% LEBAR */
    width: 100%;
    display: flex; /* Aktifkan flex di mobile */
    justify-content: space-between; /* Brand di kiri, burger di kanan */
    align-items: center;
  }

  .menu-toggle {
    display: block; /* Tampilkan burger icon di mobile */
  }

  .nav-menu {
    /* Sembunyikan menu secara default di mobile */
    display: flex; /* Tetap flex agar item menumpuk */
    flex-direction: column; /* Item menu menumpuk vertikal */
    width: 100%; /* Menu mengisi lebar penuh navbar */
    max-height: 0; /* Sembunyikan dengan tinggi 0 */
    overflow: hidden; /* Sembunyikan overflow */
    transition: max-height 0.3s ease-in-out, opacity 0.3s ease-in-out; /* Animasi buka/tutup */
    background-color: #fff; /* Pastikan ada background saat menu terbuka */
    padding: 0; /* Reset padding default */
    margin-top: 0.75rem; /* Jarak dari header navbar */
    gap: 0.4rem; /* Kurangi gap antar link */
    opacity: 0; /* Mulai dengan opacity 0 untuk efek fade */
  }

  /* Ketika menu terbuka */
  .nav-menu.is-open {
    max-height: 300px; /* Atur tinggi maksimum yang cukup untuk semua link (sesuaikan jika perlu) */
    padding-bottom: 1rem; /* Tambahkan padding di bawah menu saat terbuka */
    opacity: 1; /* Tampilkan dengan opacity 1 */
  }

  /* Gaya link navigasi di mobile menu */
  .nav-menu .nav-link {
    width: 100%; /* Buat link mengisi lebar penuh menu */
    text-align: center; /* Pusatkan teks link */
    padding: 0.8rem 1rem; /* Perbesar padding untuk area klik yang lebih baik */
  }

  /* --- Gaya Spesifik untuk Tombol Login di Mobile Menu --- */
  .nav-menu .login-button {
    width: auto; /* Mengubah lebar kembali ke otomatis */
    max-width: 150px; /* Batasi lebar maksimum tombol, sesuaikan ukuran ini */
    margin: 0.5rem auto 0 auto; /* Pusatkan tombol secara horizontal dan beri margin atas */
    padding: 0.8rem 1rem; /* Sesuaikan padding agar tetap proporsional */
  }
}
</style>