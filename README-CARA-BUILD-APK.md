# Petualangan Ilmuwan Cilik: Arena Sains (Android Edition)

Paket ini berisi **Project Android Studio / Gradle (Kotlin)** yang sudah dioptimalkan untuk **Android terbaru (Android 14, Android 15, & Android 16 / API Level 35)** serta versi **PWA Instan** yang bisa langsung dipasang di HP Android tanpa komputer.

---

## 3 Cara Mengubah Menjadi Aplikasi di HP Android

### Cara 1: Paling Praktis (Tanpa Install Android Studio — 2 Menit via GitHub Actions)
Project ini sudah dilengkapi workflow otomatis `.github/workflows/build-apk.yml`.
1. Buat akun gratis di [GitHub.com](https://github.com) lalu buat repository baru (misal: `arena-sains-android`).
2. Upload seluruh isi folder ini ke repository tersebut.
3. Buka tab **Actions** di repository GitHub kamu, pilih workflow **Build Android APK**, lalu klik **Run workflow** (atau otomatis berjalan saat upload).
4. Tunggu sekitar **2 menit** hingga centang hijau muncul, lalu unduh file **`Petualangan-Ilmuwan-Cilik-Android`** di bagian **Artifacts** di halaman tersebut.
5. Kirim file `.apk` ke HP Android kamu dan klik **Instal**!

---

### Cara 2: Compile Langsung via Android Studio (Windows / Mac / Linux)
1. Buka **Android Studio** (versi Koala / Ladybug / Meerkat atau terbaru).
2. Pilih **Open** dan arahkan ke folder project ini.
3. Tunggu proses *Gradle Sync* selesai otomatis.
4. Klik menu di atas: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Setelah selesai, klik **locate** pada notifikasi di pojok kanan bawah untuk mengambil file **`app-debug.apk`** yang siap diinstal di semua HP Android (Android 7.0 hingga Android 15/16).

---

### Cara 3: Pasang Instan Tanpa Build (PWA / WebAPK di HP Android — 10 Detik)
Di dalam folder **`PWA-Instan/`** terdapat file `index.html` dan `manifest.json`:
1. Upload folder `PWA-Instan/` ke layanan gratis seperti [Netlify Drop](https://app.netlify.com/drop) atau GitHub Pages.
2. Buka link-nya menggunakan **Google Chrome di HP Android**.
3. Muncul tombol/menu **"Tambahkan ke Layar Utama" / "Instal Aplikasi"** -> ketuk **Instal**.
4. Aplikasi akan muncul di layar utama HP lengkap dengan ikon, layar penuh tanpa bilah alamat browser, dan berjalan sangat ringan.

---

## Penyempurnaan UI/UX Khusus Android yang Sudah Ditanamkan
- **Kompatibel Android Terbaru (API 35 / Android 15–16):** Mendukung *Edge-to-Edge Display* dan membaca *WindowInsets* otomatis agar tombol tidak tertutup poni layar (*notch*) maupun bilah navigasi gestur di bagian bawah.
- **Integrasi Link Iklan Sponsor Shopee:** Dilengkapi `AndroidBridge` & `WebViewClient` khusus agar 5 tautan sponsor Shopee (`s.shopee.co.id`) langsung terbuka mulus di aplikasi Shopee / Chrome, dan ketika pemain menekan tombol *Back* kembali ke game, timer verifikasi 8 detik otomatis berlanjut untuk klaim **+2 Nyawa**.
- **Audio Engine & Haptic Feedback:** Musik latar prosedural (Web Audio API) otomatis *pause* saat pemain berpindah aplikasi atau membuka link sponsor, dan aktif kembali saat kembali ke game, disertai getaran halus (*vibrate*) saat menjawab soal.
- **Keyboard Pintar untuk Isian Singkat:** Menggunakan `adjustResize`, `enterkeyhint="send"`, serta menonaktifkan *autocorrect* keyboard Android agar anak tidak terganggu koreksi kata otomatis saat mengetik jawaban sains.
