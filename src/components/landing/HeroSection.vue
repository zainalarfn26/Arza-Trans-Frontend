<template>
  <section id="hero" class="hero-section">
    <!-- Kontainer utama untuk mengatur layout flex -->
    <div class="hero-main-wrapper">
      <div class="hero-content">
        <h1 class="hero-title">Selamat Datang di ARZA Trans</h1>
        <p class="hero-subtitle">Sewa mobil mudah, cepat, dan terpercaya.</p>
        <!-- Menambahkan kembali tombol Call-to-Action -->
        <a href="#mobil" class="hero-button">Lihat Pilihan Mobil</a>

      </div>
      <div class="hero-image-container">
        <!-- Pastikan Anda menempatkan gambar Anda di direktori yang sesuai, misalnya: src/assets/img/rental.jpg -->
        <img src="../../assets/img/rental1.jpg" alt="Sewa Mobil ARZA_Trans" class="hero-image">
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero-section {
  padding-top: 7rem;
  padding-bottom: 4rem; /* Padding bawah tetap sama */
  padding-left: 2rem; /* Padding kiri/kanan tetap sama */
  padding-right: 2rem;
  background: linear-gradient(135deg, #f0f8ff, #d1e7ff);
  display: flex; /* Menggunakan flexbox untuk memusatkan hero-main-wrapper */
  justify-content: center; /* Pusatkan secara horizontal */
  align-items: center; /* Pusatkan secara vertikal */
  min-height: 80vh; /* Tinggi minimum hero section */
}

.hero-main-wrapper {
  display: flex; /* Mengaktifkan flexbox untuk kontainer utama */
  flex-direction: column; /* Default: item disusun secara kolom (gambar di bawah teks) */
  align-items: center; /* Pusatkan item secara horizontal di mode kolom */
  max-width: 1200px; /* Lebar maksimum untuk konten hero */
  width: 100%; /* Pastikan wrapper mengisi lebar yang tersedia */
  text-align: center; /* Teks default di tengah */
}

.hero-content {
  flex: 1; /* Konten akan mengisi ruang yang tersedia */
  padding: 0 1rem; /* Padding samping untuk teks */
  margin-bottom: 3rem; /* Jarak antara teks dan gambar saat mode kolom */
}

.hero-title {
  font-size: 3rem;
  color: #2c3e50;
  margin-bottom: 1.5rem;
  line-height: 1.2;
}

.hero-subtitle {
  font-size: 1.5rem;
  color: #7f8c8d;
  max-width: 700px;
  margin: 0 auto 2.5rem auto;
}

.hero-button {
  background-color: #3498db;
  color: white;
  text-decoration: none;
  padding: 1rem 2.5rem;
  border: none;
  border-radius: 8px;
  font-size: 1.2rem;
  cursor: pointer;
  transition: background-color 0.3s ease, transform 0.3s ease;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}

.hero-button:hover {
  background-color: #2980b9;
  transform: translateY(-2px);
}

.hero-image-container {
  flex: 1; /* Gambar akan mengisi ruang yang tersedia */
  max-width: 800px; /* Lebar maksimum gambar saat di bawah teks */
  width: 100%; /* Pastikan gambar responsif */
  overflow: hidden;
  border-radius: 12px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
}

.hero-image {
  width: 100%;
  height: 100%;
  display: block;
}

/* Media Queries untuk Responsivitas */

/* Untuk layar yang lebih lebar dari 992px (desktop) */
@media (min-width: 992px) {
  .hero-main-wrapper {
    flex-direction: row; /* Ubah ke baris: teks dan gambar bersebelahan */
    text-align: left; /* Teks rata kiri saat bersebelahan */
    justify-content: space-between; /* Memberikan ruang antara konten dan gambar */
    align-items: center; /* Pusatkan item secara vertikal */
  }

  .hero-content {
    margin-bottom: 0; /* Hapus margin bawah saat mode baris */
    padding-right: 3rem; /* Beri jarak antara teks dan gambar */
    text-align: left; /* Pastikan teks rata kiri */
  }

  .hero-subtitle {
    margin: 0 0 2.5rem 0; /* Hapus auto margin untuk subtitle */
  }

  .hero-image-container {
    max-width: 50%; /* Sesuaikan lebar gambar saat bersebelahan */
  }
}

/* Penyesuaian untuk ukuran layar menengah (tablet) */
@media (max-width: 991px) {
  .hero-section {
    padding-top: calc(1rem + 1rem + 3rem); /* Sesuaikan padding-top untuk mobile navbar */
    padding-bottom: 4rem; /* Sesuaikan padding bawah */
    padding-left: 1.5rem;
    padding-right: 1.5rem;
  }
  .hero-title {
    font-size: 2.5rem;
  }
  .hero-subtitle {
    font-size: 1.3rem;
    margin-bottom: 2rem;
  }
  .hero-content {
    margin-bottom: 2.5rem;
  }
  .hero-button {
    font-size: 1.1rem;
    padding: 0.9rem 2rem;
  }
  .hero-image-container {
    max-width: 90%; /* Gambar tetap di bawah, tapi sedikit lebih kecil */
  }
}

/* Penyesuaian untuk ukuran layar kecil (mobile) */
@media (max-width: 767px) {
  .hero-section {
    padding-top: calc(1rem + 1rem + 4rem); /* Sesuaikan padding-top lagi untuk menu burger yang terbuka */
    padding-bottom: 3rem;
    padding-left: 1rem;
    padding-right: 1rem;
    min-height: auto; /* Biarkan tinggi menyesuaikan konten */
  }
  .hero-title {
    font-size: 2rem;
    margin-bottom: 1rem;
  }
  .hero-subtitle {
    font-size: 1.1rem;
    margin-bottom: 1.5rem;
  }
  .hero-button {
    font-size: 1rem;
    padding: 0.8rem 1.8rem;
  }
  .hero-content {
    margin-bottom: 2rem;
  }
  .hero-image-container {
    max-width: 100%; /* Gambar bisa lebih lebar di mobile */
  }
}

@media (max-width: 480px) {
  .hero-title {
    font-size: 1.7rem;
  }
  .hero-subtitle {
    font-size: 1rem;
    max-width: 90%;
  }
  .hero-button {
    padding: 0.7rem 1.5rem;
    font-size: 0.9rem;
  }
}
</style>
