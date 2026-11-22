# AGENTS.md

## Purpose
Guide AI agents working in `snippmeg`. Keep this root file as a concise router; load detailed procedures from `.agents/` sub-guidelines on demand.

## Always-On Rules
- **Monorepo Boundaries**:
  - `firmware/`: MicroPython code for ESP32 (ESP32-S3 recommended for wall-powered BLE + TLS SSE). Keep hardware-independent protocol/crypto logic testable in standard Python (`pytest`).
  - `tools/key-extractor/`: Python 3.11+ CLI tools using `yalexs` for offline key extraction.
  - `app/web-pwa/`: Zero-build or lightweight Web Bluetooth PWA for BLE provisioning and `ntfy.sh` E2EE control.
  - `app/mobile/`: Cross-platform mobile app (future phase).
  - `tests/`: Cross-component contract tests (BLE config schema, E2EE encryption/decryption, Yale AES-128-CCM frames).
- **Formatting & Quality**: Resolve all `ruff check .`, `ruff format --check .`, and `pytest` failures before completion.
- **GitHub Issue Workflow**: Follow `gh-issue/<id>` branching, Conventional Commits (`<type>[scope]: <description> (#<id>)`), **Rebase and merge** (`gh pr merge <id> --rebase --delete-branch`), and stop after `gh pr create`.
- **Documentation & Versioning**: Keep `README.md`, `DEV_README.md`, `docs/`, and `CHANGELOG.md` in sync on functional changes.
- **Security**: Never commit real Yale `OfflineKeys`, Wi-Fi credentials, or `ntfy.sh` topic secrets/keys.

## Multi-Agent & Complexity Triage
- **Automatic Triage**: Select Level 1 (Single Agent Fast Path), Level 2 (Coordinator + `Researcher`/`Verifier`), or Level 3 (Multi-Agent Team) per [ROLES.md](file:///.agents/common-agent-instructions/ROLES.md) and [PLAYBOOK.md](file:///.agents/common-agent-instructions/PLAYBOOK.md).
- **Approval Gate**: On Level 2/3 tasks, Coordinator runs `/plan` and stops **once** for user approval before launching parallel implementation workers.
- **Isolation**: Parallel `Implementer` workers must use isolated workspaces (`workspace: "share"` / `git worktree`); readers and `Verifier` share `inherit`.

## Modular Sub-guidelines

### Common Guidelines
- 🔄 **[Workflow Guidelines](file:///.agents/common-agent-instructions/WORKFLOW.md)**: Issue-driven flow, Fast Path vs. Multi-Agent Path, submodule updates, and PR rules.
- 🤝 **[Multi-Agent Roles](file:///.agents/common-agent-instructions/ROLES.md)**: Complexity triage, role contracts, and hand-offs.
- 📖 **[Developer Playbook](file:///.agents/common-agent-instructions/PLAYBOOK.md)**: Practical manual for `/plan`, `/teamwork`, and `/grill-me`.
- 📝 **[Documentation Standards](file:///.agents/common-agent-instructions/DOCUMENTATION.md)**: Documentation sync and Mermaid rules.
- 🧪 **[Quality & Testing Principles](file:///.agents/common-agent-instructions/TESTING.md)**: Automated tests, zero-lint policy, and formatting hygiene.
- 📐 **[Common Architecture](file:///.agents/common-agent-instructions/ARCHITECTURE.md)**: Modularity and decoupling.

### Python Guidelines
- 🛠️ **[Python Environment & Tooling](file:///.agents/python-agent-instructions/PYTHON_ENVIRONMENT_AND_TOOLING.md)**
- 🏷️ **[Python Typing & Style](file:///.agents/python-agent-instructions/PYTHON_TYPING_AND_STYLE.md)**
- 🧪 **[Python Testing & QA](file:///.agents/python-agent-instructions/PYTHON_TESTING.md)**
- 📐 **[Python Architecture](file:///.agents/python-agent-instructions/PYTHON_ARCHITECTURE.md)**
- 📝 **[Python Documentation](file:///.agents/python-agent-instructions/PYTHON_DOCUMENTATION.md)**

### Project-Specific Guidelines
- 📐 **[Project Architecture](file:///.agents/ARCHITECTURE.md)**: E2EE messaging, BLE provisioning, and MicroPython design.
- 🧪 **[Project Testing & QA](file:///.agents/TESTING.md)**: Running `pytest`, `ruff`, and contract tests.
