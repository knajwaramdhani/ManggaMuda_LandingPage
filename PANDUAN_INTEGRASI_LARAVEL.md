# 🚀 Panduan Integrasi Landing Page ke Laravel Filament

## 📋 Overview

Panduan ini akan membantu kamu mengintegrasikan landing page Mangga Muda ke dalam project Laravel Filament yang sudah ada.

**Struktur yang akan dibuat:**
```
domain.com           → Landing page baru (halaman utama)
domain.com/admin     → Filament dashboard
```

---

## 📂 Step 1: Persiapan File

### 1.1 Copy Folder Assets

Copy folder `assets` ke dalam project Laravel:

```
Main Project Laravel/
├── public/
│   └── landing/              ← BUAT FOLDER INI
│       └── assets/           ← COPY FOLDER ASSETS KE SINI
│           ├── css/
│           ├── js/
│           ├── img/
│           └── vendor/
```

**Cara:**
1. Buka folder main project Laravel kamu
2. Masuk ke folder `public/`
3. Buat folder baru bernama `landing`
4. Copy seluruh folder `assets` dari landing page ini ke `public/landing/`

### 1.2 Copy Folder Forms (Opsional)

Jika kamu mau pakai form contact/newsletter:

```
Main Project Laravel/
├── public/
│   └── landing/
│       └── forms/            ← COPY FOLDER FORMS (opsional)
```

---

## 📝 Step 2: Buat Blade Template

### 2.1 Buat File Blade

Buat file baru di Laravel project:

**Lokasi:** `resources/views/landing.blade.php`

### 2.2 Convert HTML ke Blade

Copy isi dari `index.html` dan paste ke `landing.blade.php`, lalu ubah:

**SEBELUM (index.html):**
```html
<link href="assets/css/main.css" rel="stylesheet">
<script src="assets/js/main.js"></script>
<img src="assets/img/logo1.png" alt="">
```

**SESUDAH (landing.blade.php):**
```blade
<link href="{{ asset('landing/assets/css/main.css') }}" rel="stylesheet">
<script src="{{ asset('landing/assets/js/main.js') }}"></script>
<img src="{{ asset('landing/assets/img/logo1.png') }}" alt="">
```

**Pola penggantian:**
- `assets/` → `{{ asset('landing/assets/') }}`
- `href="assets/` → `href="{{ asset('landing/assets/`
- `src="assets/` → `src="{{ asset('landing/assets/`

### 2.3 Script Otomatis (Opsional)

Atau gunakan Find & Replace di text editor:

**Find:** `assets/`  
**Replace:** `{{ asset('landing/assets/`) }}`

Lalu perbaiki manual untuk tag yang benar:
- `<link href="{{ asset('landing/assets/...') }}">`
- `<script src="{{ asset('landing/assets/...') }}">`
- `<img src="{{ asset('landing/assets/...') }}">`

---

## 🛣️ Step 3: Setup Route

### 3.1 Buka File Routes

**Lokasi:** `routes/web.php`

### 3.2 Tambahkan Route Landing Page

Tambahkan di **PALING ATAS** file `web.php`:

```php
<?php

use Illuminate\Support\Facades\Route;

// Landing Page - Halaman Utama
Route::get('/', function () {
    return view('landing');
})->name('landing');

// Route lain di bawah...
```

### 3.3 Pastikan Route Filament Tidak Konflik

Route Filament biasanya sudah otomatis di `/admin`, jadi tidak akan konflik.

Cek di `config/filament.php`:

```php
'path' => env('FILAMENT_PATH', 'admin'),
```

---

## 🔗 Step 4: Update Link "Masuk/Daftar"

### 4.1 Buka File Blade

Edit `resources/views/landing.blade.php`

### 4.2 Update Tombol Header

**Cari baris ini (sekitar baris 73):**
```html
<a class="btn-getstarted" href="#">Masuk/Daftar</a>
```

**Ganti dengan:**
```blade
<a class="btn-getstarted" href="{{ route('filament.admin.auth.login') }}">Masuk/Daftar</a>
```

### 4.3 Update Tombol Hero (Opsional)

**Cari baris ini (sekitar baris 91):**
```html
<a href="#" class="btn-get-started">Daftar</a>
```

**Ganti dengan:**
```blade
<a href="{{ route('filament.admin.auth.login') }}" class="btn-get-started">Daftar</a>
```

---

## ✅ Step 5: Testing

### 5.1 Jalankan Laravel Server

```bash
cd path/to/main/project
php artisan serve
```

### 5.2 Buka Browser

1. **Landing Page:** `http://localhost:8000/`
   - ✅ Harus tampil landing page baru
   - ✅ Cek semua gambar muncul
   - ✅ Cek animasi jalan
   - ✅ Cek slider berfungsi

2. **Filament Admin:** `http://localhost:8000/admin`
   - ✅ Harus tetap bisa akses dashboard
   - ✅ Login masih berfungsi

3. **Tombol "Masuk/Daftar":**
   - ✅ Klik tombol, harus redirect ke `/admin/login`

---

## 🐛 Troubleshooting

### Masalah 1: Gambar Tidak Muncul

**Penyebab:** Path asset salah

**Solusi:**
1. Pastikan folder `assets` ada di `public/landing/assets/`
2. Cek semua path pakai `{{ asset('landing/assets/...') }}`
3. Clear cache: `php artisan cache:clear`

### Masalah 2: CSS/JS Tidak Load

**Penyebab:** Path vendor salah

**Solusi:**
1. Pastikan folder `vendor` ada di `public/landing/assets/vendor/`
2. Cek path Bootstrap, AOS, Swiper, dll
3. Buka browser console (F12) untuk lihat error

### Masalah 3: Route Konflik

**Penyebab:** Ada route lain yang pakai `/`

**Solusi:**
1. Buka `routes/web.php`
2. Pastikan route landing page di **paling atas**
3. Comment route lama yang pakai `/`

### Masalah 4: Tombol "Masuk/Daftar" Error 404

**Penyebab:** Route name Filament salah

**Solusi:**
Cek route Filament dengan:
```bash
php artisan route:list | grep filament
```

Lalu sesuaikan route name di blade.

---

## 📋 Checklist Integrasi

- [ ] Copy folder `assets` ke `public/landing/assets/`
- [ ] Buat file `resources/views/landing.blade.php`
- [ ] Convert semua path `assets/` ke `{{ asset('landing/assets/') }}`
- [ ] Tambahkan route `/` di `routes/web.php`
- [ ] Update link "Masuk/Daftar" ke route Filament
- [ ] Test landing page di browser
- [ ] Test Filament admin masih berfungsi
- [ ] Test tombol "Masuk/Daftar" redirect ke login
- [ ] Cek semua gambar, CSS, JS load dengan benar
- [ ] Cek animasi dan slider berfungsi

---

## 🎯 Struktur Akhir Project

```
Main Project Laravel/
├── app/
├── config/
├── database/
├── public/
│   └── landing/                    ← FOLDER BARU
│       ├── assets/
│       │   ├── css/
│       │   │   └── main.css
│       │   ├── js/
│       │   │   └── main.js
│       │   ├── img/
│       │   │   ├── logo1.png
│       │   │   ├── logoBPS.png
│       │   │   └── ...
│       │   └── vendor/
│       │       ├── bootstrap/
│       │       ├── aos/
│       │       ├── swiper/
│       │       └── ...
│       └── forms/ (opsional)
├── resources/
│   └── views/
│       └── landing.blade.php       ← FILE BARU
├── routes/
│   └── web.php                     ← EDIT FILE INI
└── ...
```

---

## 🔄 Bonus: Redirect Otomatis Setelah Login

Jika kamu mau user yang sudah login langsung ke dashboard (bukan balik ke landing):

**Edit:** `app/Providers/Filament/AdminPanelProvider.php`

```php
use Filament\Http\Responses\Auth\Contracts\LoginResponse;

public function panel(Panel $panel): Panel
{
    return $panel
        // ... config lain
        ->login()
        ->loginRouteSlug('login')
        ->authGuard('web');
}

// Tambahkan di class AdminPanelProvider
public function register(): void
{
    $this->app->singleton(
        LoginResponse::class,
        \App\Http\Responses\LoginResponse::class
    );
}
```

**Buat file:** `app/Http/Responses/LoginResponse.php`

```php
<?php

namespace App\Http\Responses;

use Filament\Http\Responses\Auth\Contracts\LoginResponse as LoginResponseContract;

class LoginResponse implements LoginResponseContract
{
    public function toResponse($request)
    {
        return redirect()->intended(filament()->getUrl());
    }
}
```

---

## 📞 Butuh Bantuan?

Jika ada masalah saat integrasi:

1. **Cek Laravel Log:** `storage/logs/laravel.log`
2. **Cek Browser Console:** F12 → Console tab
3. **Clear Cache:**
   ```bash
   php artisan cache:clear
   php artisan config:clear
   php artisan route:clear
   php artisan view:clear
   ```

---

## ✨ Selesai!

Setelah semua step di atas, landing page baru kamu sudah terintegrasi dengan Laravel Filament! 🎉

**Hasil:**
- ✅ `domain.com` → Landing page baru
- ✅ `domain.com/admin` → Filament dashboard
- ✅ Font Inter konsisten di landing & dashboard
- ✅ Tombol "Masuk/Daftar" langsung ke login Filament

---

**Dibuat:** 19 Januari 2026  
**Untuk:** Integrasi Landing Page Mangga Muda ke Laravel Filament
