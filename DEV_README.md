# Developer Guide (`snippmeg`)

## Prerequisites
- Python 3.11+
- `ruff` and `pytest` for host-side testing and linting
- `mpremote` and `esptool` for flashing and deploying MicroPython to ESP32-S3 / ESP32

## Local Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

## Running Tests & Linting

```bash
ruff check .
ruff format --check .
pytest
```

## ESP32 Hardware Notes
- **Recommended board:** ESP32-S3 (e.g., Waveshare ESP32-S3-Zero / SuperMini / DevKit with PSRAM) powered via USB-C 5 V in a wall outlet near the lock.
- Flash MicroPython firmware using `esptool` and sync `firmware/src/` using `mpremote`.
