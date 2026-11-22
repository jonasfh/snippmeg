# Testing & QA (`snippmeg`)

## Python & Contract Tests
Run linting and unit/contract tests from the repository root:

```bash
ruff check .
ruff format --check .
pytest
```

## Contract & Crypto Verification
- All Yale BLE packet framing, checksums, and `AES-128-CCM` encryption/decryption must have deterministic test vectors in `tests/`.
- All `ntfy.sh` E2EE (`AES-256-CTR + HMAC-SHA256`) payloads and replay-protection checks must be tested across both Python and JS/app implementations.
- BLE-config JSON schemas must be validated by contract tests in `tests/` whenever `firmware/` or `app/` changes the provisioning payload.
