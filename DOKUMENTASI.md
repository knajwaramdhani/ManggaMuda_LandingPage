# 📚 Dokumentasi Landing Page Mangga Muda

## 📋 Daftar Isi
1. [Pendahuluan](#pendahuluan)
2. [Struktur Proyek](#struktur-proyek)
3. [Teknologi yang Digunakan](#teknologi-yang-digunakan)
4. [Instalasi dan Setup](#instalasi-dan-setup)
5. [Komponen Landing Page](#komponen-landing-page)
6. [Kustomisasi](#kustomisasi)
7. [Panduan Deployment](#panduan-deployment)
8. [Troubleshooting](#troubleshooting)

---

## 🎯 Pendahuluan

**Mangga Muda** adalah landing page untuk sistem Manajemen Magang Badan Pusat Statistik (BPS) Kabupaten Demak. Landing page ini dirancang untuk memberikan informasi lengkap tentang program magang, fitur-fitur sistem, dan cara mendaftar.

### Tujuan Landing Page
- Memberikan informasi tentang program magang BPS Kabupaten Demak
- Menampilkan fitur-fitur unggulan sistem Mangga Muda
- Memudahkan calon peserta magang untuk mendaftar
- Menampilkan testimoni pembimbing dan informasi kontak

---

## 📁 Struktur Proyek

```
LandingPageManggaMuda/
│
├── index.html                 # Halaman utama landing page
├── starter-page.html          # Template halaman starter
├── service-details.html       # Halaman detail layanan
├── DOKUMENTASI.md            # File dokumentasi ini
│
├── assets/                    # Folder aset
│   ├── css/                   # File CSS
│   │   └── main.css          # CSS utama
│   │
│   ├── js/                    # File JavaScript
│   │   └── main.js           # JavaScript utama
│   │
│   ├── img/                   # Folder gambar
│   │   ├── logo1.png         # Logo Mangga Muda
│   │   ├── logoBPS.png       # Logo BPS
│   │   ├── doc1.jpg - doc7.jpg  # Gambar dokumentasi
│   │   └── clients/          # Logo institusi mitra
│   │
│   ├── vendor/               # Library pihak ketiga
│   │   ├── bootstrap/        # Framework Bootstrap
│   │   ├── bootstrap-icons/  # Icon Bootstrap
│   │   ├── aos/              # Animate On Scroll
│   │   ├── glightbox/        # Lightbox untuk gambar/video
│   │   └── swiper/           # Slider/carousel
│   │
│   └── scss/                 # File SCSS (opsional)
│
└── forms/                    # Folder untuk form handler
    ├── contact.php           # Handler form kontak
    └── newsletter.php        # Handler newsletter
```

---

## 🛠️ Teknologi yang Digunakan

### 1. **HTML5**
- Struktur semantik modern
- Meta tags untuk SEO
- Responsive viewport

### 2. **CSS3**
- Custom properties (CSS Variables)
- Flexbox dan Grid Layout
- Media queries untuk responsivitas
- Animasi dan transisi

### 3. **JavaScript (Vanilla)**
- Event handling
- Scroll animations
- Mobile navigation
- Smooth scrolling

### 4. **Library & Framework**

#### **Bootstrap 5**
- Grid system untuk layout responsif
- Komponen UI siap pakai
- Utility classes

#### **Bootstrap Icons**
- Icon set lengkap
- Scalable vector icons
- Mudah dikustomisasi

#### **AOS (Animate On Scroll)**
- Animasi saat scroll
- Multiple animation types
- Konfigurasi delay dan duration

#### **GLightbox**
- Lightbox untuk gambar
- Video player (YouTube support)
- Touch-friendly

#### **Swiper**
- Slider/carousel modern
- Touch-enabled
- Responsive breakpoints
- Auto-play support

### 5. **Google Fonts**
- **Inter** - Font untuk semua teks (body, heading, navigasi)
  - Konsisten dengan Laravel Filament
  - Modern dan mudah dibaca
  - Mendukung berbagai weight (100-900)

---

## 🚀 Instalasi dan Setup

### Persyaratan Sistem
- Web browser modern (Chrome, Firefox, Safari, Edge)
- Text editor (VS Code, Sublime Text, dll)
- Web server lokal (XAMPP, WAMP, Live Server) - opsional

### Langkah-langkah Instalasi

#### **Step 1: Download/Clone Proyek**
```bash
# Jika menggunakan Git
git clone [URL_REPOSITORY]

# Atau download ZIP dan extract
```

#### **Step 2: Struktur File**
Pastikan struktur folder sesuai dengan yang dijelaskan di bagian [Struktur Proyek](#struktur-proyek).

#### **Step 3: Buka dengan Browser**

**Metode 1: Langsung Buka File**
1. Navigasi ke folder proyek
2. Double-click file `index.html`
3. File akan terbuka di browser default

**Metode 2: Menggunakan Live Server (Recommended)**
1. Install VS Code extension "Live Server"
2. Buka folder proyek di VS Code
3. Klik kanan pada `index.html`
4. Pilih "Open with Live Server"
5. Browser akan otomatis membuka dengan auto-reload

**Metode 3: Menggunakan XAMPP/WAMP**
1. Copy folder proyek ke `htdocs` (XAMPP) atau `www` (WAMP)
2. Start Apache server
3. Buka browser dan akses `http://localhost/LandingPageManggaMuda`

#### **Step 4: Verifikasi**
Pastikan semua komponen berfungsi:
- ✅ Navigasi menu bekerja
- ✅ Animasi scroll muncul
- ✅ Video player berfungsi
- ✅ Slider pembimbing bergerak
- ✅ Responsive di mobile

---

## 🎨 Komponen Landing Page

### 1. **Header & Navigation**

**Lokasi:** Baris 34-76 di `index.html`

**Komponen:**
- Logo BPS dan nama "Mangga Muda"
- Menu navigasi horizontal (desktop)
- Hamburger menu (mobile)
- Tombol "Masuk/Daftar"

**Fitur:**
- Fixed position saat scroll
- Smooth scroll ke section
- Active state pada menu
- Responsive mobile menu

**Kustomisasi:**
```html
<!-- Ubah logo -->
<img src="assets/img/logoBPS.png" alt="">

<!-- Ubah nama -->
<h1 class="sitename">Mangga Muda</h1>

<!-- Tambah/ubah menu -->
<li><a href="#section-id">Nama Menu</a></li>
```

### 2. **Hero Section**

**Lokasi:** Baris 80-98 di `index.html`

**Komponen:**
- Background image dengan logo
- Judul utama dengan animasi
- Subtitle deskriptif
- Tombol CTA "Daftar"
- Link video YouTube
- Hero image

**Animasi:**
- `fade-up` - Fade in dari bawah
- `zoom-out` - Zoom out effect
- Delay bertahap untuk efek cascade

**Kustomisasi:**
```html
<!-- Ubah judul -->
<h1 data-aos="fade-up">Selamat Datang di <span>Mangga Muda</span></h1>

<!-- Ubah deskripsi -->
<h4 data-aos="fade-up" data-aos-delay="100">Deskripsi Anda</h4>

<!-- Ubah link video -->
<a href="https://youtu.be/YOUR_VIDEO_ID" class="glightbox btn-watch-video">
```

### 3. **Featured Services Section**

**Lokasi:** Baris 101-142 di `index.html`

**Komponen:**
- 3 kartu layanan utama:
  1. Magang Mandiri
  2. Praktek Kerja Lapangan
  3. Pengambilan Data Penelitian

**Struktur Kartu:**
```html
<div class="service-item d-flex">
  <div class="icon flex-shrink-0">
    <i class="bi bi-briefcase"></i>  <!-- Icon -->
  </div>
  <div>
    <h4 class="title">Judul Layanan</h4>
    <p class="description">Deskripsi layanan</p>
  </div>
</div>
```

**Icon yang Digunakan:**
- `bi-briefcase` - Magang Mandiri
- `bi-card-checklist` - PKL
- `bi-bar-chart` - Penelitian

### 4. **About Section**

**Lokasi:** Baris 145-187 di `index.html`

**Komponen:**
- Penjelasan "Apa itu Mangga Muda?"
- 3 poin keunggulan dengan icon checklist
- Galeri gambar (1 besar + 2 kecil)

**Layout:**
- 2 kolom (desktop): Teks kiri, gambar kanan
- 1 kolom (mobile): Stack vertikal

**Kustomisasi Gambar:**
```html
<!-- Gambar besar -->
<img src="assets/img/doc1.jpg" class="img-fluid" alt="">

<!-- Gambar kecil -->
<img src="assets/img/doc2.jpg" class="img-fluid" alt="">
<img src="assets/img/doc3.jpg" class="img-fluid" alt="">
```

### 5. **Clients Section**

**Lokasi:** Baris 190-230 di `index.html`

**Komponen:**
- Judul "Dipercaya oleh Universitas & Sekolah Ternama"
- Grid logo institusi mitra (7 logo)

**Institusi yang Ditampilkan:**
1. SMK 1
2. SMK Al-Maarif
3. Universitas Diponegoro (UNDIP)
4. Universitas Negeri Semarang (UNNES)
5. Universitas Sebelas Maret (UNS)
6. Universitas Semarang (USM)
7. IAIN Kudus (IC)

**Grid Layout:**
- Desktop: 6 kolom (2 logo per baris)
- Tablet: 4 kolom (3 logo per baris)
- Mobile: 2 kolom (6 logo per baris)

### 6. **Features Section**

**Lokasi:** Baris 233-307 di `index.html`

**Komponen:**
- Tab navigation (kiri)
- Tab content dengan gambar (kanan)

**3 Fitur Utama:**
1. **Registrasi Magang** - Pendaftaran online
2. **Presensi Digital** - Absensi berbasis lokasi
3. **Monitoring Kegiatan** - Laporan harian

**Cara Kerja Tab:**
```html
<!-- Tab Button -->
<a class="nav-link active" data-bs-toggle="tab" data-bs-target="#features-tab-1">

<!-- Tab Content -->
<div class="tab-pane fade active show" id="features-tab-1">
  <img src="assets/img/doc4.jpg" alt="">
</div>
```

### 7. **Services/Benefits Section**

**Lokasi:** Baris 312-394 di `index.html`

**Komponen:**
- 6 kartu benefit dengan warna berbeda

**Benefit yang Ditampilkan:**
1. **Pengalaman di BPS** (Cyan)
2. **Sertifikat** (Orange)
3. **Pendampingan Mentor** (Teal)
4. **Peningkatan Keterampilan** (Red)
5. **Portofolio** (Indigo)
6. **Konversi SKS** (Pink)

**Struktur Kartu:**
```html
<div class="service-item item-cyan position-relative">
  <i class="bi bi-activity icon"></i>
  <div>
    <h3>Judul Benefit</h3>
    <p>Deskripsi benefit</p>
  </div>
</div>
```

**Warna Kartu:**
- `.item-cyan` - Biru muda
- `.item-orange` - Oranye
- `.item-teal` - Hijau kebiruan
- `.item-red` - Merah
- `.item-indigo` - Ungu
- `.item-pink` - Pink

### 8. **More Features/Program Section**

**Lokasi:** Baris 397-453 di `index.html`

**Komponen:**
- Deskripsi program
- 4 icon box program:
  1. Full Stack Developer
  2. Graphic Designer
  3. Content Writer
  4. Broadcasting
- Gambar ilustrasi

**Layout:**
- Desktop: Teks kiri, gambar kanan
- Mobile: Stack vertikal

### 9. **FAQ Section**

**Lokasi:** Baris 456-519 di `index.html`

**Komponen:**
- 5 pertanyaan umum dengan accordion

**Pertanyaan yang Dijawab:**
1. Siapa saja yang bisa mendaftar?
2. Berapa lama durasi magang?
3. Apakah magang luring atau daring?
4. Apakah mendapatkan sertifikat?
5. Apakah bisa konversi SKS?

**Cara Kerja Accordion:**
```javascript
// Di main.js baris 108-112
document.querySelectorAll('.faq-item h3, .faq-item .faq-toggle').forEach((faqItem) => {
  faqItem.addEventListener('click', () => {
    faqItem.parentNode.classList.toggle('faq-active');
  });
});
```

**Kustomisasi FAQ:**
```html
<div class="faq-item">
  <h3>Pertanyaan Anda?</h3>
  <div class="faq-content">
    <p>Jawaban Anda.</p>
  </div>
  <i class="faq-toggle bi bi-chevron-right"></i>
</div>
```

### 10. **Testimonials/Pembimbing Section**

**Lokasi:** Baris 522-629 di `index.html`

**Komponen:**
- Swiper slider dengan 4 kartu pembimbing
- Auto-play carousel
- Pagination dots

**Pembimbing yang Ditampilkan:**
1. Aji - Ketua Pembimbing
2. Rini Astuti - Pembimbing
3. M. Aziz - Pembimbing
4. M. Abdul Muhshi - Pembimbing

**Konfigurasi Swiper:**
```json
{
  "loop": true,
  "speed": 600,
  "autoplay": {
    "delay": 5000
  },
  "slidesPerView": "auto",
  "pagination": {
    "el": ".swiper-pagination",
    "type": "bullets",
    "clickable": true
  },
  "breakpoints": {
    "320": {
      "slidesPerView": 1,
      "spaceBetween": 40
    },
    "1200": {
      "slidesPerView": 3,
      "spaceBetween": 1
    }
  }
}
```

**Struktur Kartu:**
```html
<div class="swiper-slide">
  <div class="testimonial-item">
    <div class="stars">
      <i class="bi bi-star-fill"></i> × 5
    </div>
    <p>Testimoni pembimbing</p>
    <div class="profile mt-auto">
      <img src="#" class="testimonial-img" alt="">
      <h3>Nama Pembimbing</h3>
      <h4>Jabatan</h4>
    </div>
  </div>
</div>
```

### 11. **Contact Section**

**Lokasi:** Baris 632-715 di `index.html`

**Komponen:**
- Google Maps embed
- Informasi kontak:
  - Alamat: Jl. Sultan Hadiwijaya No.23, Demak
  - Telepon: (0291) 685445
  - Email: bps3321@bps.go.id

**Google Maps:**
```html
<iframe src="https://www.google.com/maps/embed?pb=..." 
        style="border:0; width: 100%; height: 100%; min-height: 400px;">
</iframe>
```

**Info Item:**
```html
<div class="info-item">
  <i class="bi bi-geo-alt"></i>
  <h3>Alamat</h3>
  <p>Jl. Sultan Hadiwijaya No.23, Krajan, Mangunjiwan, Demak</p>
</div>
```

### 12. **Footer**

**Lokasi:** Baris 719-786 di `index.html`

**Komponen:**
- Informasi kontak BPS
- Social media links (Twitter, Facebook, Instagram, YouTube, TikTok)
- Menu navigasi
- Link program
- Copyright

**Social Media:**
```html
<div class="social-links d-flex mt-4">
  <a href="https://x.com/bpskabdemak"><i class="bi bi-twitter-x"></i></a>
  <a href="https://www.facebook.com/bpsdemak3321"><i class="bi bi-facebook"></i></a>
  <a href="https://www.instagram.com/bpskabdemak/"><i class="bi bi-instagram"></i></a>
  <a href="https://www.youtube.com/channel/UCUSLymM56wEiJvc5dBWodeA"><i class="bi bi-youtube"></i></a>
  <a href="https://www.tiktok.com/@bpskabdemak"><i class="bi bi-tiktok"></i></a>
</div>
```

### 13. **Komponen Tambahan**

#### **Scroll Top Button**
```html
<a href="#" id="scroll-top" class="scroll-top">
  <i class="bi bi-arrow-up-short"></i>
</a>
```

**Fitur:**
- Muncul saat scroll > 100px
- Smooth scroll ke atas
- Animasi fade in/out

#### **Preloader**
```html
<div id="preloader"></div>
```

**Fitur:**
- Loading animation saat halaman dimuat
- Auto-remove setelah page load

---

## 🎨 Kustomisasi

### 1. **Mengubah Warna Tema**

**File:** `assets/css/main.css` (Baris 1-44)

```css
:root { 
  --background-color: #ffffff;
  --default-color: #3d4348;
  --heading-color: #3e5055;
  --accent-color: #f99a40;      /* Warna utama - UBAH INI */
  --surface-color: #ffffff;
  --contrast-color: #ffffff;
}
```

**Cara Mengubah:**
1. Buka `assets/css/main.css`
2. Cari `:root` di bagian atas
3. Ubah nilai `--accent-color` dengan warna pilihan Anda
4. Contoh: `--accent-color: #3498db;` (Biru)

### 2. **Mengubah Font**

**File:** `index.html` (Baris 18) dan `main.css` (Baris 5-9)

> **Catatan:** Landing page ini menggunakan font **Inter** untuk konsistensi dengan Laravel Filament.

**Di HTML:**
```html
<!-- Tambahkan Google Font baru -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
```

**Di CSS:**
```css
:root {
  --default-font: "Poppins", sans-serif;
  --heading-font: "Poppins", sans-serif;
  --nav-font: "Poppins", sans-serif;
}
```

### 3. **Mengubah Logo**

**File:** `index.html`

```html
<!-- Header Logo (Baris 38) -->
<img src="assets/img/logoBPS.png" alt="">

<!-- Hero Logo (Baris 82, 94) -->
<img src="assets/img/logo1.png" alt="">

<!-- Favicon (Baris 12) -->
<link href="assets/img/logo1.png" rel="icon">
```

**Langkah:**
1. Siapkan logo baru (format PNG/JPG)
2. Upload ke folder `assets/img/`
3. Ubah path di HTML sesuai nama file baru

### 4. **Menambah Section Baru**

**Template Section:**
```html
<section id="section-id" class="section-name section">
  <div class="container section-title" data-aos="fade-up">
    <h2>Judul Section</h2>
    <p>Deskripsi section</p>
  </div>

  <div class="container">
    <div class="row">
      <!-- Konten Anda -->
    </div>
  </div>
</section>
```

**Jangan Lupa:**
1. Tambahkan menu di navigasi
2. Tambahkan ID unik
3. Gunakan class `.section` untuk spacing

### 5. **Mengubah Animasi**

**File:** `index.html`

**Atribut AOS yang Tersedia:**
```html
<!-- Fade -->
data-aos="fade-up"
data-aos="fade-down"
data-aos="fade-left"
data-aos="fade-right"

<!-- Zoom -->
data-aos="zoom-in"
data-aos="zoom-out"

<!-- Flip -->
data-aos="flip-up"
data-aos="flip-down"

<!-- Delay (ms) -->
data-aos-delay="100"
data-aos-delay="200"
```

**Konfigurasi Global:**
File: `assets/js/main.js` (Baris 88-95)
```javascript
AOS.init({
  duration: 600,      // Durasi animasi (ms)
  easing: 'ease-in-out',
  once: true,         // Animasi hanya sekali
  mirror: false
});
```

### 6. **Mengubah Konten Teks**

**Semua teks dapat diubah langsung di `index.html`**

**Contoh Lokasi:**
- Judul Hero: Baris 86
- Deskripsi About: Baris 152-161
- FAQ: Baris 471-509
- Footer: Baris 728-731

### 7. **Menambah/Menghapus Menu**

**File:** `index.html` (Baris 43-69)

**Tambah Menu:**
```html
<li><a href="#section-id">Nama Menu</a></li>
```

**Menu Dropdown:**
```html
<li class="dropdown">
  <a href="#"><span>Dropdown</span> <i class="bi bi-chevron-down"></i></a>
  <ul>
    <li><a href="#">Sub Menu 1</a></li>
    <li><a href="#">Sub Menu 2</a></li>
  </ul>
</li>
```

### 8. **Mengubah Gambar**

**Lokasi Gambar:**
- Hero: `assets/img/logo1.png`
- About: `assets/img/doc1.jpg`, `doc2.jpg`, `doc3.jpg`
- Features: `assets/img/doc4.jpg`, `doc6.jpg`, `doc7.jpg`
- Program: `assets/img/doc5.jpg`
- Clients: `assets/img/clients/`

**Format yang Disarankan:**
- Logo: PNG dengan background transparan
- Foto: JPG dengan resolusi 1200x800px
- Icon: SVG atau PNG

---

## 🚀 Panduan Deployment

### 1. **Hosting Gratis**

#### **GitHub Pages**
```bash
# 1. Buat repository di GitHub
# 2. Upload semua file
# 3. Settings > Pages > Source: main branch
# 4. Akses di: https://username.github.io/repository-name
```

#### **Netlify**
1. Daftar di [netlify.com](https://netlify.com)
2. Drag & drop folder proyek
3. Otomatis deploy
4. Custom domain tersedia

#### **Vercel**
1. Daftar di [vercel.com](https://vercel.com)
2. Import repository GitHub
3. Auto-deploy setiap push
4. Free SSL certificate

### 2. **Hosting Berbayar**

#### **Shared Hosting (Niagahoster, Hostinger, dll)**
1. Beli paket hosting
2. Upload via FTP/cPanel File Manager
3. Extract di folder `public_html`
4. Akses via domain

**Struktur Upload:**
```
public_html/
├── index.html
├── assets/
├── forms/
└── ...
```

### 3. **Optimasi Sebelum Deploy**

#### **Minify CSS & JS**
```bash
# Gunakan online tools:
# - CSS Minifier: cssminifier.com
# - JS Minifier: javascript-minifier.com
```

#### **Compress Gambar**
```bash
# Tools:
# - TinyPNG: tinypng.com
# - ImageOptim (Mac)
# - RIOT (Windows)
```

#### **Enable Caching**
Tambahkan `.htaccess` (untuk Apache):
```apache
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType image/jpg "access plus 1 year"
  ExpiresByType image/jpeg "access plus 1 year"
  ExpiresByType image/png "access plus 1 year"
  ExpiresByType text/css "access plus 1 month"
  ExpiresByType application/javascript "access plus 1 month"
</IfModule>
```

### 4. **Checklist Sebelum Deploy**

- [ ] Semua link berfungsi
- [ ] Gambar ter-load dengan baik
- [ ] Video YouTube berfungsi
- [ ] Form kontak bekerja (jika ada)
- [ ] Responsive di semua device
- [ ] Meta tags SEO lengkap
- [ ] Favicon terpasang
- [ ] Google Analytics (opsional)
- [ ] SSL certificate aktif

---

## 🔧 Troubleshooting

### 1. **Gambar Tidak Muncul**

**Penyebab:**
- Path gambar salah
- File tidak ada
- Case-sensitive di Linux hosting

**Solusi:**
```html
<!-- Pastikan path benar -->
<img src="assets/img/logo1.png" alt="">

<!-- Bukan -->
<img src="Assets/Img/Logo1.png" alt="">
```

### 2. **Animasi AOS Tidak Bekerja**

**Penyebab:**
- Library AOS tidak ter-load
- JavaScript error

**Solusi:**
1. Cek console browser (F12)
2. Pastikan file `aos.js` dan `aos.css` ada
3. Cek urutan loading script

### 3. **Menu Mobile Tidak Muncul**

**Penyebab:**
- JavaScript error
- Bootstrap JS tidak ter-load

**Solusi:**
```html
<!-- Pastikan script ini ada sebelum </body> -->
<script src="assets/vendor/bootstrap/js/bootstrap.bundle.min.js"></script>
<script src="assets/js/main.js"></script>
```

### 4. **Swiper Slider Tidak Bergerak**

**Penyebab:**
- Swiper JS tidak ter-load
- Konfigurasi JSON salah

**Solusi:**
1. Cek file `swiper-bundle.min.js` ada
2. Validasi JSON di `.swiper-config`
3. Cek console untuk error

### 5. **Video YouTube Tidak Play**

**Penyebab:**
- Link YouTube salah
- GLightbox tidak ter-load

**Solusi:**
```html
<!-- Format link yang benar -->
<a href="https://youtu.be/VIDEO_ID" class="glightbox">

<!-- Pastikan GLightbox loaded -->
<script src="assets/vendor/glightbox/js/glightbox.min.js"></script>
```

### 6. **Smooth Scroll Tidak Bekerja**

**Penyebab:**
- CSS `scroll-behavior` tidak support
- JavaScript error

**Solusi:**
```css
/* Di main.css */
:root {
  scroll-behavior: smooth;
}
```

### 7. **Form Kontak Tidak Kirim Email**

**Penyebab:**
- PHP mail() tidak dikonfigurasi
- Server tidak support PHP

**Solusi:**
1. Gunakan service seperti FormSpree atau EmailJS
2. Konfigurasi SMTP di server
3. Gunakan API email service

### 8. **Layout Berantakan di Mobile**

**Penyebab:**
- Viewport meta tag tidak ada
- CSS responsive tidak bekerja

**Solusi:**
```html
<!-- Pastikan ada di <head> -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### 9. **Font Tidak Muncul**

**Penyebab:**
- Google Fonts tidak ter-load
- Koneksi internet lambat

**Solusi:**
```html
<!-- Preconnect untuk speed -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
```

### 10. **Performance Lambat**

**Solusi:**
1. Compress semua gambar
2. Minify CSS & JS
3. Enable browser caching
4. Gunakan CDN untuk library
5. Lazy load images

---

## 📞 Kontak & Support

Jika Anda memiliki pertanyaan atau membutuhkan bantuan:

**BPS Kabupaten Demak**
- **Alamat:** Jl. Sultan Hadiwijaya No.23, Krajan, Mangunjiwan, Demak
- **Telepon:** (0291) 685445
- **Email:** bps3321@bps.go.id

**Social Media:**
- Twitter: [@bpskabdemak](https://x.com/bpskabdemak)
- Facebook: [bpsdemak3321](https://www.facebook.com/bpsdemak3321)
- Instagram: [@bpskabdemak](https://www.instagram.com/bpskabdemak/)
- YouTube: [BPS Kabupaten Demak](https://www.youtube.com/channel/UCUSLymM56wEiJvc5dBWodeA)
- TikTok: [@bpskabdemak](https://www.tiktok.com/@bpskabdemak)

---

## 📝 Changelog

### Version 1.0.0 (2026)
- ✅ Initial release
- ✅ Responsive design
- ✅ 12 sections lengkap
- ✅ Animasi AOS
- ✅ Swiper slider
- ✅ Google Maps integration
- ✅ Video lightbox
- ✅ Mobile navigation

---

## 📄 Lisensi

© Copyright **Mangga Muda** - All Rights Reserved

Designed by **Magang 2026**

---

**Terakhir Diperbarui:** Januari 2026
