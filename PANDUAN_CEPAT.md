# 📝 Panduan Cepat - Landing Page Mangga Muda

## 🎯 Untuk Pemula

### Langkah 1: Buka File
1. Buka folder `LandingPageManggaMuda`
2. Double-click file `index.html`
3. Landing page akan terbuka di browser

### Langkah 2: Edit Konten
1. Buka `index.html` dengan text editor (Notepad++, VS Code, dll)
2. Cari teks yang ingin diubah
3. Edit dan simpan
4. Refresh browser untuk melihat perubahan

---

## 🎨 Kustomisasi Umum

### Mengubah Warna
**File:** `assets/css/main.css`
**Baris:** 16

```css
--accent-color: #f99a40;  /* Warna oranye default */
```

**Pilihan warna:**
- Biru: `#3498db`
- Hijau: `#2ecc71`
- Merah: `#e74c3c`
- Ungu: `#9b59b6`

### Mengubah Logo
1. Siapkan logo baru (PNG/JPG)
2. Rename menjadi `logoBPS.png` dan `logo1.png`
3. Copy ke folder `assets/img/`
4. Replace file lama

### Mengubah Gambar
**Lokasi gambar:**
- About section: `assets/img/doc1.jpg`, `doc2.jpg`, `doc3.jpg`
- Features section: `assets/img/doc4.jpg`, `doc6.jpg`, `doc7.jpg`
- Program section: `assets/img/doc5.jpg`

**Cara:**
1. Siapkan gambar baru (ukuran 1200x800px recommended)
2. Rename sesuai nama file yang ingin diganti
3. Copy ke `assets/img/`
4. Replace file lama

### Mengubah Teks

#### Judul Utama (Hero)
**File:** `index.html`
**Baris:** 86
```html
<h1 data-aos="fade-up">Selamat Datang di <span>Mangga Muda</span></h1>
```

#### Deskripsi Hero
**Baris:** 88
```html
<h4 data-aos="fade-up" data-aos-delay="100">Deskripsi Anda di sini</h4>
```

#### Informasi Kontak
**Baris:** 655, 663, 671
```html
<p>Alamat Anda</p>
<p>Telepon Anda</p>
<p>Email Anda</p>
```

---

## 📱 Menu Navigasi

### Menambah Menu Baru
**File:** `index.html`
**Baris:** 43-69

```html
<!-- Tambahkan di dalam <ul> -->
<li><a href="#section-id">Nama Menu</a></li>
```

### Menghapus Menu
Hapus atau comment (`<!-- -->`) baris menu yang tidak diperlukan.

---

## 🖼️ Section Landing Page

### 1. Hero Section
**Baris:** 80-98
- Judul utama
- Deskripsi
- Tombol CTA
- Video link

### 2. Featured Services
**Baris:** 101-142
- 3 kartu layanan
- Icon dan deskripsi

### 3. About
**Baris:** 145-187
- Penjelasan Mangga Muda
- Galeri gambar

### 4. Clients/Partners
**Baris:** 190-230
- Logo institusi mitra

### 5. Features
**Baris:** 233-307
- Tab fitur unggulan
- Gambar ilustrasi

### 6. Benefits
**Baris:** 312-394
- 6 kartu benefit
- Warna berbeda

### 7. Program
**Baris:** 397-453
- 4 program magang
- Icon box

### 8. FAQ
**Baris:** 456-519
- 5 pertanyaan umum
- Accordion

### 9. Testimonials
**Baris:** 522-629
- Slider pembimbing
- Auto-play

### 10. Contact
**Baris:** 632-715
- Google Maps
- Info kontak

---

## 🚀 Upload ke Internet

### Cara 1: GitHub Pages (Gratis)
1. Buat akun di [github.com](https://github.com)
2. Buat repository baru
3. Upload semua file
4. Settings > Pages > Enable
5. Akses di `https://username.github.io/repository-name`

### Cara 2: Netlify (Gratis)
1. Buka [netlify.com](https://netlify.com)
2. Drag & drop folder proyek
3. Selesai! Dapat link gratis

### Cara 3: Hosting Berbayar
1. Beli hosting (Niagahoster, Hostinger, dll)
2. Upload via cPanel File Manager
3. Extract di folder `public_html`
4. Akses via domain

---

## ❓ Masalah Umum

### Gambar tidak muncul
✅ Cek path gambar benar
✅ Pastikan file ada di folder `assets/img/`
✅ Cek huruf besar/kecil (case-sensitive)

### Menu tidak berfungsi
✅ Pastikan ID section sesuai dengan href menu
✅ Contoh: `<a href="#about">` harus ada `<section id="about">`

### Animasi tidak jalan
✅ Cek koneksi internet (AOS butuh internet)
✅ Buka console browser (F12) untuk cek error

### Layout berantakan di mobile
✅ Pastikan ada meta viewport di `<head>`
✅ Jangan ubah class Bootstrap

---

## 📚 Dokumentasi Lengkap

Untuk panduan detail, baca:
- **DOKUMENTASI.md** - Dokumentasi lengkap
- **README.md** - Panduan umum

---

## 📞 Butuh Bantuan?

**BPS Kabupaten Demak**
- ☎️ (0291) 685445
- 📧 bps3321@bps.go.id
- 📍 Jl. Sultan Hadiwijaya No.23, Demak

---

**Selamat berkreasi! 🎨**
