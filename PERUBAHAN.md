# ARZA Trans - Update Project

## Perubahan yang Dilakukan

### 1. 🎨 **Peningkatan Tampilan Frontend (Vue.js)**

#### Perubahan Global (`style.css`)
- ✅ Implementasi CSS modern dengan variabel CSS untuk konsistensi warna
- ✅ Gradient backgrounds untuk tampilan lebih menarik
- ✅ Animasi smooth dan transisi yang halus
- ✅ Custom scrollbar dengan brand color
- ✅ Responsive design yang optimal untuk semua device

#### Komponen yang Diperbarui:

**Navbar (`Navbar.vue`)**
- ✅ Design floating navbar dengan backdrop blur effect
- ✅ Gradient brand logo
- ✅ Hover effects dengan animasi underline pada links
- ✅ Gradient button untuk login
- ✅ Mobile responsive dengan animasi hamburger menu

**Hero Section (`HeroSection.vue`)**
- ✅ Background gradient dengan animated orbs
- ✅ Badge modern untuk highlight
- ✅ Dual CTA buttons (Primary & Secondary)
- ✅ Feature highlights dengan icons
- ✅ Floating image animation
- ✅ Responsive layout untuk mobile dan desktop

**Mobil Section (`MobilSection.vue`)**
- ✅ Card-based grid layout yang modern
- ✅ Hover effects dengan scale dan shadow
- ✅ Badge untuk status ketersediaan
- ✅ Price display yang jelas dengan formatting
- ✅ Loading state dengan spinner animation
- ✅ Gradient buttons dengan icon arrows
- ✅ Responsive grid system

**About Section (`AboutSection.vue`)**
- ✅ Two-column layout dengan image dan content
- ✅ Statistics card overlay pada image
- ✅ Feature cards dengan icons SVG
- ✅ Gradient decorations dan effects
- ✅ CTA button yang prominent
- ✅ Fully responsive design

**Footer (`Footer.vue`)**
- ✅ Modern footer dengan gradient accent
- ✅ Four-column grid layout
- ✅ Social media links dengan hover effects
- ✅ Contact information dengan icons
- ✅ Operating hours schedule
- ✅ Footer bottom dengan copyright dan policy links
- ✅ Responsive untuk mobile

---

### 2. 👥 **Fitur Kelola User (Backend & Admin)**

#### Backend Laravel

**Controller (`UserController.php`)**
- ✅ CRUD lengkap untuk user management
- ✅ Validasi input untuk keamanan data
- ✅ Password hashing otomatis
- ✅ Proteksi untuk mencegah hapus akun sendiri
- ✅ Support untuk API dan Web response

**Routes**
- ✅ Web Routes: `/admin/users` dengan resource controller
- ✅ API Routes: `/api/admin/users/*` dengan Sanctum auth
- ✅ Middleware role:admin untuk akses control

**View Blade (`admin/users/index.blade.php`)**
- ✅ Tabel user dengan data lengkap
- ✅ Avatar circle dengan initial user
- ✅ Badge untuk role (Admin/User)
- ✅ Modal untuk tambah user
- ✅ Modal untuk edit user (update nama, email, role, password)
- ✅ Modal konfirmasi delete dengan proteksi
- ✅ Alert success/error messages
- ✅ Modern styling dengan Bootstrap

**Sidebar (`sidebar.blade.php`)**
- ✅ Menu "Kelola User" ditambahkan untuk admin
- ✅ Group menu "Admin Management"
- ✅ Icon yang sesuai (people icon)
- ✅ Active state highlighting

---

## Cara Menggunakan

### Frontend (Vue.js)
```bash
cd landing_arza
npm install
npm run dev
```

### Backend (Laravel)
```bash
cd arza_trans
composer install
php artisan serve
```

### Akses Halaman Kelola User
1. Login sebagai admin di `http://localhost:8000/login`
2. Setelah login, klik menu "Kelola User" di sidebar
3. Fitur yang tersedia:
   - **Tambah User**: Klik tombol "Tambah User"
   - **Edit User**: Klik tombol "Edit" pada user yang ingin diubah
   - **Hapus User**: Klik tombol "Hapus" (tidak bisa hapus akun sendiri)

---

## Teknologi yang Digunakan

### Frontend:
- Vue.js 3
- Vite
- CSS3 dengan animasi modern
- Fetch API untuk komunikasi dengan backend

### Backend:
- Laravel 10
- MySQL/MariaDB
- Laravel Sanctum (untuk API authentication)
- Bootstrap 5 (untuk admin panel)

---

## Fitur Utama

### 🎨 **Desain Modern**
- Gradient backgrounds dan effects
- Smooth animations dan transitions
- Glassmorphism effects
- Responsive design
- Modern typography
- Custom icons (SVG)

### 🚗 **Landing Page**
- Hero section yang menarik
- Katalog mobil dengan card modern
- About section informatif
- Footer lengkap dengan informasi kontak

### 👨‍💼 **Admin Panel**
- Dashboard admin
- Kelola tipe mobil
- Kelola mobil
- **Kelola user (BARU)** ✨
  - Tambah user baru
  - Edit user existing
  - Hapus user
  - Role management (Admin/User)

### 🔐 **Keamanan**
- Password hashing
- Role-based access control
- CSRF protection
- Input validation
- Sanctum API authentication

---

## Database Schema

Tabel `users` memiliki kolom:
- `id` - Primary key
- `name` - Nama user
- `email` - Email (unique)
- `password` - Password (hashed)
- `role` - Role (admin/user)
- `created_at` - Timestamp
- `updated_at` - Timestamp

---

## API Endpoints untuk User Management

### Get All Users
```
GET /api/admin/users
Authorization: Bearer {token}
```

### Get Single User
```
GET /api/admin/users/{id}
Authorization: Bearer {token}
```

### Create User
```
POST /api/admin/users
Authorization: Bearer {token}
Body: {
  "name": "string",
  "email": "string",
  "password": "string",
  "role": "admin|user"
}
```

### Update User
```
PUT /api/admin/users/{id}
Authorization: Bearer {token}
Body: {
  "name": "string",
  "email": "string",
  "role": "admin|user",
  "password": "string" (optional)
}
```

### Delete User
```
DELETE /api/admin/users/{id}
Authorization: Bearer {token}
```

---

## Screenshots Fitur Baru

### Halaman Kelola User
- Tabel user dengan avatar dan badge role
- Tombol tambah user yang prominent
- Action buttons (Edit & Hapus)
- Modal forms yang user-friendly

---

## Notes

- Semua tampilan telah dioptimasi untuk mobile dan desktop
- Animasi menggunakan CSS transitions untuk performa optimal
- Icon menggunakan SVG inline untuk loading yang cepat
- Semua warna mengikuti brand guidelines dengan gradient modern
- User management dilindungi dengan middleware admin
- Password selalu di-hash sebelum disimpan ke database

---

## Kontak

Jika ada pertanyaan atau butuh bantuan, silakan hubungi:
- Email: arzatrans@gmail.com
- Phone: +62 812-3456-7890

---

**Dibuat dengan ❤️ oleh GitHub Copilot**
