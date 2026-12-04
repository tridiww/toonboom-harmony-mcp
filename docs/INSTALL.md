# Panduan instalasi

Ikuti langkah berikut untuk membangun dan menjalankan Harmony MCP Server.

## Persyaratan sistem

1. **Node.js**: versi 18.0.0 atau lebih baru.
2. **TypeScript**: tersedia secara global atau sebagai devDependency project.
3. **Python 3.9+**: untuk menggunakan Python API Harmony, baik dari dalam maupun luar aplikasi.
4. **SQLite3**: paket sistem untuk database pelacak lokal.
5. **Toon Boom Harmony Premium**: versi 22 atau 24, terpasang pada mesin host.

## Penyiapan awal

1. Letakkan source code di direktori kerja yang diinginkan (misalnya, `toonboom-harmony-mcp`).
2. Pasang paket npm:
   ```bash
   npm install
   ```

## Build project

Kompilasi file TypeScript menjadi JavaScript di folder `dist/`:
```bash
npm run build
```

## Menjalankan test

Jalankan unit test untuk memeriksa keamanan dan pembuatan Qt Script:
```bash
npm test
```

## Menjalankan MCP Server

Jalankan server secara manual melalui standard input/output (stdio):
```bash
npm run start
```
Server membaca pesan JSON-RPC 2.0 dari stdin dan menulis respons ke stdout.
