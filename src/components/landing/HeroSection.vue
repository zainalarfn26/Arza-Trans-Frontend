<template>
  <section id="hero" class="hero-section">
    <div class="hero-background">
      <div class="gradient-orb orb-1"></div>
      <div class="gradient-orb orb-2"></div>
      <div class="gradient-orb orb-3"></div>
    </div>
    
    <div class="hero-main-wrapper container">
      <div class="hero-content fade-in">
        <div class="hero-badge">🚗 Rental Mobil Terpercaya</div>
        <h1 class="hero-title">
          Sewa Mobil <span class="gradient-text">Mudah & Cepat</span> Bersama ARZA Trans
        </h1>
        <p class="hero-subtitle">
          Dapatkan pengalaman sewa mobil terbaik dengan armada terawat, harga terjangkau, 
          dan pelayanan profesional yang siap memenuhi kebutuhan perjalanan Anda.
        </p>
        <div class="hero-actions">
          <a href="#mobil" class="hero-button primary">
            <span>Lihat Pilihan Mobil</span>
            <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
              <path d="M7.5 15L12.5 10L7.5 5" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </a>
          <a href="#tentang" class="hero-button secondary">
            <span>Pelajari Lebih Lanjut</span>
          </a>
        </div>
        
        <div class="hero-features">
          <div class="feature-item">
            <div class="feature-icon">✓</div>
            <span>Harga Terjangkau</span>
          </div>
          <div class="feature-item">
            <div class="feature-icon">✓</div>
            <span>Armada Lengkap</span>
          </div>
          <div class="feature-item">
            <div class="feature-icon">✓</div>
            <span>Pelayanan 24/7</span>
          </div>
        </div>
      </div>
      
      <div class="hero-image-container fade-in">
        <div class="image-decoration"></div>
        <img 
          src="../../assets/img/rental1.jpg" 
          alt="Sewa Mobil ARZA Trans" 
          class="hero-image"
        />
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero-section {
  position: relative;
  padding-top: 9rem;
  padding-bottom: 5rem;
  min-height: 90vh;
  display: flex;
  align-items: center;
  overflow: hidden;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  overflow: hidden;
  z-index: 0;
}

.gradient-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.3;
  animation: float 20s infinite ease-in-out;
}

.orb-1 {
  width: 500px;
  height: 500px;
  background: linear-gradient(135deg, #3498db, #2ecc71);
  top: -250px;
  right: -250px;
  animation-delay: 0s;
}

.orb-2 {
  width: 400px;
  height: 400px;
  background: linear-gradient(135deg, #f39c12, #e74c3c);
  bottom: -200px;
  left: -200px;
  animation-delay: 5s;
}

.orb-3 {
  width: 350px;
  height: 350px;
  background: linear-gradient(135deg, #9b59b6, #e91e63);
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  animation-delay: 10s;
}

@keyframes float {
  0%, 100% { transform: translate(0, 0) scale(1); }
  33% { transform: translate(30px, -30px) scale(1.1); }
  66% { transform: translate(-20px, 20px) scale(0.9); }
}

.hero-main-wrapper {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3rem;
  text-align: center;
}

.hero-content {
  flex: 1;
  max-width: 650px;
}

.hero-badge {
  display: inline-block;
  background: rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(10px);
  padding: 0.5rem 1.25rem;
  border-radius: 50px;
  color: white;
  font-size: 0.9rem;
  font-weight: 600;
  margin-bottom: 1.5rem;
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.hero-title {
  font-size: clamp(2.5rem, 6vw, 4rem);
  color: white;
  margin-bottom: 1.5rem;
  line-height: 1.15;
  font-weight: 800;
}

.gradient-text {
  background: linear-gradient(135deg, #ffd700, #ffed4e);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-subtitle {
  font-size: clamp(1.1rem, 2vw, 1.3rem);
  color: rgba(255, 255, 255, 0.9);
  line-height: 1.7;
  margin-bottom: 2.5rem;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
  margin-bottom: 3rem;
}

.hero-button {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem 2rem;
  border-radius: 50px;
  font-size: 1.1rem;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
}

.hero-button.primary {
  background: white;
  color: #667eea;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

.hero-button.primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 15px 50px rgba(0, 0, 0, 0.3);
}

.hero-button.secondary {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(10px);
  color: white;
  border: 2px solid rgba(255, 255, 255, 0.3);
}

.hero-button.secondary:hover {
  background: rgba(255, 255, 255, 0.25);
  border-color: rgba(255, 255, 255, 0.5);
}

.hero-features {
  display: flex;
  gap: 2rem;
  justify-content: center;
  flex-wrap: wrap;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: white;
  font-weight: 500;
}

.feature-icon {
  width: 24px;
  height: 24px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.9rem;
}

.hero-image-container {
  position: relative;
  max-width: 600px;
  width: 100%;
}

.image-decoration {
  position: absolute;
  top: -20px;
  right: -20px;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0.05));
  border-radius: 24px;
  z-index: -1;
}

.hero-image {
  width: 100%;
  height: auto;
  border-radius: 24px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: float 6s infinite ease-in-out;
}

/* Responsive */
@media (min-width: 992px) {
  .hero-main-wrapper {
    flex-direction: row;
    text-align: left;
    justify-content: space-between;
  }

  .hero-actions {
    justify-content: flex-start;
  }

  .hero-features {
    justify-content: flex-start;
  }
}

@media (max-width: 991px) {
  .hero-section {
    padding-top: 8rem;
    padding-bottom: 4rem;
    min-height: auto;
  }
}

@media (max-width: 767px) {
  .hero-section {
    padding-top: 7rem;
    padding-bottom: 3rem;
  }

  .hero-actions {
    flex-direction: column;
    width: 100%;
  }

  .hero-button {
    width: 100%;
    justify-content: center;
  }

  .hero-features {
    flex-direction: column;
    align-items: center;
    gap: 1rem;
  }
}
</style>
