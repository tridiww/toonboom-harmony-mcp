# Contoh integrasi dan penggunaan

Berikut contoh konfigurasi untuk mengintegrasikan MCP server ke editor dan agent.

## 1. Konfigurasi Claude Desktop

Tambahkan konfigurasi berikut ke `claude_desktop_config.json` (di macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`; di Windows: `%APPDATA%\Claude\claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "toonboom-harmony": {
      "command": "node",
      "args": ["/Users/romanmolodyko/Documents/toon-boom-harmony-mcp/dist/index.js"],
      "env": {
        "HARMONY_DRY_RUN_DEFAULT": "true",
        "HARMONY_ALLOW_DESTRUCTIVE": "false",
        "HARMONY_ALLOWED_ROOTS": "/Users/romanmolodyko/Documents/toon-boom-harmony-mcp,/tmp"
      }
    }
  }
}
```

## 2. Konfigurasi Cursor IDE

Di pengaturan Cursor, buka **Features -> MCP**, lalu klik **+ Add New MCP Server**:
- **Name**: `toonboom-harmony`
- **Type**: `stdio`
- **Command**: `node /Users/romanmolodyko/Documents/toon-boom-harmony-mcp/dist/index.js`

## 3. Contoh alur: mengambil daftar scene dari Control Center

Urutan pemanggilan dan pertukaran data untuk permintaan `harmony.cc.list_scenes`:

1. Server membuat isi Qt Script:
   ```javascript
   var env = ControlCentre.environment("MyEnv");
   var job = ControlCentre.job(env, "MyJob");
   var sceneList = ControlCentre.scenes(job);
  // output hasil di dalam tag [RESULT]
   ```
2. Server mengirim perintah melalui TCP ke `localhost:1234`.
3. Server mem-parsing string `[RESULT]` dan mengembalikan daftar scene dalam format JSON.
