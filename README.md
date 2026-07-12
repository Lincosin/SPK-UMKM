# SPK Penentuan Prioritas Wilayah Pembinaan UMKM Kota Denpasar

Aplikasi Sistem Pendukung Keputusan (SPK) berbasis web untuk menentukan prioritas wilayah pembinaan Usaha Mikro, Kecil, dan Menengah (UMKM) di Kota Denpasar menggunakan metode **WASPAS (Weighted Aggregated Sum Product Assessment)**.

Aplikasi ini dibangun menggunakan teknologi *front-end* murni (HTML, CSS, Vanilla JS) sehingga sangat ringan, mudah dijalankan, dan dilengkapi dengan visualisasi data interaktif menggunakan **Chart.js**.

---

## Fitur Utama

- **Perhitungan Metode WASPAS:** Proses normalisasi matrix, perhitungan skor *Weighted Sum Model* (WSM), *Weighted Product Model* (WPM), hingga nilai kombinasi akhir ($Q_i$) dilakukan secara *real-time* via JavaScript.
- **Visualisasi Grafik (Chart.js):** Hasil peringan prioritas wilayah ditampilkan dalam bentuk grafik yang interaktif dan mudah dipahami.
- **Manajemen Data Dinamis:** Memungkinkan input data alternatif (kecamatan/wilayah di Denpasar) dan kriteria penilaian langsung melalui antarmuka web.
- **Tanpa Database / Server-side:** Berjalan sepenuhnya di sisi klien (*client-side*), cocok untuk deployment cepat di GitHub Pages.

---

## Teknologi yang Digunakan

- **HTML5:** Struktur semantik aplikasi.
- **CSS3:** Desain antarmuka yang bersih dan responsif.
- **Vanilla JavaScript (ES6+):** Engine utama pemrosesan algoritma WASPAS.
- **Chart.js:** *Library* grafik untuk visualisasi peringkat hasil akhir SPK.

---

## Alur Kerja Metode WASPAS di Aplikasi

Metode WASPAS mengombinasikan dua kriteria optimalisasi untuk meningkatkan akurasi keputusan:
1. **Normalisasi Matriks Keputusan:** Mengubah nilai setiap kriteria menjadi skala yang seragam (Benefit / Cost).
2. **Weighted Sum Model (WSM):** Menghitung nilai skor berdasarkan penjumlahan berbobot.
3. **Weighted Product Model (WPM):** Menghitung nilai skor berdasarkan perkalian berbobot.
4. **Nilai Kombinasi ($Q_i$):** Menggabungkan hasil WSM dan WPM dengan parameter $\lambda$ (umumnya $\lambda = 0.5$) untuk mendapatkan ranking akhir wilayah yang paling membutuhkan pembinaan.

---

## Cara Menjalankan Project

Karena project ini tidak menggunakan server-side *environment* (seperti Node.js atau PHP), kamu bisa langsung menjalankannya di komputer lokal tanpa perlu *install* ribuan *dependency*:

1. **Clone repositori ini:**
   ```bash
   git clone [https://github.com/Lincosin/SPK-UMKM.git](https://github.com/Lincosin/SPK-UMKM.git)
