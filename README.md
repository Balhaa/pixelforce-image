# PixelForge Local — Client-Side Studio Image Processor

**PixelForge Local** adalah aplikasi studio berbasis web untuk pengolahan gambar, kompresi, konversi format modern, penyesuaian warna/filter (*color grading*), serta peningkatan skala resolusi hingga **8K UHD (7680px+)**. Aplikasi ini beroperasi **100% di sisi klien (client-side)** melalui peramban (browser) menggunakan teknologi **HTML5 Canvas API**, tanpa ada data yang diunggah ke server eksternal (*zero server upload*).

---

## ✨ Fitur Utama

- 🔒 **100% Offline & Privasi Terjamin (Zero Server Upload)**
  - Seluruh pemrosesan (kompresi, filter, resize) berlangsung lokal di memori browser.
  - Sangat aman untuk mengolah dokumen rahasia, identitas (KTP/SIM/Paspor), dokumen medis, atau aset internal perusahaan.
- ⚡ **Multi-Input Fleksibel**
  - **Drag & Drop** langsung ke kanvas.
  - **File Picker** untuk memilih gambar dari penyimpanan lokal.
  - **Clipboard Paste (`Ctrl + V` / `Cmd + V`)** langsung dari tangkapan layar atau salinan gambar.
- 🔄 **Konversi Format Modern**
  - Mendukung format output: **WEBP**, **JPEG**, **PNG**, dan **AVIF**.
  - Mengurangi ukuran file secara drastis (hingga 70%–90%) untuk optimasi performa web & SEO.
- 🎚️ **Kompresi Presisi & Telemetri Real-Time**
  - Pengaturan kualitas kompresi fleksibel (1% – 100%).
  - Telemetri langsung menampilkan ukuran file asli vs output, persentase penghematan ukuran (*savings delta*), dan dimensi piksel.
- 📐 **Pengubahan Dimensi (Resize) hingga 8K UHD**
  - Penguncian rasio aspek (*Aspect Ratio Lock*).
  - Preset dimensi instan: **50%**, **1080p (FHD)**, **4K (3840px)**, **8K UHD (7680px)**, dan ukuran asli (**Orig**).
  - Kemampuan engine kanvas hingga resolusi tinggi untuk kebutuhan cetak atau wallpaper retina.
- 🎨 **Studio Adjustments & Preset Warna**
  - Slider presisi untuk: *Brightness*, *Contrast*, *Saturation*, *Grayscale*, dan *Gaussian Blur*.
  - Preset instan: **Auto-Enhance** (analisis histogram otomatis), **Vivid**, **Crisp**, **Cinema**, **Noir**, dan **Soft**.
- 🔍 **Interactive Before / After Split-Slider**
  - Membandingkan detail piksel gambar asli vs hasil olahan secara berdampingan dengan pembagi interaktif yang dapat digeser.

---

## 🚀 Cara Menjalankan

Karena aplikasi ini dibangun secara mandiri dalam satu file HTML (*single-file portable architecture*):

1. **Buka Langsung di Browser**
   - Cukup klik dua kali (double click) file:
     ```text
     pixelforge_local_client_side_image_processor (1).html
     ```
   - Atau klik kanan file tersebut ➡️ **Open With** ➡️ pilih peramban modern favorit Anda (Google Chrome, Microsoft Edge, Mozilla Firefox, Brave, Safari, dll).
2. **Tidak Memerlukan Server Backend**
   - Tidak memerlukan instalasi Node.js, Python, PHP, Apache, ataupun basis data.
   - Dapat dijalankan bahkan saat perangkat komputer tidak terhubung ke jaringan internet (*offline mode*).

---

## 🛠️ Langkah Penggunaan Singkat

1. **Muat Gambar**:
   - Tarik & lepas gambar ke kanvas, klik tombol *Pilih File Lokal*, atau tekan `Ctrl + V`.
2. **Atur Format & Dimensi**:
   - Pada panel kanan (*Studio Inspector*), pilih format output (misalnya `WEBP` untuk web, `PNG` untuk transparansi).
   - Tentukan kualitas kompresi atau pilih preset resolusi (misal `1080p`, `4K`, atau `8K`).
3. **Kustomisasi Tampilan (Opsional)**:
   - Gunakan fitur preset seperti `Auto`, `Vivid`, `Cinema`, atau atur slider warna sesuai kebutuhan.
4. **Periksa Kualitas**:
   - Geser pembagi vertikal di tengah kanvas untuk membandingkan ketajaman dan detail piksel antara gambar original dan hasil olahan.
5. **Unduh Hasil**:
   - Klik tombol **Unduh Gambar** di bagian bawah panel inspector untuk menyimpan file hasil olahan ke perangkat Anda.

---

## 💻 Spesifikasi Teknis

- **Core Engine:** HTML5 Canvas 2D Context API & Offscreen Canvas Processing
- **Styling & UI:** Tailwind CSS (Modern Dark Studio Theme), Google Fonts (*Plus Jakarta Sans* & *JetBrains Mono*)
- **Icons:** Lucide Icons
- **Kompatibilitas Format:** PNG, JPEG, WEBP, AVIF, GIF, SVG, BMP

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan pengolahan citra lokal yang cepat, aman, dan efisien. Bebas digunakan dan dikembangkan lebih lanjut.
