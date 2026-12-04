# Menyiapkan otomasi Harmony Server

Untuk mengaktifkan seluruh fitur jaringan Harmony Server, konfigurasikan server agar menerima permintaan script jarak jauh.

## 1. Menjalankan script server

Jalankan Control Center sebagai script server TCP pada host database:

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

## 2. Membuka port di firewall

Pastikan port `1234` terbuka di jaringan lokal agar MCP server dapat mengirim perintah Telnet ke Control Center.
- Port default untuk pengelolaan database adalah `5678`.
- Port komunikasi klien adalah `5680`.
- Batasi akses ke port tersebut hanya dari jaringan studio yang tepercaya.

## 3. Pengguna `usabatch`

> [!WARNING]
> Pengguna `usabatch` adalah akun administratif layanan bawaan Toon Boom yang diperlukan untuk tugas vektorisasi dan render di latar belakang.
> - **Jangan menghapus atau mengganti nama `usabatch`**, karena antrean batch render dapat berhenti berfungsi.
