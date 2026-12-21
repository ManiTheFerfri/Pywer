# Contributing to Pywer

Thank you for helping improve Pywer! Please review our design rules, licensing expectations, and verification steps before opening a pull request.

## Development Workflow

1. Fork or branch off `main` with focused, well-scoped changes.
2. Keep changes easy to review — avoid mixing unrelated refactors with bug fixes or protocol changes.
3. **Preserve the zero-dependency runtime rule:** code inside `pywer/` must use only the **Python 3.10+ standard library** (no third-party `pip` runtime dependencies).
4. Add or update unit tests in `tests/` for every bug fix, packet change, or new API behavior.
5. Do not commit generated runtime artifacts (`world_data/`, `plugins/data/`, `*.pyc`, `pywer.txt`, or `*.log`).

## Local Verification Commands

```bash
# 1. Syntax check all Python files
python -m compileall -q pywer tests tools examples

# 2. Run the full unit test suite
python -m unittest discover tests/ -v

# 3. Run subsystem smoke tests
python tools/smoke_test_plugins.py
python tools/smoke_test_entities.py
python tools/smoke_test_inventory.py
python tools/smoke_test_load.py

# 4. Verify .pywer plugin packaging
python tools/pywer_pack.py examples/sample_plugin -o /tmp/SamplePlugin.pywer
```

On Windows PowerShell, write the test archive to `$env:TEMP\SamplePlugin.pywer` instead of `/tmp/SamplePlugin.pywer`.

## Running the Server Locally

```bash
python pywer.py
# or
python -m pywer
```

Behind WaterdogPE on loopback:

```bash
python -m pywer 19133 --proxy --bind 127.0.0.1 --no-encryption
```

## Architecture Principles

- **Pure Python standard library:** Runs cleanly on Windows, Linux, macOS, and Android (Termux / Pydroid 3) without compiling C extensions.
- **Fault isolation:** Plugin errors in event handlers, commands, or scheduler callbacks must never crash the 20 TPS server tick loop.
- **Server-authoritative state:** Validate client packets, container actions, reach/bounds, and movement deltas on the server side.
- **Clean configuration precedence:** Built-in defaults < `pywer.yml` < `server.properties` < environment variables (`PYWER_*`) < CLI flags.

## Licensing & Contribution Governance (DCO)

- **Inbound = Outbound License:** By submitting a pull request, patch, or other contribution to `ManiTheFerfri/Pywer`, you agree that your original contribution is licensed under the repository's [Apache License 2.0](LICENSE) (including its explicit patent grant).
- **Developer Certificate of Origin (DCO 1.1):** Please certify that you wrote or have the right to submit your changes by adding a `Signed-off-by:` trailer to commit messages (`git commit -s`), affirming the [Developer Certificate of Origin v1.1](https://developercertificate.org/).
- **SPDX Headers for New Files:** Include an SPDX identifier header at the top of newly authored Python source files:
  - Scripts with a shebang: `# SPDX-License-Identifier: Apache-2.0` on line 2 (below `#!/usr/bin/env python3`)
  - Regular Python modules: `# SPDX-License-Identifier: Apache-2.0` on line 1
- **Third-Party Code & Protocol Data:** Do not copy third-party code, protocol dumps, or generated tables without documenting their exact source, version, and license in [NOTICE](NOTICE) and [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) (and placing any required license text in `licenses/`).
- **Trademarks & Brand Guidelines:** See [TRADEMARKS.md](TRADEMARKS.md) before redistributing forks or naming derivative projects.
- **Security Issues:** Report vulnerabilities privately via GitHub Security Advisories as described in [SECURITY.md](SECURITY.md), never in public issues.
