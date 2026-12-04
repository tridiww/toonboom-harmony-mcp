# Batasan versi dan kompatibilitas

Perhatikan batasan teknis berikut saat menyusun pipeline dengan MCP server ini:

## 1. Dukungan standar JavaScript pada Control Center

- Script engine Control Center menggunakan Qt Script dengan standar ECMAScript 5 (ES5).
- Hindari sintaks ES6+ seperti `const`, `let`, arrow function `() =>`, dan spread operator `...` pada Qt Script kustom. Sintaks tersebut akan menyebabkan error.
- Semua method `QtScriptBuilder` menghasilkan kode yang kompatibel dengan ES5.

## 2. Python API Harmony berjalan pada satu thread

- Python API Toon Boom Harmony harus dijalankan pada thread utama aplikasi.
- Python bridge menggunakan `harmony.thread_lock()` / `harmony.run_on_main()` jika tersedia. Jangan memakai thread paralel untuk mengubah graph node scene tanpa mekanisme sinkronisasi resmi Toon Boom.

## 3. Pelacak SQLite lokal

- Database SQLite untuk pelacak tugas adalah lapisan ringan untuk menyimpan metadata saat Toon Boom Producer tidak tersedia.
- Database ini **tidak disinkronkan** otomatis dengan database internal Harmony Server. Buat data tugas, frame, dan aset melalui pemanggilan tool `harmony.workflow` secara eksplisit.
