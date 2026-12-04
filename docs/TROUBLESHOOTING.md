# Pemecahan masalah (Troubleshooting)

Panduan untuk mendiagnosis dan mengatasi error umum pada server otomasi Harmony.

## 1. Gagal terhubung ke Control Center (`CONTROL_CENTER_UNREACHABLE`)

- **Penyebab**: Control Center script server belum berjalan pada host database atau koneksinya diblokir.
- **Solusi**:
  1. Pastikan server berjalan menggunakan perintah dari `harmony.cc.start_script_server_command`.
  2. Periksa nilai `HARMONY_CC_HOST` dan `HARMONY_CC_PORT` di file `.env`.
  3. Periksa firewall dan pastikan port `1234` menerima koneksi TCP masuk.

## 2. Library Python tidak dapat diimpor (`PYTHON_API_UNAVAILABLE`)

- **Penyebab**: Modul `ToonBoom.harmony` tidak ditemukan di jalur import Python.
- **Solusi**:
  1. Periksa `HARMONY_PYTHON_PACKAGES` di `.env`. Path harus mengarah ke folder dalam instalasi Harmony yang berisi paket `ToonBoom/harmony`.
  2. Jalankan `harmony.detect_installation` untuk melihat path yang terdeteksi otomatis.
  3. Jika memakai virtual environment Python, tentukan path interpreter melalui `PYTHON_BIN` (misalnya `PYTHON_BIN=/usr/local/bin/python3`).

## 3. Path ditolak oleh kontrol keamanan (`PATH_NOT_ALLOWED`)

- **Penyebab**: File atau direktori tujuan berada di luar root yang diizinkan.
- **Solusi**:
  1. Tambahkan direktori yang diperlukan, dipisahkan dengan koma, ke `HARMONY_ALLOWED_ROOTS` di `.env`.
  2. Pastikan path yang dikirim berbentuk absolut.

## 4. Eksekusi melewati batas waktu (`SCRIPT_TIMEOUT`)

- **Penyebab**: Eksekusi script melebihi nilai `HARMONY_SCRIPT_TIMEOUT_MS`.
- **Solusi**:
  1. Tingkatkan timeout di `.env` (misalnya `HARMONY_SCRIPT_TIMEOUT_MS=30000` untuk 30 detik).
  2. Periksa kestabilan koneksi jaringan lokal ke server database.
