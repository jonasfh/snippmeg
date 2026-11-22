# snippmeg

**Serverløs Wi-Fi-styring av Yale Doorman med ESP32 (MicroPython), `ntfy.sh` E2EE og BLE-provisjonering.**

`snippmeg` er et privat, serverløst alternativ utsprunget av erfaringene med [`snippen-doorman-service`](https://github.com/jonasfh/snippen-doorman-service). Målet er enkel, direkte og sikker styring av Yale Doorman over Wi-Fi (umiddelbar opplåsing/låsing, midlertidige PIN-koder og status) uten at brukeren trenger å drifte egen server eller Home Assistant.

---

## Arkitektur og hovedprinsipper

1. **Veggboks i stikkontakt (USB-C 5 V):**
   - ESP32 plasseres i en liten boks i stikkontakt innenfor BLE-rekkevidde (5–10 m) av døren.
   - Alltid-på Wi-Fi gir **umiddelbar opplåsing (< 1–2 sek)**, null inngrep i låsens batterikrets, og støtte for flere dører i nærheten.
   - **Anbefalt mikrokontroller:** **ESP32-S3** (f.eks. Waveshare ESP32-S3-Zero / SuperMini / DevKit med PSRAM) eller ESP32-WROOM-32 for rikelig RAM når BLE (`aioble`) og TLS SSE kjører samtidig under MicroPython.
2. **Ingen egen server – `ntfy.sh` som ren E2EE-proxy:**
   - All kommunikasjon mellom bruker-app og ESP32 går via et tilfeldig, hemmelig topic på `ntfy.sh` (stateless HTTPS `POST` + `SSE`/`WebSocket`).
   - Meldinger er **ende-til-ende-kryptert (AES-256-CTR + HMAC-SHA256)** med en delt 256-bit hemmelighet utvekslet over BLE ved oppsett. `ntfy.sh` ser kun uleselig ciphertext.
   - **Teknologi-agnostisk:** Standard HTTPS/JSON fungerer identisk fra Android, iOS, desktop og ESP32.
3. **MicroPython-firmware:**
   - Rask iterasjon uten kompilering (`mpremote`), gjenbruk av velprøvde mønstre fra `snippen-sms-service` (`ble_config`, `wifi`, `ota`), og ren-Python `AES-128-CCM` for Yale BLE.
4. **Forenklet ekstraksjon av Offline Key:**
   - Brukeren setter opp låsen i Yale Home-appen som vanlig.
   - **Fase 1:** Frittstående Python CLI (`tools/key-extractor`) med `yalexs` + 2FA → QR-kode (uten Docker eller Home Assistant).
   - **Senere fase:** Bygges direkte inn i mobilappen.

```mermaid
sequenceDiagram
    participant App as Bruker-app (Telefon / PWA)
    participant Relay as ntfy.sh (Stateless Proxy)
    participant ESP as ESP32 Veggboks (MicroPython)
    participant Lock as Yale Doorman (BLE)

    Note over App,ESP: Oppsett (én gang via BLE NUS): Wi-Fi, Yale Offline Key, ntfy-topic og E2EE-nøkkel
    App->>Relay: HTTPS POST (AES-256-CTR + HMAC-SHA256)<br/>{cmd: "unlock" | "pin_add" | "status", seq}
    Relay-->>ESP: SSE Push (< 1 sek)
    ESP->>ESP: Verifiser HMAC, dekrypter & sjekk seq
    ESP->>Lock: BLE AES-128-CCM (Unlock / KeyCode_Set)
    ESP->>Relay: HTTPS POST kryptert kvittering + batteristatus
    Relay-->>App: Push-varsel / statusoppdatering
```

---

## Repo-struktur (Monorepo)

```text
snippmeg/
├── .agents/                        # Agent-instruksjoner og submoduler
│   ├── common-agent-instructions/  # Felles arbeidsflyt og kvalitetskrav
│   ├── python-agent-instructions/  # Python/ruff/pytest retningslinjer
│   ├── ARCHITECTURE.md             # Systemarkitektur og sikkerhetsgrenser
│   └── TESTING.md                  # Teststrategi på tvers av komponenter
├── .github/workflows/              # CI-pipelines
├── docs/                           # Protokollspesifikasjoner og maskinvarenotater
├── firmware/                       # ESP32 MicroPython-firmware
│   ├── src/
│   └── tests/
├── app/                            # Teknologi-agnostisk bruker-app
│   ├── web-pwa/                    # Fase 1: Web Bluetooth PWA
│   └── mobile/                     # Fase 2: Cross-platform mobilapp (iOS & Android)
├── tools/
│   └── key-extractor/              # Python CLI (yalexs + 2FA -> QR-kode)
├── tests/                          # Kontraktstester (BLE-skjema, E2EE, Yale CCM)
├── scripts/                        # Hjelpeskript for formatering og PR-validering
├── AGENTS.md                       # Inngangspunkt for AI-agenter
├── DEV_README.md                   # Utviklingsoppsett og flashing
└── CHANGELOG.md
```

---

## Veikart (GitHub Issues)

Fremdriften spores via [GitHub Issues](https://github.com/jonasfh/snippmeg/issues):

1. **Protokollkontrakt (`docs`):** Spesifisere E2EE-meldingsformat (`ntfy.sh`) og BLE-config GATT-kontrakt (Nordic UART Service).
2. **Key Extractor (`tools/key-extractor`):** Frittstående Python CLI med `yalexs` + 2FA som genererer QR-kode / JSON uten Home Assistant.
3. **Yale BLE-klient (`firmware`):** MicroPython `aioble`-klient med AES-128-CCM sesjonshåndtrykk, `lock`/`unlock` og PIN-kommandoer.
4. **Wi-Fi, BLE-config & `ntfy.sh` SSE (`firmware`):** Provisjonering over BLE, lokal lagring og vedvarende E2EE-lytting på `ntfy.sh`.
5. **Bruker-app PWA (`app/web-pwa`):** Web Bluetooth PWA for BLE-config, QR-import og fjernstyring over `ntfy.sh`.
6. **Mobilapp (`app/mobile`):** Cross-platform app (iOS/Android) med innebygd Yale key-ekstraksjon.
7. **Maskinvare & Veggboks (`docs`):** Testing av ESP32-S3 i stikkontakt-kabinett mot fysisk Yale Doorman.

---

## Lisens
Lisensiert under [GPL-3.0](LICENSE).
