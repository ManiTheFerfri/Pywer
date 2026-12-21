# AGENTS.md — AI Contributor & Engineering Guide for Pywer

> **Purpose:** Authoritative engineering handbook for AI coding agents (Claude Code, Codex, Antigravity, Cursor, Gemini CLI, etc.) and human contributors working on **`ManiTheFerfri/Pywer`**. Read this before editing code, running tests, or opening a pull request.
>
> **Sources of Truth (check these files rather than assuming values):**
> - **Package metadata & version (PEP 440):** `pyproject.toml` (`version = "0.9.1.dev0"`)
> - **Runtime version string:** `pywer/__init__.py` (`__version__ = "0.9.1dev"`)
> - **Plugin API version:** `pywer/plugin/base.py` (`PLUGIN_API_VERSION = "1.0"`)
> - **Configuration schema & precedence:** `pywer/config.py` + defaults in `server.properties` and `pywer.yml`
> - **CLI entrypoints & env vars:** `pywer.py`, `pywer/__main__.py`, `pywer/server/main.py`
> - **Licensing & third-party inventory:** `LICENSE`, `NOTICE`, `THIRD_PARTY_LICENSES.md`, `licenses/`
> - **CI & release gates:** `.github/workflows/ci.yml` & `.github/workflows/release.yml`

---

## Table of Contents

1. [What Pywer Is](#1-what-pywer-is)
2. [Runtime Architecture & Lifecycle](#2-runtime-architecture--lifecycle)
3. [Repository & Module Map](#3-repository--module-map)
4. [Security Model & Trust Boundaries](#4-security-model--trust-boundaries)
5. [What You SHOULD Do](#5-what-you-should-do)
6. [What You MUST NOT Do](#6-what-you-must-not-do)
7. [Hard-Won Gotchas & Codebase Facts](#7-hard-won-gotchas--codebase-facts)
8. [Verification & Testing Playbook](#8-verification--testing-playbook)
9. [CI/CD, Licensing & Release Gates](#9-cicd-licensing--release-gates)

---

## 1. What Pywer Is

**Pywer** is a lightweight **Minecraft: Bedrock Edition** server (target **v1.21.50**, **protocol 766**) implemented in **pure Python 3.10+ using only the standard library**.

Key properties:
- **Zero external runtime dependencies:** `pywer/` imports exclusively Python standard library modules (`socket`, `select`, `zlib`, `hashlib`, `struct`, `importlib`, `concurrent.futures`, `json`, `secrets`, `signal`, etc.).
- **In-memory `.pywer` plugin system:** Zip-packaged plugins validated by AST syntax checks and loaded into isolated virtual namespaces (`_pywer_plugins.<Plugin>.*`) via `importlib.abc` meta-path finders — no disk extraction.
- **20 TPS tick-aligned loop:** `TICK_INTERVAL = 0.05` (`MAX_CATCHUP_TICKS = 5`) in `pywer/server/server.py`, backed by a `Scheduler` and background worker threads for chunk generation/I/O.
- **Cross-platform:** Windows, Linux, macOS, and Android (Termux / Pydroid 3).
- **Standalone origin:** `ManiTheFerfri/Pywer` is maintained as a standalone repository (`isFork: false`) initialized from `EXBYPIXEL/Pywer` (`3ed9ef77f75e8cacdb56914852aacc431f619dde`, MIT).

---

## 2. Runtime Architecture & Lifecycle

```text
UDP Socket (0.0.0.0:19132 by default)
  └── Server (pywer/server/server.py)
        ├── RakNet offline ping/pong & handshake (pywer/net/raknet.py)
        ├── Transport crypto: ECDH P-384 / ES384 / AES-256-CTR (pywer/crypto/)
        ├── PlayerSession (pywer/player/session.py)
        │     ├── Protocol codecs & IDs (pywer/protocol/, pywer/packets/)
        │     ├── Auth input, movement, reach & mining validation (pywer/player/movement.py)
        │     ├── Server-authoritative inventory, containers & recipes
        │     └── Proxy extras (Waterdog_IP / Waterdog_XUID when --proxy is active)
        ├── World & Chunk Pipeline (pywer/world/, pywer/storage.py, pywer/server/worker.py)
        ├── EntityManager & 3D Physics / Spatial Grid (pywer/entity/)
        ├── EventManager — 6 priorities, Cancellable, fault-isolated (pywer/event/)
        ├── CommandManager — `/` & `!` prefixes, player & console senders (pywer/command/)
        ├── Scheduler — run_later / run_repeating / run_async (pywer/scheduler/)
        └── PluginManager — DFS dependency graph & virtual loader (pywer/plugin/)
```

### Configuration Precedence (Lowest → Highest)
Defined in `pywer/config.py`:
1. Built-in defaults in `pywer/config.py`
2. `pywer.yml` (protocol, terrain, streaming, debug settings)
3. `server.properties` (port, bind IP, MOTD, max players, gamemode, seed, view distance)
4. Environment variables (`PYWER_CONFIG_DIR`, `PYWER_BIND`, `PYWER_PROXY`, `PYWER_ENCRYPTION`)
5. CLI flags (`[port]`, `--bind`, `--proxy`, `--no-encryption`)

### Shutdown Behavior
`pywer/server/main.py` installs `make_shutdown_handler()` for `SIGINT` and `SIGTERM`:
- **First signal:** raises `KeyboardInterrupt` to run `srv.stop()` (plugins, scheduler, workers, world save).
- **Second signal:** restores `SIG_DFL` and raises immediately so a wedged shutdown can never trap the operator.

---

## 3. Repository & Module Map

| Path | Responsibility |
| --- | --- |
| `pywer.py`, `pywer/__main__.py` | Entrypoints calling `pywer.server.main:main` (there is no `run.py`) |
| `pywer/server/` | `main.py` (CLI/signals), `server.py` (UDP loop, 20 TPS tick, world/combat/command dispatch), `worker.py` (async chunk/task worker pool) |
| `pywer/net/` | RakNet magic constants and IPv4 address encoding (`raknet.py`) |
| `pywer/crypto/` | Pure-Python `AES256`/`AESCTR`, `BedrockCipher`, NIST `P-384` ECDH/ES384, JWT helpers |
| `pywer/protocol/` | `packet_ids.py`, `names.py`, `flags.py`, `login.py`, `auth_input.py`, `inventory.py`, `item_stack.py`, `transaction.py` |
| `pywer/packets/` | Builders/encoders for abilities, entity, item actor, metadata, player list, skin, sound, spawn, start game, text |
| `pywer/data/` | `item_table.py` (generated from `pmmp/BedrockData` `required_item_list.json`, `CC0-1.0`) |
| `pywer/player/` | `session.py`, `movement.py`, `inventory.py`, `containers.py`, `inventory_manager.py`, `prediction.py`, `recipes.py` |
| `pywer/world/` | `blocks.py`, `cache.py`, `chunk.py`, `item_entity.py`, `query.py`, `state.py`, `terrain.py` |
| `pywer/entity/` | `base.py`, `manager.py`, `physics.py`, `item.py`, `mob.py`, `projectile.py` |
| `pywer/event/` | `base.py`, `manager.py`, `block.py`, `entity.py`, `player.py`, `server.py` |
| `pywer/command/` | `base.py`, `manager.py`, `sender.py` |
| `pywer/plugin/` | `base.py`, `compiler.py`, `loader.py`, `manager.py` |
| `pywer/scheduler/` | `scheduler.py` (tick-aligned and async thread-pool task scheduling) |
| `pywer/util/` | `nbt.py` (NBT + FNV-1a network block state hash), `serializer.py` |
| `pywer/config.py`, `pywer/log.py`, `pywer/storage.py` | Config loader, logging, world/player persistence |
| `tools/` | `pywer_pack.py` (`.pywer` packager CLI), `smoke_test_{plugins,entities,inventory,load}.py`, `concat_codebase.py` |
| `tests/` | `unittest` suite covering networking, crypto, config, world, workers, inventory, entities, commands, events, plugins |
| `examples/sample_plugin/` | Reference plugin source packaged into `plugins/SamplePlugin.pywer` |
| `assets/` | README visual assets (`pywer-logo.png`, `pywer-banner.png`, `pywer-architecture.png`) |
| `docs/` | Legacy logos (`logo.png`, `file_00000000e384820a930746c2663502fb.png`) and design specs/plans |
| `licenses/` | Preserved upstream & third-party license texts (`pywer-upstream-MIT.txt`, `LGPL-3.0.txt`, `GPL-3.0.txt`, `CC0-1.0.txt`, `dragonfly-MIT.txt`) |

---

## 4. Security Model & Trust Boundaries

1. **Offline auth only:** Pywer never verifies Mojang/Xbox login JWT chains. Direct client identities are self-asserted.
2. **Proxy mode trusts login extras:** When `--proxy` / `PYWER_PROXY=1` is enabled, `Waterdog_IP` and `Waterdog_XUID` are accepted from client login data. Always bind to `127.0.0.1` or an isolated private interface behind WaterdogPE.
3. **Pure-Python crypto is not constant-time:** `pywer/crypto/aes.py` and `pywer/crypto/ec.py` exist for Bedrock wire compatibility with zero dependencies; do not repurpose them for general cryptographic security or claim side-channel resistance.
4. **Plugins are unsandboxed:** `.pywer` AST validation catches syntax errors only. Loaded plugins execute arbitrary Python code in the server process.
5. **Untrusted packets:** Validate packet lengths, magic bytes, container slots, item counts, reach distances, and numeric command arguments on the server side so malformed client frames cannot crash ticks or corrupt state.

---

## 5. What You SHOULD Do

- Keep `pywer/` strictly **Python 3.10+ standard library only**.
- Add focused `unittest` tests in `tests/` for every behavioral change or bug fix.
- Keep plugin callbacks, commands, and scheduled tasks **fault-isolated** from the main server tick.
- Preserve existing configuration precedence and ensure `server.properties` / `pywer.yml` stay self-documenting.
- Add `# SPDX-License-Identifier: Apache-2.0` to newly authored Python files (line 2 below `#!/usr/bin/env python3` when a shebang is present; line 1 otherwise).
- Commit with DCO `Signed-off-by:` trailer (`git commit -s`).
- Update `NOTICE`, `THIRD_PARTY_LICENSES.md`, and `licenses/` whenever adding or deriving third-party code or protocol data.
- Keep documentation grounded in the real codebase — verify paths, flags, and commands before writing them.

---

## 6. What You MUST NOT Do

- **DO NOT** introduce third-party runtime dependencies into `pywer/` (no `pip` packages imported at runtime).
- **DO NOT** weaken, delete, or mock away real behavior in tests just to turn CI green.
- **DO NOT** swallow a second `SIGINT`/`SIGTERM` signal in shutdown handling.
- **DO NOT** claim Pywer verifies Xbox/Mojang authentication, sandboxes `.pywer` plugins, or uses constant-time audited crypto.
- **DO NOT** remove or obscure `EXBYPIXEL/Pywer` (`MIT`), `pmmp/PocketMine-MP` (`LGPL-3.0`), `pmmp/BedrockProtocol` (`LGPL-3.0`), or `pmmp/BedrockData` (`CC0-1.0`) notices or files in `licenses/`.
- **DO NOT** commit `world_data/`, `plugins/data/`, `*.pyc`, `pywer.txt`, `dist/`, `build/`, `.env*`, private keys, or log dumps.
- **DO NOT** interpolate `${{ ... }}` directly inside `run:` shell/Python blocks in `.github/workflows/*.yml`, use mutable unpinned Action tags (require 40-char commit SHAs), or trigger `release.yml` on `push.branches: [main]`.

---

## 7. Hard-Won Gotchas & Codebase Facts

- **Entrypoint name:** Use `python pywer.py` or `python -m pywer`. Old README text previously mentioned `python run.py`, which does not exist in this repo.
- **Logo & banner assets:** Current README visuals live in `assets/` (`pywer-logo.png`, `pywer-banner.png`, `pywer-architecture.png`). Earlier logo variants remain in `docs/` for historical continuity.
- **Version string mismatch to be aware of:** `pywer/__init__.py` reports `"0.9.1dev"`, `pyproject.toml` reports `"0.9.1.dev0"`, and upstream carried an extra tag `v0.9.8-dev` pointing to the same commit as `v0.9.1-dev` (`33227e6`). Check `pywer/__init__.py`, `pyproject.toml`, and `server.properties` when bumping versions.
- **Plugin API version parsing:** `pywer/plugin/base.py` defines `PLUGIN_API_VERSION = "1.0"`; `api_version_supported()` compares `(major, minor)` tuples, so `"1.0"` and `"1.0.0"` behave identically on major/minor checks.
- **Config import side effect:** Importing `pywer.config` reads `server.properties` and `pywer.yml` from `PYWER_CONFIG_DIR` (or the current working directory). Keep tests isolated from stray files in the repo root.
- **Dual licensing boundary:** Original files created in `ManiTheFerfri/Pywer` are `Apache-2.0`; baseline code from `EXBYPIXEL/Pywer` retains `MIT` provenance (`licenses/pywer-upstream-MIT.txt`); PocketMine-MP / BedrockProtocol ported portions remain `LGPL-3.0` (`licenses/LGPL-3.0.txt`). See `NOTICE` and `THIRD_PARTY_LICENSES.md`.
- **Expected test log noise:** `tests/test_workers.py` intentionally triggers `RuntimeError('boom')` / `'sqlite locked'` / `'disk full'` retry paths and prints `[INFO] [Worker] ...` lines while passing.

---

## 8. Verification & Testing Playbook

Run these before committing or opening a PR:

```bash
# 1. Bytecode syntax check
python -m compileall -q pywer tests tools examples

# 2. Pure-stdlib runtime import check (zero external deps inside pywer/)
python -c "
import ast, pathlib, sys
stdlib = set(sys.stdlib_module_names)
bad = []
for p in sorted(pathlib.Path('pywer').rglob('*.py')):
    tree = ast.parse(p.read_text(encoding='utf-8-sig'), filename=str(p))
    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            for a in node.names:
                top = a.name.split('.')[0]
                if top not in stdlib and top != 'pywer':
                    bad.append((str(p), top))
        elif isinstance(node, ast.ImportFrom) and node.level == 0 and node.module:
            top = node.module.split('.')[0]
            if top not in stdlib and top != 'pywer':
                bad.append((str(p), top))
assert not bad, f'Non-stdlib imports in pywer/: {bad}'
print('STDLIB CHECK OK')
"

# 3. Full unit test suite
python -m unittest discover tests/ -v

# 4. Subsystem smoke tests
python tools/smoke_test_plugins.py
python tools/smoke_test_entities.py
python tools/smoke_test_inventory.py
python tools/smoke_test_load.py

# 5. Plugin packager check (use $env:TEMP on Windows PowerShell)
python tools/pywer_pack.py examples/sample_plugin -o /tmp/SamplePlugin.pywer
```

### Explicit Stop Conditions
Stop and report clearly instead of bypassing if:
- A non-stdlib import appears inside `pywer/`.
- Any unit test or smoke test fails or hangs.
- A `.github/workflows/*.yml` edit introduces `${{` inside `run:` or an unpinned Action tag.
- New third-party code/data is added without verified license text and updates to `NOTICE` / `THIRD_PARTY_LICENSES.md`.

---

## 9. CI/CD, Licensing & Release Gates

### Workflows
- **`.github/workflows/ci.yml`** (`push` / `pull_request` on `main`, `workflow_dispatch`):
  - `policy`: pure-stdlib AST gate, governance/license file check, workflow SHA-pin & `${{` check
  - `test`: matrix across Python `3.10`, `3.11`, `3.12`, `3.13` (`ubuntu-24.04`) + Python `3.12` (`windows-latest`) running `compileall`, `unittest`, all 4 smoke tests, and `pywer_pack.py`
- **`.github/workflows/release.yml`** (`push` on tags `v*`, `workflow_dispatch`):
  - `build` (`contents: read`): runs tests, builds sdist + wheel (`Pywer-MC`) into `dist/pypi/`, plus `SamplePlugin.pywer`, `licenses` compliance archive, and `SHA256SUMS.txt`
  - `publish` (`contents: write`): uploads release artifacts to GitHub Releases
  - `publish-pypi` (`id-token: write`, GitHub Environment `pypi`): publishes `pywer-python-dist` (`Pywer-MC`) to PyPI via OIDC Trusted Publishing (`pypa/gh-action-pypi-publish`, zero stored API tokens)

### Pre-PR Checklist for AI Agents
- [ ] Read every modified file in full before editing.
- [ ] Verified zero non-stdlib imports in `pywer/`.
- [ ] Ran `compileall`, full `unittest` suite, smoke tests, and `pywer_pack.py` with zero failures.
- [ ] Added `# SPDX-License-Identifier: Apache-2.0` header to newly authored Python files.
- [ ] Updated `NOTICE` / `THIRD_PARTY_LICENSES.md` if any third-party code, data, or attribution changed.
- [ ] Verified `.github/workflows/*.yml` edits (if any) keep immutable 40-char SHAs and zero `${{` inside `run:`.
- [ ] Committed with `git commit -s` (`Signed-off-by:`).
