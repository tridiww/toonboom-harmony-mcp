# Referensi tool yang tersedia

Toon Boom Harmony MCP Server mendaftarkan tool otomasi yang dikelompokkan berdasarkan namespace.

## Rekonstruksi video (`harmony.reconstruct.*`)

- `harmony.reconstruct.health`: status Python core, FFmpeg, OpenCV, CPU/GPU, dan daftar mode yang benar-benar didukung.
- `harmony.reconstruct.analyze_video`: mendekode dan menganalisis video tanpa mengubah Harmony.
- `harmony.reconstruct.video_to_editable_scene`: alur utama MP4 → drawing → palet → exposure → Harmony. Default-nya `dryRun: true`.
- `harmony.reconstruct.get_job`: membaca status tersimpan dan path artefak job.
- `harmony.reconstruct.cancel_job`: membatalkan job yang belum selesai.
- `harmony.reconstruct.apply_manifest`: menerapkan manifest valid ke salinan `.xstage` secara terpisah.

Saat ini hanya `frame_by_frame_vector` yang dianggap berfungsi. Manifest yang belum terbukti diterapkan di Harmony tidak disebut sebagai scene yang dapat diedit. Lihat [VIDEO_RECONSTRUCTION.md](VIDEO_RECONSTRUCTION.md) untuk panduan lengkap.

## 1. Administrasi sistem (`harmony.*`)

- `harmony.health_check`: memeriksa path dan ketersediaan dependensi.
- `harmony.detect_installation`: menampilkan path instalasi binary dan paket Python.
- `harmony.get_capabilities`: memeriksa antarmuka otomasi yang tersedia.
- `harmony.get_config`: membaca konfigurasi aktif tanpa password.
- `harmony.validate_environment`: memeriksa direktori dan izin tulis.
- `harmony.read_logs`: membaca log operasi server.

## 2. Pengelolaan database Control Center (`harmony.cc.*`)

- `harmony.cc.start_script_server_command`: mendapatkan perintah CLI untuk menjalankan script server.
- `harmony.cc.ping`: memeriksa koneksi ke database.
- `harmony.cc.run_qtscript`: menjalankan Qt Script mentah jika diizinkan.
- `harmony.cc.list_users` / `create_user`: melihat dan membuat pengguna database.
- `harmony.cc.list_environments` / `create_environment`: mengelola environment.
- `harmony.cc.list_jobs` / `create_job`: mengelola project (job).
- `harmony.cc.list_scenes` / `create_scene` / `rename_scene`: mengelola scene.
- `harmony.cc.list_versions`: melihat versi scene.
- `harmony.cc.list_locked_scenes`: melihat scene yang sedang dikunci pengguna.
- `harmony.cc.import_scene_package` / `export_scene_package`: memindahkan paket arsip scene (.zip/pkg).

## 3. Perubahan scene lokal (`harmony.scene.*`)

- `harmony.scene.open_project`: membuka file `.xstage`.
- `harmony.scene.inspect`: membaca resolusi, frame rate, dan durasi.
- `harmony.scene.list_nodes` / `search_nodes` / `get_node`: melihat struktur graph node dan atributnya.
- `harmony.scene.create_node` / `delete_node`: menambah dan menghapus node graph.
- `harmony.scene.connect_nodes` / `disconnect_nodes`: menghubungkan port input dan output node.
- `harmony.scene.get_attribute` / `set_attribute` / `set_keyframe`: membaca atau mengubah nilai dan membuat keyframe.
- `harmony.scene.list_palettes`: mendapatkan daftar palet.
- `harmony.scene.import_asset`: mengimpor aset audio dan grafis ke scene.
- `harmony.scene.save`: menyimpan perubahan ke file project.
- `harmony.scene.export_preview`: merender frame preview komposisi.

## 4. Antrean render dan vektorisasi (`harmony.render.*` / `harmony.vectorize.*`)

- `harmony.render.queue_scene` / `list_queue` / `cancel_job`: mengelola antrean render jaringan Harmony Server.
- `harmony.render.render_local`: menjalankan render lokal melalui CLI `HarmonyPremium`.
- `harmony.render.collect_outputs`: mendapatkan path frame hasil render.
- `harmony.vectorize.queue_drawings` / `list_queue`: mengelola antrean vektorisasi raster di latar belakang.

## 5. Pustaka aset (`harmony.assets.*`)

- `harmony.assets.list_templates` / `import_template` / `export_template`: mengelola template elemen (.tpl).
- `harmony.assets.list_palettes` / `backup_palette` / `import_palette`: mengelola dan mencadangkan file palet (.plt).
- `harmony.assets.collect_scene_assets`: mengumpulkan drawing, audio, dan palet dari folder project.

## 6. Pelacak produksi lokal (`harmony.workflow.*`)

- `harmony.workflow.create_production` / `create_episode` / `create_sequence` / `create_shot`: membuat hierarki tugas di SQLite.
- `harmony.workflow.assign_status`: mengubah status frame dan tugas.
- `harmony.workflow.get_status_report` / `generate_production_report`: membuat laporan status produksi.
