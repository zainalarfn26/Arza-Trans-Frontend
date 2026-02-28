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
/* Modern Navbar Styling */
.navbar-wrapper {
  position: fixed;
  top: 1.5rem;
  left: 0;
  right: 0;
  z-index: 1000;
  display: flex;
  justify-content: center;
  padding: 0 1.5rem;
  box-sizing: border-box;
  background: transparent;
}

.navbar {
  padding: 0.875rem 2rem;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.08);
  border-radius: 50px;
  max-width: 1200px;
  width: 100%;
  border: 1px solid rgba(255, 255, 255, 0.5);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.navbar:hover {
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.12);
}

.navbar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.navbar-brand {
  font-size: 1.5rem;
  font-weight: 700;
  background: linear-gradient(135deg, #3498db, #2ecc71);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: -0.5px;
}

.menu-toggle {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.5rem;
  z-index: 1001;
}

.icon-bar {
  display: block;
  width: 25px;
  height: 3px;
  background: linear-gradient(135deg, #3498db, #2ecc71);
  margin: 5px 0;
  border-radius: 2px;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.menu-toggle.is-active .icon-bar:nth-child(1) {
  transform: rotate(-45deg) translate(-5px, 6px);
}

.menu-toggle.is-active .icon-bar:nth-child(2) {
  opacity: 0;
}

.menu-toggle.is-active .icon-bar:nth-child(3) {
  transform: rotate(45deg) translate(-5px, -6px);
}

.nav-menu {
  display: flex;
  gap: 2rem;
  align-items: center;
}

.nav-link {
  color: #2c3e50;
  text-decoration: none;
  font-weight: 500;
  padding: 0.5rem 0;
  position: relative;
  transition: color 0.3s ease;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: linear-gradient(135deg, #3498db, #2ecc71);
  transition: width 0.3s ease;
}

.nav-link:hover {
  color: #3498db;
}

.nav-link:hover::after {
  width: 100%;
}

.login-button {
  background: linear-gradient(135deg, #3498db, #2ecc71);
  color: white;
  border: none;
  border-radius: 25px;
  padding: 0.625rem 1.5rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: 600;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 4px 15px rgba(52, 152, 219, 0.3);
}

.login-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(52, 152, 219, 0.4);
}

.button-icon {
  display: flex;
  align-items: center;
}

/* Responsive Mobile Styles */
@media (max-width: 768px) {
  .navbar-wrapper {
    top: 1rem;
    padding: 0 1rem;
  }

  .navbar {
    flex-direction: column;
    align-items: flex-start;
    padding: 0.875rem 1.25rem;
    border-radius: 24px;
  }

  .navbar-header {
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .menu-toggle {
    display: block;
  }

  .nav-menu {
    display: flex;
    flex-direction: column;
    width: 100%;
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.4s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.4s ease;
    background-color: transparent;
    padding: 0;
    margin-top: 0;
    gap: 0.5rem;
    opacity: 0;
  }

  .nav-menu.is-open {
    max-height: 400px;
    padding: 1rem 0;
    opacity: 1;
  }

  .nav-menu .nav-link {
    width: 100%;
    text-align: center;
    padding: 0.875rem 1rem;
    border-radius: 12px;
    transition: all 0.3s ease;
  }

  .nav-menu .nav-link:hover {
    background: rgba(52, 152, 219, 0.1);
  }

  .nav-menu .nav-link::after {
    display: none;
  }

  .nav-menu .login-button {
    width: auto;
    max-width: none;
    margin: 0.5rem auto 0;
    padding: 0.875rem 2rem;
  }
}
</style>