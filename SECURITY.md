# Security Policy

## Supported Versions

Only the latest code on `main` and the most recent tagged release receive security fixes.

| Version / Branch | Supported |
| --- | :---: |
| `main` (latest commit) | Yes |
| Older `v0.9.x-dev` tags | No — upgrade to `main` |

## Security Architecture & Known Boundaries

Operators deploying Pywer should understand its current trust boundaries before exposing a server to untrusted networks:

- **Offline Mode (No Xbox / Mojang Auth Verification):**
  - Pywer **always runs in offline mode** and does **not** verify client JWT login chains against Mojang/Xbox authentication servers. Player usernames and XUIDs sent by direct clients are self-asserted.
  - For public multiplayer servers, deploy behind a properly configured authenticating proxy (such as WaterdogPE) or firewall the server to trusted networks.
- **Proxy Mode (`--proxy` / `PYWER_PROXY=1`):**
  - When proxy mode is enabled, Pywer trusts `Waterdog_IP` and `Waterdog_XUID` extra fields inside the client login payload. Always bind to loopback (`--bind 127.0.0.1`) or an isolated private interface so untrusted clients cannot bypass the proxy and spoof those fields.
- **Pure-Python Cryptography (`pywer/crypto/`):**
  - `AES256` / `AESCTR` (`pywer/crypto/aes.py`) and NIST `P-384` ECDH / ES384 (`pywer/crypto/ec.py`) are implemented in pure Python to preserve the zero-dependency standard-library design for Bedrock protocol encryption.
  - These implementations are **not constant-time** and have **not** been formally audited; do not reuse them for general-purpose cryptographic protection, and do not treat Pywer transport encryption as a substitute for network isolation or a VPN/proxy tunnel where strong assurance is required.
- **Plugin Execution Model (`.pywer` Packages):**
  - `tools/pywer_pack.py` and `pywer/plugin/loader.py` perform **AST syntax validation** and load plugins in-memory into `_pywer_plugins.<Name>.*` namespaces without disk extraction — this is **not** a security sandbox.
  - Plugins run in-process with the full OS privileges of the Pywer Python process. Only install `.pywer` plugins from authors you trust, and run the server as an unprivileged user.
- **Transport Hardening:**
  - RakNet handshake magic validation, ACK/NACK polarity checks, offline ping limits, and bounded worker retry queues are covered by unit tests in `tests/`.
  - Never commit `server.properties` overrides containing internal addresses, `world_data/`, `plugins/data/`, private keys, or `.env*` files.

## Reporting a Vulnerability

Please do **not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately through **GitHub Security Advisories**:
- https://github.com/ManiTheFerfri/Pywer/security/advisories/new

Include:
- Affected commit SHA or release tag
- Python version, OS/platform (including Android Termux / Pydroid if applicable), and Bedrock client version
- Mode (direct vs. `--proxy` behind WaterdogPE, encryption on/off)
- Minimal reproduction steps or proof-of-concept
- Potential impact assessment (DoS/crash, spoofing, memory exhaustion, arbitrary code execution, etc.)

You will receive an acknowledgment and remediation plan as soon as possible.
