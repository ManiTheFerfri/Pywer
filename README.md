<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/file_00000000e384820a930746c2663502fb.png">
    <img src="docs/logo.png" width="380" alt="Pywer — Pure-Python Minecraft Bedrock Server">
  </picture>
</p>

<h1 align="center">Pywer</h1>

<p align="center">
  <b>A lightweight, pure-Python Minecraft: Bedrock Edition server with zero external runtime dependencies.</b>
</p>
<p align="center">
  Targets <b>Bedrock v1.21.50 (Protocol 766)</b> on desktops, VPS hosts, and Android (Termux / Pydroid 3).
</p>

<p align="center">
  <a href="https://github.com/ManiTheFerfri/Pywer/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/ManiTheFerfri/Pywer/ci.yml?branch=main&style=for-the-badge&label=CI" alt="CI Status"></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/Bedrock-1.21.50%20%7C%20766-3CB371?style=for-the-badge" alt="Bedrock 1.21.50 / Protocol 766">
  <img src="https://img.shields.io/badge/Dependencies-Zero-7C3AED?style=for-the-badge" alt="Zero Dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-F59E0B?style=for-the-badge" alt="License Apache-2.0"></a>
</p>

---

## Overview

**Pywer** is a pure-Python Minecraft: Bedrock Edition server (`v1.21.50` / protocol `766`) designed for simplicity, hackability, and clean modularity.

Built strictly on the Python standard library (`socket`, `select`, `zlib`, `hashlib`, `importlib`, `concurrent.futures`, `struct`), Pywer ships RakNet UDP networking, server-authoritative inventory and containers, spatial-grid entity physics, a 6-priority event bus, a 20 TPS tick scheduler, and in-memory `.pywer` plugin loading — without compiling C extensions or installing `pip` packages.

---

## Key Features

- **Zero External Runtime Dependencies:** Runs anywhere Python 3.10+ is installed using standard library modules only.
- **Compiled `.pywer` Plugin Architecture:**
  - Distributable `.pywer` zip archive format with AST pre-compilation syntax validation (`tools/pywer_pack.py`).
  - **Zero Disk Extraction:** Loads directly into isolated virtual namespaces (`_pywer_plugins.<Plugin>.*`) via `importlib.abc` meta-path finders.
  - Topological dependency resolution (DFS) with automatic listener, command, and task cleanup on disable/reload.
- **6-Priority Event Bus:**
  - `LOWEST`, `LOW`, `NORMAL`, `HIGH`, `HIGHEST`, and `MONITOR` priorities with `Cancellable` events and `ignore_cancelled` control.
  - Class-based `@listen` decorators and functional callbacks with fault-isolated dispatch.
- **20 TPS Tick-Aligned Scheduler:**
  - Tick-synchronized `run_later` and `run_repeating` tasks plus thread-pool `run_async` workers with safe main-thread callbacks.
- **Unified Command Framework:**
  - `PlayerCommandSender` and `ConsoleCommandSender` supporting both `/` and `!` prefixes, aliases, and `PlayerCommandPreprocessEvent`.
- **Server-Authoritative Inventory & Containers:**
  - 36-slot player inventory, hotbar sync, client prediction tracking, small/double chests, 2×2 crafting, 3×3 workbenches, and shaped/shapeless recipes.
- **Entity Engine & 3D Physics:**
  - `32 × 32 × 32` spatial bucketing grid, raycasting, AABB collisions, ballistic projectiles (arrows, snowballs), dropped items (gravity, bounce, merge, despawn), and mob AI (zombies, cows).
- **Cross-Platform:** Windows, Linux, macOS, and Android (Termux / Pydroid 3).

---

## Quick Start

```bash
git clone https://github.com/ManiTheFerfri/Pywer.git
cd Pywer
python pywer.py
```

Or run as a module:

```bash
python -m pywer
# pass --help to list all flags and defaults
```

By default, Pywer writes/reads `server.properties` and `pywer.yml` (override directory with `PYWER_CONFIG_DIR`) and listens on `0.0.0.0:19132` (UDP) for Bedrock `1.21.50` (protocol `766`) clients.

### Configuration Precedence

Lowest to highest (defined in [`pywer/config.py`](pywer/config.py)):

1. Built-in defaults
2. `pywer.yml` (protocol, terrain, streaming, debug)
3. `server.properties` (port, bind IP, MOTD, max players, gamemode, seed, view distance)
4. Environment variables (`PYWER_CONFIG_DIR`, `PYWER_BIND`, `PYWER_PROXY`, `PYWER_ENCRYPTION`)
5. CLI flags (`[port]`, `--bind`, `--proxy`, `--no-encryption`)

---

## Running Behind WaterdogPE

```bash
python -m pywer 19133 --proxy --bind 127.0.0.1 --no-encryption
```

Example WaterdogPE `config.yml` entry (key names may vary between versions):

```yaml
servers:
  pywer:
    address: 127.0.0.1:19133
online_mode: false
use_login_extras: false
```

Always bind to `127.0.0.1` or an isolated private network when `--proxy` is enabled so direct clients cannot bypass the proxy and spoof `Waterdog_IP` / `Waterdog_XUID`. See [SECURITY.md](SECURITY.md) for full details.

---

## Plugin Development

### 1. Layout

```text
MyPlugin/
├── plugin.json       # Manifest metadata
├── config.json       # (Optional) Bundled default configuration
├── main.py           # Entry point (subclasses PluginBase)
└── utils/            # Optional helper modules
    └── __init__.py
```

### 2. Manifest (`plugin.json`)

```json
{
  "name": "MyPlugin",
  "version": "1.0.0",
  "main": "main:MyPlugin",
  "api_version": "1.0",
  "author": "YourName",
  "description": "An example Pywer plugin",
  "dependencies": []
}
```

### 3. Entry Point (`main.py`)

```python
# SPDX-License-Identifier: Apache-2.0
from pywer.command import Command, CommandSender
from pywer.event import EventPriority, Listener, listen
from pywer.event.player import PlayerChatEvent, PlayerJoinEvent
from pywer.plugin.base import PluginBase


class PingCommand(Command):
    def __init__(self):
        super().__init__(
            name="ping",
            description="Responds with pong",
            usage="/ping",
            aliases=["p"],
        )

    def execute(self, sender: CommandSender, args: list) -> bool:
        sender.send_message("§aPong!")
        return True


class MyPlugin(PluginBase, Listener):
    def on_enable(self) -> None:
        self.register_listener(self)
        self.register_command(PingCommand())
        self.run_repeating(1, 20, self.heartbeat)

    def heartbeat(self) -> None:
        pass

    @listen(priority=EventPriority.NORMAL)
    def on_join(self, event: PlayerJoinEvent) -> None:
        if event.player:
            event.player.chat_to(f"§eWelcome, {event.player.name}!")

    @listen(priority=EventPriority.HIGH)
    def on_chat(self, event: PlayerChatEvent) -> None:
        if "badword" in event.message.lower():
            event.cancel()
            event.player.chat_to("§cProfanity is not permitted.")
```

### 4. Package into `.pywer`

```bash
python tools/pywer_pack.py MyPlugin -o plugins/MyPlugin.pywer
```

---

## Built-in Commands

| Command | Aliases | Description |
| --- | --- | --- |
| `/help [page]` | `/?` | Lists registered server and plugin commands |
| `/plugins` | `/pl` | Displays loaded and active plugins |
| `/version` | `/ver`, `/about` | Displays Pywer version and Bedrock protocol info |
| `/pos` | — | Shows position, yaw, pitch, ground state, and fall distance |
| `/tp <x> <y> <z>` | `/teleport` | Teleports to relative (`~`) or absolute coordinates |
| `/give <item> [n] [slot]` | — | Gives an item stack to the player's inventory |
| `/setblock <x> <y> <z> <block>` | — | Sets a block at coordinates (supports `~` relative coords) |
| `/inv` | — | Prints active inventory slots |
| `/blocks` | — | Lists registered block palette keys |
| `/items` | — | Lists registered item keys |
| `/tools` | — | Gives a starter set of wooden tools |

---

## Implementation Status

| Subsystem | Components | Status |
| --- | --- | :---: |
| **Networking** | RakNet, offline ping/pong, ECDH P-384 / AES-CTR, zlib batching | Complete |
| **Protocol** | Protocol `766` (Bedrock `1.21.50`), login, StartGame, creative items, chunk streaming | Complete |
| **World** | Chunks, palettes, block storage, async chunk worker pipeline, persistence | Complete |
| **Player** | Session, movement & eye offsets, fall distance, health, knockback | Complete |
| **Inventory** | Server-authoritative 36-slot inventory, chests, workbenches, 2×2 & 3×3 crafting | Complete |
| **Entities** | Spatial bucketing grid, raycasting, AABB, items, arrows/snowballs, zombies/cows | Complete |
| **Events & Plugins** | 6-priority bus, `Cancellable`, `.pywer` AST packager, in-memory loader, DFS deps | Complete |
| **Scheduler & Commands** | 20 TPS `run_later` / `run_repeating` / `run_async`, `/` & `!` command dispatch | Complete |

---

## Verification & Testing

```bash
# Syntax check
python -m compileall -q pywer tests tools examples

# Unit test suite (315+ tests)
python -m unittest discover tests/ -v

# Subsystem smoke tests
python tools/smoke_test_plugins.py
python tools/smoke_test_entities.py
python tools/smoke_test_inventory.py
python tools/smoke_test_load.py

# Plugin packager check
python tools/pywer_pack.py examples/sample_plugin -o /tmp/SamplePlugin.pywer
```

---

## Security & Trust Boundaries

- **Offline Mode:** Pywer does not verify Mojang/Xbox JWT login chains. Use a trusted proxy (like WaterdogPE bound to loopback) or firewall rules for public deployments.
- **Unsandboxed Plugins:** `.pywer` plugins run in-process with the server's OS privileges; AST checks validate syntax only.
- **Pure-Python Cryptography:** `pywer/crypto/` is not constant-time and is intended strictly for Bedrock protocol compatibility.

Read [SECURITY.md](SECURITY.md) before deploying to untrusted networks.

---

## Supported Platforms

| Platform | Runtime | Status |
| --- | --- | :---: |
| **Linux** (Ubuntu / Debian / Arch) | Python 3.10+ | CI Verified (`3.10`–`3.13`) |
| **Windows** | Python 3.10+ | CI Verified (`3.12`) |
| **macOS** | Python 3.10+ | Supported |
| **Android** (Termux / Pydroid 3) | Python 3.10+ | Supported |

---

## Acknowledgements & Governance

Pywer builds on the shoulders of the open-source Bedrock ecosystem:
- [EXBYPIXEL/Pywer](https://github.com/EXBYPIXEL/Pywer) — original MIT-licensed Pywer codebase
- [pmmp/PocketMine-MP](https://github.com/pmmp/PocketMine-MP) & [pmmp/BedrockProtocol](https://github.com/pmmp/BedrockProtocol) — protocol and gameplay logic references (`LGPL-3.0`)
- [pmmp/BedrockData](https://github.com/pmmp/BedrockData) — item registry data (`CC0-1.0`)
- [df-mc/dragonfly](https://github.com/df-mc/dragonfly) & [CloudburstMC/Protocol](https://github.com/CloudburstMC/Protocol) — FNV-1a block state hash convention

| Scope | Document |
| --- | --- |
| New original code, docs, workflows & tooling | [Apache License 2.0](LICENSE) |
| Upstream baseline & third-party licenses | [NOTICE](NOTICE) · [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) · [`licenses/`](licenses/) |
| Project name, logos & non-affiliation | [TRADEMARKS.md](TRADEMARKS.md) |
| Contributing, DCO (`Signed-off-by`) & SPDX headers | [CONTRIBUTING.md](CONTRIBUTING.md) · [AGENTS.md](AGENTS.md) |
| Vulnerability disclosure & community | [SECURITY.md](SECURITY.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) |

<p align="center">
  <sub>Maintained by <a href="https://github.com/ManiTheFerfri">ManiTheFerfri</a> · Not affiliated with Mojang AB or Microsoft.</sub>
</p>
