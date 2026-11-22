# Architecture (`snippmeg`)

## System Boundaries
`snippmeg` consists of three decoupled components communicating via versioned, open contracts:

1. **Key Extractor (`tools/key-extractor/`)**:
   - One-time setup tool authenticating with Yale Home Cloud (`yalexs`) to retrieve `mac`, `offline_key` (128-bit hex), and `key_slot`.
   - Outputs QR code / JSON for import into the user app.

2. **User App (`app/web-pwa/` and `app/mobile/`)**:
   - **BLE Provisioning**: Connects to the ESP32 over Nordic UART Service (`6e400001-b5a3-f393-e0a9-e50e24dcca9e`) to send Wi-Fi credentials, Yale offline key/slot/MAC, `ntfy.sh` topic, and a 256-bit `shared_secret`.
   - **Remote Control**: Sends E2EE-encrypted JSON commands (`AES-256-CTR + HMAC-SHA256`) to `https://ntfy.sh/<topic>` and listens for encrypted responses.

3. **ESP32 Wall Bridge (`firmware/`)**:
   - Runs **MicroPython** on a wall-powered ESP32 (ESP32-S3 recommended for ample RAM with PSRAM).
   - Maintains a persistent TLS SSE connection to `https://ntfy.sh/<topic>/sse`.
   - Verifies HMAC, decrypts commands, checks monotonic sequence numbers (replay protection), and executes Yale Doorman BLE operations (`AES-128-CCM`) via `aioble`.

## Security Invariants
- `ntfy.sh` acts strictly as an untrusted, stateless relay; all payloads are encrypted end-to-end.
- No credentials or keys may be hardcoded or committed to git.
- Firmware protocol and crypto modules must remain pure Python (or cleanly abstracted from `machine`/`aioble`) so they can be verified in `pytest` on the host.
