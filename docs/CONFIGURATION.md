# Panduan konfigurasi

Konfigurasi Harmony MCP Server dilakukan melalui environment variable atau file `.env` di root project.

## Referensi environment variable

| Environment variable | Deskripsi | Nilai default |
|---|---|---|
| `HARMONY_INSTALL` | Root instalasi Toon Boom Harmony. | Dideteksi otomatis berdasarkan OS. |
| `HARMONY_CC_BIN` | Path lengkap ke executable Control Center. | Dideteksi otomatis di direktori bin internal. |
| `HARMONY_BIN` | Path lengkap ke executable HarmonyPremium. | Dideteksi otomatis di direktori bin internal. |
| `HARMONY_PYTHON_PACKAGES` | Path ke direktori `python-packages` Harmony. | Dideteksi otomatis di direktori lib internal. |
| `HARMONY_CC_HOST` | Host Control Center script server. | `127.0.0.1` |
| `HARMONY_CC_PORT` | Port TCP Control Center script server. | `1234` |
| `HARMONY_CC_USER` | Nama pengguna database untuk script. | `usabatch` |
| `HARMONY_SCRIPT_TIMEOUT_MS`| Batas waktu untuk subprocess dan Telnet. | `10000` (10 detik) |
| `HARMONY_DRY_RUN_DEFAULT` | Mengaktifkan dry-run secara default. | `true` (disarankan demi keamanan) |
| `HARMONY_ALLOW_DESTRUCTIVE` | Mengizinkan operasi berisiko/destruktif. | `false` |
| `HARMONY_ALLOW_RAW_SCRIPTS` | Mengizinkan eksekusi Qt Script mentah. | `false` |
| `HARMONY_ALLOWED_ROOTS` | Direktori yang diizinkan untuk operasi file. | Direktori project, `/tmp` |
| `HARMONY_LOG_DIR` | Direktori untuk log terstruktur. | `./logs` |

## Provider Moho Production v3

Untuk menjalankan production, pilih provider dan batas generasi secara eksplisit:

| Environment variable | Nilai yang diizinkan | Fungsi |
|---|---|---|
| `MOHO_PLANNER_PROVIDER` | `openrouter`, `anthropic` | Perencanaan rig dan animasi. |
| `MOHO_ARTWORK_PROVIDER` | `openrouter`, `openai` | Analisis dan rekonstruksi artwork flat. |
| `MOHO_MAX_IMAGE_CALLS_PER_SHOT` | Bilangan bulat positif, misalnya `24` | Batas maksimum generasi gambar per shot. |

Jika memilih `openrouter`, siapkan `OPENROUTER_API_KEY`. Model perencanaan dan
analisis harus menggunakan akhiran `:free`. Atur model gambar melalui
`MOHO_OPENROUTER_IMAGE_MODEL`: model gratis dapat digunakan langsung, sedangkan
model berbayar hanya diizinkan jika `MOHO_ALLOW_PAID_OPENROUTER_IMAGE=true`.
Batas `MOHO_MAX_IMAGE_CALLS_PER_SHOT` tetap membatasi jumlah generasi.

Jika memilih `openai` untuk artwork, siapkan `OPENAI_API_KEY`. Ini satu-satunya
mode yang mengizinkan generasi gambar berbayar di Production v3. Model diatur
melalui `MOHO_OPENAI_VISION_MODEL` dan `MOHO_OPENAI_IMAGE_MODEL`.

Jika memilih `anthropic` untuk perencanaan, siapkan `ANTHROPIC_API_KEY`; model
diatur melalui `MOHO_CLAUDE_MODEL`. Server memvalidasi pilihan, key, dan batas
sebelum permintaan jaringan pertama. Server tidak otomatis beralih ke provider lain.

## Deteksi path otomatis (Path Auto-Detection)

Saat dijalankan, server memindai direktori standar sistem operasi:
- **macOS**: mencari direktori di `/Applications/Toon Boom Harmony * Premium/` dan menemukan folder binary di dalam struktur `.app`.
- **Windows**: memindai `C:\Program Files\Toon Boom Animation\Toon Boom Harmony * Premium` dan mencari binary di `win64/bin`.
- **Linux**: mencari executable di `/usr/local/ToonBoomAnimation/harmony_*`.

Jika studio menggunakan path khusus, atur `HARMONY_INSTALL` atau path spesifik ke binary di `.env` untuk mengganti hasil deteksi otomatis.
