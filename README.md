<p align="center">
  <img src="docs/images/harmony_mcp_interface.png" alt="Toon Boom Harmony MCP Server" width="900"/>
</p>

# Toon Boom Harmony MCP Server

Server MCP (Model Context Protocol) untuk mengotomatisasi Toon Boom Harmony dan Harmony Server dalam alur kerja produksi.

## Arsitektur dan alur kerja

<p align="center">
  <img src="docs/images/harmony_mcp_workflow_ui.png" alt="Toon Boom Harmony MCP Server Workflow" width="900"/>
</p>

Server ini menjadi jembatan yang memungkinkan asisten AI seperti Claude dan Cursor berinteraksi langsung dengan fitur otomasi Toon Boom Harmony:
- **Integrasi Control Center (Telnet/Batch)**: mengelola infrastruktur server untuk scene dan project.
- **Harmony Python API**: memanipulasi node, timeline, dan parameter scene.
- **Database SQLite**: melacak tugas dan pipeline secara lokal, terpisah dari server.

## Fitur utama

- **Integrasi Control Center (Telnet dan Batch)**: membuat environment, project (job), dan scene; mengelola versi dan penguncian scene; serta mengimpor dan mengekspor paket arsip.
- **Integrasi Harmony Python API**: mengelola graph node lokal, menghubungkan port, mengubah nilai atribut, membuat keyframe, dan menyimpan scene.
- **Pengelolaan render**: memasukkan scene ke antrean Harmony Server, menjalankan render lokal, serta vektorisasi gambar di latar belakang.
- **Pelacak produksi lokal (SQLite)**: mencatat status project, episode, sequence, frame, tugas, aset, dan catatan tanpa memerlukan Toon Boom Producer.
- **Keamanan berlapis**: membatasi path dengan `HARMONY_ALLOWED_ROOTS`, menggunakan dry-run secara default, dan meminta token konfirmasi untuk operasi berisiko.
- **Scene Intelligence dan AI Director**: menganalisis beat dramatik dan menyusun beberapa opsi staging.
- **Voice & Performance**: menganalisis WAV secara lokal, termasuk jeda, energi, dan pitch, lalu menyusun opsi pandangan, gestur, ekspresi, napas, dan reaksi. Hasilnya berupa rencana akting, bukan animasi native siap pakai.

## Otomasi pipeline produksi

<p align="center">
  <img src="docs/images/harmony_mcp_production_ui.png" alt="Toon Boom Harmony MCP Server Production Pipeline" width="900"/>
</p>

## Mulai cepat

### 1. Pasang dependensi dan build
```bash
npm ci
npm run build
python3.9 -m venv .venv-reconstruction
.venv-reconstruction/bin/pip install -r services/reconstruction-core/requirements.lock
.venv-reconstruction/bin/pip install -e services/reconstruction-core --no-deps
```

### 2. Jalankan test
```bash
npm test
npm run test:python
```

### 3. Jalankan MCP Server
```bash
npm run start
```

Untuk rekonstruksi video, jalankan CPU core terpisah terlebih dahulu:

```bash
npm run reconstruction:core
```

Demo yang dapat diverifikasi tanpa Harmony:

```bash
npm run demo:reconstruction
npm run demo:ai_studio_iter1
npm run demo:ai_studio_iter2
npm run demo:factory:phase1
```

Demo membuat file MP4, mengekstrak frame, menyusun drawing vektor unik, palet, exposure, dan manifest valid. Jika Harmony tidak terpasang, hasilnya ditandai secara eksplisit dengan `harmonyApplied: false`.

Demo Iteration 2 membuat WAV uji, mengukur energi dan pitch audio, menyusun tiga opsi akting, lalu menyimpan laporan HTML mandiri di `output/ai_studio/iteration2_demo_report.html`.

## Menjalankan bridge Control Center MCP

Untuk menggunakan mode Harmony Server, jalankan script server Control Center pada mesin host:

**Linux / macOS**:
```bash
export TOONBOOM_REMOTE_SCRIPT=1234
Controlcenter -script -tcpPort 1234
```

**Windows**:
```bat
SET TOONBOOM_REMOTE_SCRIPT=1234
Controlcenter.exe -script -tcpPort 1234
```

Atur parameter koneksi di file `.env`:
```env
HARMONY_CC_HOST=127.0.0.1
HARMONY_CC_PORT=1234
HARMONY_CC_USER=usabatch
HARMONY_DRY_RUN_DEFAULT=true
HARMONY_ALLOW_DESTRUCTIVE=false
```

> [!WARNING]
> **Jangan menghapus atau mengganti nama pengguna `usabatch`.** Akun sistem ini digunakan layanan internal Harmony untuk tugas batch render dan vektorisasi.

## Dokumentasi utama (Bahasa Indonesia)

Panduan utama tersedia di folder [docs](docs/):
- [Basis pengetahuan kursus rigging (13 pelajaran; belum diterjemahkan)](playlist_knowledge_base.md)
- [Workflow playlist untuk agent (belum diterjemahkan)](docs/PLAYLIST_WORKFLOWS.md)
- [Instalasi](docs/INSTALL.md)
- [Konfigurasi](docs/CONFIGURATION.md)
- [Keamanan](docs/SECURITY.md)
- [Referensi tool](docs/TOOLS.md)
- [Contoh integrasi (Claude/Cursor/Codex)](docs/EXAMPLES.md)
- [Pemecahan masalah](docs/TROUBLESHOOTING.md)
- [Batasan versi dan kompatibilitas](docs/LIMITATIONS.md)
- [Rekonstruksi video menjadi scene yang dapat diedit](docs/VIDEO_RECONSTRUCTION.md)

### Moho AI Factory — materi komersial tambahan (belum diterjemahkan)

- [ROADMAP.md](ROADMAP.md) — status sprint 1–8 dan strategi
- [MOHO_FACTORY_v2.md](docs/MOHO_FACTORY_v2.md) — spesifikasi teknis factory
- [MOHO_ACTING_INTEGRATION.md](docs/MOHO_ACTING_INTEGRATION.md) — bridge akting Sprint 8 (lip-sync, gestur, napas, squash/stretch)
- [HONEST_REPLACEMENT_STATUS.md](docs/HONEST_REPLACEMENT_STATUS.md) — analisis batas otomasi pekerjaan (60–77% setelah koreksi Sprint 8)
- [SALES_OFFER.md](docs/SALES_OFFER.md) — penawaran komersial (Starter / Studio / Pro)
- [MONETIZATION.md](docs/MONETIZATION.md) — tingkat harga, unit economics, dan go-to-market
- [COMPETITIVE_ANALYSIS.md](docs/COMPETITIVE_ANALYSIS.md) — perbandingan dengan Cavalry / Character Animator / TB Producer / Plask
- [CASE_STUDY.md](docs/CASE_STUDY.md) — baseline sintetis dan rencana studi kasus nyata
- [COMMERCIAL_DEMO.md](docs/COMMERCIAL_DEMO.md) — skenario demo komersial
- [CLIENT_ONBOARDING.md](docs/CLIENT_ONBOARDING.md) — panduan onboarding studio klien
- [PILOT_INTERVIEW_GUIDE.md](docs/PILOT_INTERVIEW_GUIDE.md) — panduan wawancara untuk tiga pilot pertama
- [QUICKSTART.md](docs/QUICKSTART.md) — membuat shot Hello World dalam 30 menit
