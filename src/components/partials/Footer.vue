<template>
  <footer class="footer">
    <div class="footer-container">
      <div class="footer-contact">
        <h4 class="contact-title">Hubungi Kami</h4>
        <ul>
          <li><i class="fas fa-phone-alt"></i> Telepon : +62 812-3456-7890</li>
          <li><i class="fas fa-envelope"></i> Email : arzatrans@gmail.com</li>
          <li><i class="fas fa-map-marker-alt"></i> Alamat : Jl. Maospati No. 23, Kabupaten Magetan</li>
          <li><i class="fas fa-clock"></i> Jam Operasional : Senin-Jumat, 08:00 - 17:00 WIB</li>
        </ul>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: #2c3e50;
  color: white;
  padding: 1rem; 
  font-size: 0.95rem;
  text-align: center; 
}

.footer-container {
  max-width: 900px; 
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  align-items: center; 
  gap: 1.5rem; 
}

.footer-contact {
  margin-bottom: 1rem; 
}

.contact-title {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: #f0f8ff; 
  position: relative;
  padding-bottom: 0.5rem;
}

.contact-title::after {
  content: '';
  position: absolute;
  left: 50%; 
  transform: translateX(-50%); 
  bottom: 0;
  width: 60px; 
  height: 2px;
  background-color: #3498db;
}

.footer-contact ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-contact ul li {
  margin-bottom: 0.8rem;
  display: flex;
  align-items: center;
  justify-content: center; 
}

.footer-contact ul li i {
  margin-right: 0.8rem;
  color: #3498db; 
  width: 20px; 
  text-align: center;
}

.footer-copyright {
  font-size: 0.85rem;
  color: #aaa;
  margin-top: 1rem; 
}

@media (max-width: 768px) {
  .footer {
    padding: 2rem 1.5rem;
  }

  .footer-contact ul li {
    flex-direction: row; 
    justify-content: center; 
    text-align: center;
  }

}

@media (max-width: 480px) {
  .footer {
    padding: 1.5rem 1rem;
  }
  .contact-title {
    font-size: 1.3rem;
  }
  .footer-contact ul li {
    font-size: 0.9rem;
  }
}
</style>