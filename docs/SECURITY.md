# Panduan keamanan

Untuk mencegah penghapusan database atau scene tanpa izin serta penyalahgunaan filesystem host akibat prompt AI yang tidak tepat, Harmony MCP Server menerapkan kontrol keamanan yang ketat.

## 1. Sandbox path (`HARMONY_ALLOWED_ROOTS`)

Setiap operasi yang menggunakan path file (misalnya membuka project `.xstage`, mengimpor aset raster, atau menentukan output render) akan divalidasi:
- Path diubah ke bentuk absolut dan kanonis untuk mencegah traversal direktori seperti `../`.
- Path akhir harus berada di bawah salah satu root yang tercantum dalam `HARMONY_ALLOWED_ROOTS`.
- Akses ke direktori yang tidak diizinkan ditolak dengan error `PATH_NOT_ALLOWED`.

## 2. Perlindungan dari command injection

- Server **tidak pernah** menjalankan string perintah mentah melalui shell.
- Proses eksternal seperti `Controlcenter`, `HarmonyPremium`, dan `python` dijalankan dengan Node.js `execFile` atau `spawn`, menggunakan array argumen. Cara ini mencegah pemisahan argumen yang tidak diinginkan dan injeksi shell.

## 3. Operasi destruktif

Operasi berisiko seperti menghapus node graph, mengganti nama scene di database, atau membuat administrator:
- Dinonaktifkan secara default kecuali `HARMONY_ALLOW_DESTRUCTIVE` bernilai `true`.
- Memerlukan `confirm: true` dan teks konfirmasi yang persis: `"Я понимаю, что это действие изменит базу данных Harmony"`.

## 4. Mode simulasi (Dry-Run)

- Semua tool yang membuat atau mengubah entitas mendukung parameter simulasi `dryRun`.
- Nilai default dikendalikan oleh `HARMONY_DRY_RUN_DEFAULT`; demi keamanan, disarankan `true`.

## 5. Audit operasi

- Semua permintaan dari agent, parameter, dan hasil eksekusi dicatat sebagai JSONL terstruktur di folder `HARMONY_LOG_DIR`.
- Parameter password dan token rahasia disamarkan sebelum ditulis ke log.
