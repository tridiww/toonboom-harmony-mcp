# Rekonstruksi video menjadi scene Harmony yang dapat diedit

## Fitur yang tersedia saat ini

Mode `frame_by_frame_vector` yang berfungsi menjalankan alur berikut:

`MP4 → lossless PNG → temporal cleanup → palet bersama → deduplikasi → bentuk vektor tertutup → HarmonyReconstructionManifest → TVG Drawing Element → exposure`

Python core berjalan sebagai proses terpisah. OpenCV dan frame tidak dimuat ke Node.js. File besar disimpan di `RECONSTRUCTION_CACHE_ROOT`; MCP hanya mengembalikan status, metrik, dan path.

Manifest JSON yang selesai dibuat belum otomatis berarti scene siap digunakan. `realSceneCreated: true` hanya ditetapkan setelah Harmony Python DOM menyimpan dan membuka ulang scene, memverifikasi elemen TVG, drawing yang tidak kosong, palet, exposure, node READ/Composite/Display/Write, dan preview render yang nyata.

## Instalasi

Persyaratannya Node.js 20+, Python 3.9–3.12, dan FFmpeg. Jalur CPU dasar tidak memerlukan CUDA.

```bash
npm ci
npm run build
python3.9 -m venv .venv-reconstruction
.venv-reconstruction/bin/pip install -r services/reconstruction-core/requirements.lock
.venv-reconstruction/bin/pip install -e services/reconstruction-core --no-deps
```

Jalankan core dan MCP di terminal terpisah:

```bash
npm run reconstruction:core
npm start
```

Untuk core jarak jauh, atur `RECONSTRUCTION_CORE_URL` pada MCP. `videoPath` dan `manifestPath` harus mengarah ke shared storage terkontrol yang sama di kedua mesin. Pengiriman frame berukuran besar melalui MCP memang tidak disediakan.

Pemeriksaan core:

```bash
curl http://127.0.0.1:8765/health
```

## Contoh MCP

Mulai dengan dry-run penuh yang aman. Proses ini benar-benar mendekode video dan membuat manifest valid, tetapi tidak mengubah Harmony:

```json
{
  "name": "harmony.reconstruct.video_to_editable_scene",
  "arguments": {
    "videoPath": "/allowed/input/shot.mp4",
    "mode": "frame_by_frame_vector",
    "maxColors": 12,
    "maxPointsPerShape": 120,
    "dedupThreshold": 0.035,
    "cleanupProfile": "production_cleanup",
    "dryRun": true
  }
}
```

Untuk menerapkan hasil sungguhan, siapkan file `.xstage` uji dan direktori output baru yang terpisah. Scene sumber tidak akan diubah:

```json
{
  "name": "harmony.reconstruct.video_to_editable_scene",
  "arguments": {
    "videoPath": "/allowed/input/shot.mp4",
    "targetProjectPath": "/allowed/base/empty_scene.xstage",
    "outputProjectPath": "/allowed/output/shot_v001/shot_v001.xstage",
    "mode": "frame_by_frame_vector",
    "dryRun": false,
    "confirm": true,
    "confirmationText": "Я понимаю, что это действие изменит базу данных Harmony"
  }
}
```

Direktori output harus belum ada atau kosong. Compiler menyalin `.xstage`, `elements`, `palette-library`, dan `audio`, lalu hanya bekerja pada salinannya.

## Verifikasi pada mesin dengan Harmony

```bash
export HARMONY_PYTHON_PACKAGES="/path/to/Harmony/python-packages"
export HARMONY_INTEGRATION_SCENE="/allowed/test-copy/scene.xstage"
export HARMONY_INTEGRATION_MANIFEST="/allowed/cache/job/manifest.json"
export HARMONY_INTEGRATION_OUTPUT="/allowed/output/integration/scene.xstage"
npm run reconstruction:core
```

Di terminal lain dengan environment variable yang sama:

```bash
npm run test:harmony-integration
# atau jalankan harness yang sama melalui pytest:
npm run test:python -- -m integration
```

Harness terlebih dahulu mengambil capability matrix melalui `detect`, lalu menerapkan manifest ke salinan yang aman, membuka ulang scene, dan memeriksa drawing native, palet, exposure, serta koneksi node. Setelah itu, `HarmonyRenderHandler` yang terdokumentasi membuat 1–3 PNG melalui callback rendered Cel; reconstruction core memeriksa signature, dimensi, dan metrik perbedaan dasar. Integration pytest akan dilewati jika environment variable belum diatur. Ini bukan keberhasilan simulasi: tanpa Harmony berlisensi yang terpasang, TVG native tidak dianggap terverifikasi.

Kapabilitas minimum yang diperlukan dari versi terpasang: `session`, `open_project`, `close_project`, `DrawingAccess`, `BezierPath`, `DrawingVectorColour`, dan `project.create_render_handler`. Versi produk, path aplikasi, versi Python, dan ketersediaan setiap API dicantumkan dalam JSON hasil. `ExportOGLFramesSettings` tidak digunakan oleh harness eksternal karena dokumentasi resmi membatasi OGL export ke proses Python internal Harmony.

## Keamanan

- Semua path MCP diperiksa terhadap `HARMONY_ALLOWED_ROOTS`, batas direktori, dan target nyata symbolic link.
- Video sumber tidak boleh dijadikan project output.
- Core menjalankan FFmpeg hanya dengan array argumen. Path binary berasal dari environment service, bukan dari permintaan MCP.
- Manifest divalidasi dengan Pydantic dan Zod. Harmony bridge hanya menerima command tetap dan data bertipe; Python atau QtScript arbitrer tidak diizinkan.
- Penerapan nyata memerlukan `HARMONY_ALLOW_DESTRUCTIVE=true` secara global dan frasa konfirmasi yang persis.
- Di macOS, Gatekeeper memeriksa Harmony Python packages sebelum dimuat. Bundle dengan signature tidak valid atau dari pihak lain ditolak tanpa menjalankan executable.

## Batasan

- Hanya `frame_by_frame_vector` yang dijamin untuk video 2D sederhana dengan warna rata dan kontur yang jelas.
- Area warna dibuat sebagai bentuk tertutup di Colour Art. Garis tengah Line Art belum direkonstruksi.
- Lubang di dalam bentuk kompleks dan latar transparan hanya didukung secara terbatas.
- `clean_frame_by_frame`, `hybrid`, dan `clean_rig` sengaja mengembalikan `UNSUPPORTED_BY_VERSION` sampai jalur dasar diverifikasi pada Harmony nyata.
- Preview render dan perbandingan dasar tersedia, tetapi baru dianggap bukti setelah dijalankan pada Harmony berlisensi.

## Pemecahan masalah

- `FFmpeg не найден` (FFmpeg tidak ditemukan): pasang `ffmpeg`, lalu atur `FFMPEG_PATH`/`FFPROBE_PATH` di environment Python core.
- `RECONSTRUCTION_CORE_UNAVAILABLE`: jalankan `npm run reconstruction:core` dan periksa `RECONSTRUCTION_CORE_URL`.
- `PYTHON_API_UNAVAILABLE`: atur `HARMONY_PYTHON_PACKAGES` ke lokasi paket dari instalasi Harmony.
- Error lisensi Harmony: perbaiki lisensi. Sistem tidak akan beralih ke mock atau menyatakan scene siap.
- GPU tidak tersedia: ini normal untuk jalur CPU saat ini. `/health` akan menampilkan `cudaDeviceCount: 0`.
