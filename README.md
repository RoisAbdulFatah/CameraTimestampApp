# Camera Timestamp, Weather & Location

> **Developed by Rois Abdul Fatah**

| Informasi | Detail |
| :--- | :--- |
| **Nama** | Rois Abdul Fatah |
| **Prodi** | Teknik Informatika |
| **Perguruan Tinggi** | Universitas Langlangbuana |

### Download Aplikasi (Android `.apk`)

[![Download APK (Android)](https://img.shields.io/badge/Download_APK-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://expo.dev/accounts/roisabdulfatah/projects/camera-timestamp-weather-location/builds/383625a4-55fe-4cfd-bc6b-6f226b85b408)

> Klik tombol di atas untuk membuka halaman build Expo dan mengunduh file `.apk` langsung ke perangkat Android Anda.

---

## 1. Tentang Program

**Camera Timestamp, Weather & Location** adalah aplikasi mobile berbasis **React Native (Expo)** yang berfungsi untuk mengambil foto sekaligus menempelkan watermark informasi **tanggal & jam (real-time)**, **alamat & koordinat lokasi GPS**, serta **suhu & kondisi cuaca terkini** langsung ke dalam gambar sebelum disimpan ke galeri perangkat.

Aplikasi ini cocok digunakan untuk dokumentasi kegiatan lapangan, pelaporan pekerjaan, survei lokasi, maupun keperluan dokumentasi harian yang membutuhkan bukti waktu, tempat, dan kondisi cuaca secara otomatis.

### Fitur Utama
- **Kamera Depan & Belakang**: Mengambil foto menggunakan `expo-camera` (`CameraView`) dilengkapi tombol ganti kamera dan refresh info lokasi/cuaca.
- **Timestamp Real-Time (`id-ID`)**: Menampilkan hari, tanggal, bulan, tahun, jam, menit, dan detik yang diperbarui otomatis setiap detik.
- **Deteksi Lokasi & Koordinat GPS**: Mengambil koordinat latitude/longitude serta nama jalan/kecamatan/kota melalui reverse geocoding (`expo-location`).
- **Informasi Cuaca Real-Time Gratis**: Mengambil suhu (`°C`) dan kondisi cuaca dari [Open-Meteo API](https://open-meteo.com/) tanpa memerlukan API key, dengan label kondisi cuaca berbahasa Indonesia (*Cerah, Cerah Berawan, Berawan, Berkabut, Gerimis, Hujan, Salju, Badai Petir*).
- **Preview Watermark & Simpan ke Galeri**: Menggabungkan foto dan kartu watermark menjadi satu gambar `.jpg` utuh menggunakan `react-native-view-shot`, lalu menyimpannya ke galeri melalui `expo-media-library`.

### Teknologi & Library
- **Expo SDK 58** & **React Native** (TypeScript)
- `expo-camera` — akses kamera dan pengambilan foto
- `expo-location` — GPS dan reverse geocoding alamat
- `expo-media-library` — penyimpanan foto ke galeri perangkat
- `react-native-view-shot` — capture tampilan foto + overlay watermark menjadi file gambar
- `react-native-safe-area-context` — penyesuaian area aman layar perangkat
- **Open-Meteo API** — layanan data cuaca dan temperatur gratis

---

## 2. Screenshot Aplikasi

| 1. Tampilan Kamera Belakang | 2. Tampilan Kamera Depan | 3. Preview Pengambilan Foto |
| :---: | :---: | :---: |
| <img src="./screenshots/Tampilan-CameraTimestampApp-KameraBelakang.jpeg" alt="Tampilan Kamera Belakang" width="240" /> | <img src="./screenshots/Tampilan-KameraDepan.jpeg" alt="Tampilan Kamera Depan" width="240" /> | <img src="./screenshots/PengambilanFoto.jpeg" alt="Preview Pengambilan Foto" width="240" /> |

| 4. Berhasil Menyimpan ke Galeri | 5. Hasil Foto Ber-Watermark di Galeri |
| :---: | :---: |
| <img src="./screenshots/MengunduhFoto.jpeg" alt="Berhasil Menyimpan ke Galeri" width="240" /> | <img src="./screenshots/HasilFotoYangDiambil.jpeg" alt="Hasil Foto Ber-Watermark" width="240" /> |

---

## 3. Cara Menjalankan Program

### Prasyarat
- [Node.js](https://nodejs.org/) (disarankan versi LTS / v20+)
- Aplikasi **Expo Go** terpasang di HP Android/iOS (untuk menjalankan langsung di perangkat fisik)

### Langkah Menjalankan di Expo Go

1. **Clone repository**
   ```bash
   git clone https://github.com/<username-anda>/camera-timestamp-weather-location.git
   cd camera-timestamp-weather-location
   ```

2. **Install seluruh dependensi**
   ```bash
   npm install
   ```

3. **Jalankan server Expo**
   ```bash
   npx expo start
   ```

4. **Buka di HP**
   - Pastikan HP dan laptop/PC terhubung ke jaringan Wi-Fi yang sama (atau gunakan `npx expo start --tunnel`).
   - Buka aplikasi **Expo Go**, lalu scan QR code yang tampil di terminal.

### Cara Build Menjadi File `.apk` (Android)

#### Opsi A: Menggunakan EAS Build (Cloud — Direkomendasikan)
1. Install EAS CLI secara global (jika belum terpasang):
   ```bash
   npm install -g eas-cli
   ```
2. Login ke akun Expo:
   ```bash
   eas login
   ```
3. Build `.apk` menggunakan profil `preview`:
   ```bash
   eas build -p android --profile preview
   ```
4. Setelah selesai, unduh file `.apk` dari tautan yang diberikan EAS dan instal langsung di perangkat Android.

#### Opsi B: Build Lokal Android (Gradle)
*(Memerlukan JDK 17/21 dan Android SDK)*
```bash
npx expo prebuild --platform android
cd android
./gradlew assembleRelease
```
File `.apk` akan tersedia di `android/app/build/outputs/apk/release/app-release.apk`.

---

## 4. Instruksi Penggunaan Program

1. **Buka Aplikasi & Berikan Izin**
   - Saat pertama kali dibuka, tekan tombol **"Berikan Izin Kamera"** dan izinkan akses **Kamera** serta **Lokasi (GPS)** agar aplikasi dapat menampilkan tampilan kamera, alamat, dan cuaca.
2. **Periksa Informasi Timestamp, Lokasi & Cuaca**
   - Di bagian bawah layar kamera akan muncul kartu informasi berisi waktu saat ini, alamat & koordinat GPS, serta suhu dan kondisi cuaca.
   - Jika lokasi atau cuaca perlu diperbarui, tekan tombol **"Refresh Info"** di pojok kanan atas.
3. **Ganti Kamera (Opsional)**
   - Tekan tombol **"Ganti Kamera"** di pojok kiri atas untuk beralih antara kamera belakang (`back`) dan kamera depan (`front`).
4. **Ambil Foto**
   - Arahkan kamera ke objek lalu tekan tombol bulat putih (**Shutter**) di bagian bawah layar.
5. **Tinjau Hasil Foto (Preview)**
   - Aplikasi akan menampilkan hasil foto lengkap dengan watermark jam, lokasi, koordinat, dan cuaca.
   - Tekan **"Ulangi"** jika ingin memotret ulang.
   - Tekan **"Simpan ke Galeri"** untuk menyimpan foto ber-watermark ke galeri perangkat.
6. **Konfirmasi Tersimpan**
   - Jika berhasil, akan muncul notifikasi *"Foto beserta jam, lokasi, dan cuaca tersimpan ke galeri."* dan foto dapat langsung dilihat di aplikasi Galeri HP Anda.

---

## 5. Struktur Proyek

```text
camera-timestamp-weather-location/
├── assets/             # Ikon dan aset aplikasi
├── screenshots/        # Folder tempat menyimpan screenshot aplikasi untuk README
├── App.tsx             # Kode utama aplikasi
├── app.json            # Konfigurasi Expo, package Android, dan izin plugin
├── eas.json            # Konfigurasi EAS Build untuk menghasilkan .apk / .aab
├── index.ts            # Entry point aplikasi
├── package.json        # Dependensi dan script proyek
├── tsconfig.json       # Konfigurasi TypeScript
└── README.md           # Dokumentasi proyek
```
