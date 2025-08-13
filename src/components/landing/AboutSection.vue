<template>
  <section id="tentang" class="about-section">
    <div class="about-content">
      <div class="about-flex-container">
        <div class="about-image-card">
          <img src="../../assets/img/car rental.jpg" alt="ARZA_Trans Car" class="about-image">
        </div>
        <div class="about-text-content">
          <h2 class="section-title">ARZA Trans</h2>
          <p class="about-text">
            ARZA_Trans adalah layanan sewa mobil profesional yang berdiri sejak 2020. 
            Kami menyediakan kendaraan yang bersih, nyaman, dan terawat untuk kebutuhan perjalanan Anda.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about-section {
  padding: 4rem 2rem;
  background: #f9f9f9;
}

.about-content {
  max-width: 1000px; 
  margin: 0 auto;
  text-align: center; 
}

.about-flex-container {
  display: flex;
  flex-direction: column; 
  align-items: center; 
  gap: 2rem; 
}

.about-image-card {
  max-width: 300px; 
  width: 90%;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  border-radius: 8px; 
  overflow: hidden; 
}

.about-image {
  width: 100%; 
  height: auto;
  display: block;
}

@media (min-width: 768px) { 
  .about-flex-container {
    flex-direction: row; 
    text-align: left; 
  }

  .about-image-card {
    flex: 1; 
    max-width: 400px; 
  }

  .about-text-content {
    flex: 2; 
    padding-left: 2rem;
  }

  .section-title {
    text-align: left; 
  }
}

.about-text {
  color: #555;
  line-height: 1.8;
}

.section-title {
  font-size: 2rem;
  color: #2c3e50;
  margin-bottom: 1rem;
}
</style>