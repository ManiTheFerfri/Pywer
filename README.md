<p align="center">
  <img src="assets/pywer-banner.png" width="760" alt="Pywer — Pure-Python Minecraft Bedrock Server" />
</p>

<h1 align="center">Pywer</h1>

<p align="center">
  <b>A Minecraft: Bedrock Edition server written in pure Python — zero installs, zero bloat, runs anywhere</b>
</p>
<p align="center">
  Host a <b>Bedrock v1.21.50 (Protocol 766)</b> world on Windows, Linux, macOS, or right on your phone with <b>Termux / Pydroid 3</b>.
</p>

<div align="center">

  <a href="https://github.com/ManiTheFerfri/Pywer/actions/workflows/ci.yml"><img src="https://shieldcn.dev/github/actions/workflow/status/ManiTheFerfri/Pywer/ci.yml.svg?theme=emerald&mode=dark&label=CI" alt="CI Status" /></a>
  <img src="https://shieldcn.dev/badge/Python-3.10%2B.svg?theme=emerald&mode=dark&logo=python" alt="Python 3.10+" />
  <img src="https://shieldcn.dev/badge/Bedrock-1.21.50%20%7C%20766.svg?theme=emerald&mode=dark" alt="Bedrock 1.21.50 | Protocol 766" />
  <img src="https://shieldcn.dev/badge/Dependencies-Zero.svg?theme=emerald&mode=dark" alt="Zero Dependencies" />
  <a href="LICENSE"><img src="https://shieldcn.dev/github/license/ManiTheFerfri/Pywer.svg?theme=emerald&mode=dark" alt="License" /></a>

</div>

<br>

## <img src="https://api.iconify.design/lucide/telescope.svg?color=%2310B981" width="20" height="20">&nbsp; The Problem

Spinning up a custom Minecraft Bedrock server for testing, learning, or plugins usually takes way more setup than it should.

<table width="100%">
  <tr>
    <td width="33%" valign="top" align="center">
      <br>
      <h3 align="center"><img src="https://api.iconify.design/lucide/package-x.svg?color=%2310B981" width="18" height="18">&nbsp; Heavy Toolchains</h3>
      <p align="center">Most server software expects compiled runtimes, C/PHP extensions, or long package installs before you can boot a single test world.</p>
      <br>
    </td>
    <td width="33%" valign="top" align="center">
      <br>
      <h3 align="center"><img src="https://api.iconify.design/lucide/smartphone.svg?color=%2310B981" width="18" height="18">&nbsp; Platform Friction</h3>
      <p align="center">Moving between Windows, Linux, macOS, and Android often means fighting native binaries, compiler flags, or broken dependencies.</p>
      <br>
    </td>
    <td width="33%" valign="top" align="center">
      <br>
      <h3 align="center"><img src="https://api.iconify.design/lucide/blocks.svg?color=%2310B981" width="18" height="18">&nbsp; Hard to Hack On</h3>
      <p align="center">Understanding RakNet, inventory sync, or writing a quick prototype plugin gets buried under huge multi-language codebases.</p>
      <br>
    </td>
  </tr>
</table>

<br>

## <img src="https://api.iconify.design/lucide/cpu.svg?color=%2310B981" width="20" height="20">&nbsp; The Solution

Pywer keeps the entire server **pure Python 3.10+ standard library** — no `pip install`, no native extensions, no build step. Clone it, run `python pywer.py`, and join on Bedrock `1.21.50`. Under the hood, you still get clean architecture: async chunk workers, server-authoritative inventory, spatial-grid physics, a 6-priority event bus, and in-memory `.pywer` plugins.

### How it works

<p align="center">
  <img src="assets/pywer-architecture.png" width="760" alt="Pywer Architecture Diagram" />
</p>

1. **Zero-setup boot:** On first launch, Pywer creates `server.properties` and `pywer.yml` with documented defaults and binds UDP `0.0.0.0:19132` immediately.
2. **Pure-Python transport:** Handles RakNet discovery, handshakes, ACK/NACK reliability, zlib batching, and Bedrock `ECDH P-384 / AES-256-CTR` encryption using stdlib modules only.
3. **20 TPS world & physics:** A tick-aligned loop drives background chunk workers, a `32³` spatial entity grid, ballistic projectiles, dropped items, and basic mob AI.
4. **Server-authoritative play:** Validates movement, reach, breaking, 36-slot inventory actions, chests, and 2×2 / 3×3 crafting right on the server.
5. **In-memory `.pywer` plugins:** Drop AST-checked `.pywer` zip packages into `plugins/` — Pywer loads them straight into virtual Python namespaces with zero disk extraction.

<br>

## <img src="https://api.iconify.design/lucide/shield-check.svg?color=%2310B981" width="20" height="20">&nbsp; Security & Trust Boundaries

Pywer is designed to be simple and hackable, so please understand its boundaries before opening a server to the public internet. Full details live in [SECURITY.md](SECURITY.md).

| **Area** | **What to know** |
| :--- | :--- |
| **Offline Auth Only** | Pywer does **not** verify Mojang/Xbox login chains. Direct player names and XUIDs are self-asserted. |
| **WaterdogPE Proxy Mode** | `--proxy` trusts `Waterdog_IP` and `Waterdog_XUID` fields. Always bind to `127.0.0.1` or an isolated private interface behind your proxy. |
| **Pure-Python Crypto** | `pywer/crypto/` implements `AES-256-CTR` and `P-384` solely for Bedrock wire compatibility — it is not constant-time. |
| **Unsandboxed Plugins** | `.pywer` packages are syntax-checked only and run in-process with the server's OS permissions. Only install plugins you trust. |

<br>

## <img src="https://api.iconify.design/lucide/layers.svg?color=%2310B981" width="20" height="20">&nbsp; Tech Stack

Everything runs on plain **Python 3.10+** with zero external runtime packages.

| **Layer** | **Technology** | **Role** |
| :--- | :--- | :--- |
| **Core Runtime** | <img src="https://skillicons.dev/icons?i=python" valign="middle" /> | Pure Python 3.10+ stdlib (`socket`, `select`, `zlib`, `hashlib`, `struct`, `importlib`, `concurrent.futures`). |
| **Networking** | <img src="https://api.iconify.design/lucide/network.svg?color=%2310B981" width="32" height="32" valign="middle" /> | RakNet UDP transport, Bedrock `1.21.50` (protocol `766`), `ECDH P-384`, `ES384`, `AES-256-CTR`. |
| **Plugin System** | <img src="https://api.iconify.design/lucide/puzzle.svg?color=%2310B981" width="32" height="32" valign="middle" /> | AST-validated `.pywer` archives loaded in-memory via `importlib.abc` with DFS dependency resolution. |
| **Platforms** | <img src="https://skillicons.dev/icons?i=linux,windows,apple" valign="middle" /> | CI-tested on Ubuntu (`3.10`–`3.13`) and Windows (`3.12`); also runs on macOS and Android Termux / Pydroid 3. |

<br>

## <img src="https://api.iconify.design/lucide/rocket.svg?color=%2310B981" width="20" height="20">&nbsp; Getting Started

1. **Clone the repo:**
   ```bash
   git clone https://github.com/ManiTheFerfri/Pywer.git
   cd Pywer
   ```
2. **Start the server:**
   ```bash
   python pywer.py
   ```
   *(Or run `python -m pywer` — pass `--help` for flags, or edit `server.properties` and `pywer.yml`.)*
3. **Connect:** Open **Minecraft: Bedrock Edition `1.21.50`** and connect to your host on UDP port **`19132`**.

<details>
<summary><b><img src="https://api.iconify.design/lucide/shield.svg?color=%2310B981" width="16" height="16">&nbsp; Run behind WaterdogPE</b></summary>
<br>

Start Pywer bound to loopback with proxy mode enabled:

```bash
python -m pywer 19133 --proxy --bind 127.0.0.1 --no-encryption
```

Example WaterdogPE `config.yml` entry:

```yaml
servers:
  pywer:
    address: 127.0.0.1:19133
online_mode: false
use_login_extras: false
```

Supported environment overrides: `PYWER_CONFIG_DIR`, `PYWER_BIND`, `PYWER_PROXY=1`, `PYWER_ENCRYPTION=0`.

</details>

<details>
<summary><b><img src="https://api.iconify.design/lucide/puzzle.svg?color=%2310B981" width="16" height="16">&nbsp; Write & package a .pywer plugin</b></summary>
<br>

Create a folder with `plugin.json` and `main.py`:

```text
MyPlugin/
├── plugin.json
└── main.py
```

```json
{
  "name": "MyPlugin",
  "version": "1.0.0",
  "main": "main:MyPlugin",
  "api_version": "1.0",
  "author": "YourName",
  "dependencies": []
}
```

```python
# SPDX-License-Identifier: Apache-2.0
from pywer.command import Command, CommandSender
from pywer.event import EventPriority, Listener, listen
from pywer.event.player import PlayerJoinEvent
from pywer.plugin.base import PluginBase


class PingCommand(Command):
    def __init__(self):
        super().__init__(name="ping", description="Responds with pong", usage="/ping", aliases=["p"])

    def execute(self, sender: CommandSender, args: list) -> bool:
        sender.send_message("§aPong!")
        return True


class MyPlugin(PluginBase, Listener):
    def on_enable(self) -> None:
        self.register_listener(self)
        self.register_command(PingCommand())

    @listen(priority=EventPriority.NORMAL)
    def on_join(self, event: PlayerJoinEvent) -> None:
        if event.player:
            event.player.chat_to(f"§eWelcome, {event.player.name}!")
```

Package it into a `.pywer` archive and drop it into `plugins/`:

```bash
python tools/pywer_pack.py MyPlugin -o plugins/MyPlugin.pywer
```

See [`examples/sample_plugin/`](examples/sample_plugin/) for a full working example.

</details>

<details>
<summary><b><img src="https://api.iconify.design/lucide/terminal.svg?color=%2310B981" width="16" height="16">&nbsp; Built-in commands</b></summary>
<br>

Supports both `/` and `!` prefixes for player and console senders:

| Command | Aliases | Description |
| :--- | :--- | :--- |
| `/help [page]` | `/?` | Lists registered server and plugin commands |
| `/plugins` | `/pl` | Displays loaded and active plugins |
| `/version` | `/ver`, `/about` | Shows Pywer version and Bedrock protocol info |
| `/pos` | — | Prints position, yaw, pitch, ground state, and fall distance |
| `/tp <x> <y> <z>` | `/teleport` | Teleports to relative (`~`) or absolute coordinates |
| `/give <item> [n] [slot]` | — | Gives an item stack to your inventory |
| `/setblock <x> <y> <z> <block>` | — | Sets a block at coordinates (supports `~`) |
| `/inv` · `/blocks` · `/items` · `/tools` | — | Inspect inventory, registries, or grab starter wooden tools |

</details>

<details>
<summary><b><img src="https://api.iconify.design/lucide/folder-tree.svg?color=%2310B981" width="16" height="16">&nbsp; Project layout & verification</b></summary>
<br>

| Path | Purpose |
| :--- | :--- |
| `pywer/server/`, `pywer/net/`, `pywer/crypto/` | Main UDP loop, 20 TPS tick pacing, RakNet helpers, pure-Python encryption |
| `pywer/protocol/`, `pywer/packets/`, `pywer/data/` | Protocol 766 codecs, packet builders, and `BedrockData` item table |
| `pywer/player/`, `pywer/world/`, `pywer/entity/` | Sessions, movement, inventory, crafting, chunks, terrain, physics, mobs |
| `pywer/event/`, `pywer/command/`, `pywer/plugin/`, `pywer/scheduler/` | 6-priority event bus, commands, virtual `.pywer` loader, task scheduler |
| `tools/`, `tests/`, `examples/` | Packager CLI, smoke tests, 315+ unit tests, sample plugin |

Run the full verification suite locally:

```bash
python -m compileall -q pywer tests tools examples
python -m unittest discover tests/ -v
python tools/smoke_test_plugins.py
python tools/smoke_test_entities.py
python tools/smoke_test_inventory.py
python tools/smoke_test_load.py
python tools/pywer_pack.py examples/sample_plugin -o /tmp/SamplePlugin.pywer
```

</details>

<br>

## <img src="https://api.iconify.design/lucide/map.svg?color=%2310B981" width="20" height="20">&nbsp; Roadmap

- [x] **Pure-Python networking & crypto:** RakNet UDP, ping/pong, ACK/NACK, `ECDH P-384 / AES-256-CTR`, zlib batching
- [x] **World & chunk pipeline:** Palettes, terrain generation, persistence, and background chunk workers
- [x] **Inventory, containers & crafting:** 36-slot inventory, chests, workbenches, and shaped/shapeless recipes
- [x] **Entity physics:** `32³` spatial grid, raycasting, AABB collisions, projectiles, dropped items, zombies & cows
- [x] **Extensible plugin platform:** 6-priority events, commands, 20 TPS scheduler, and in-memory `.pywer` packages
- [ ] **Survival parity expansion:** Furnaces, full vanilla recipe data, hunger, XP orbs, status effects, and `/gamemode` / `/op` / `/deop` *(tracked in [#2](https://github.com/ManiTheFerfri/Pywer/pull/2))*
- [ ] **Protocol & reliability hardening:** Expanded regression tests, cleaner default debug configs, and broader block/mob coverage

<br>

## <img src="https://api.iconify.design/lucide/heart-handshake.svg?color=%2310B981" width="20" height="20">&nbsp; Acknowledgements & Governance

Pywer builds on the open-source Bedrock community:
- [EXBYPIXEL/Pywer](https://github.com/EXBYPIXEL/Pywer) — original MIT-licensed Pywer codebase
- [pmmp/PocketMine-MP](https://github.com/pmmp/PocketMine-MP) & [pmmp/BedrockProtocol](https://github.com/pmmp/BedrockProtocol) — protocol and gameplay references (`LGPL-3.0`)
- [pmmp/BedrockData](https://github.com/pmmp/BedrockData) — item registry data (`CC0-1.0`)
- [df-mc/dragonfly](https://github.com/df-mc/dragonfly) & [CloudburstMC/Protocol](https://github.com/CloudburstMC/Protocol) — FNV-1a block state hash convention

| Scope | Document |
| :--- | :--- |
| Original code, docs, workflows & tooling | [Apache License 2.0](LICENSE) |
| Name, logos & Mojang non-affiliation | [TRADEMARKS.md](TRADEMARKS.md) |
| Upstream baseline & third-party licenses | [NOTICE](NOTICE) · [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) · [`licenses/`](licenses/) |
| Contributing, DCO (`Signed-off-by`) & SPDX headers | [CONTRIBUTING.md](CONTRIBUTING.md) · [AGENTS.md](AGENTS.md) |
| Vulnerability disclosure & community | [SECURITY.md](SECURITY.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) |

<br>

<div align="center">

<a href="https://github.com/ManiTheFerfri/Pywer"><img src="https://shieldcn.dev/badge/GitHub-Pywer.svg?theme=emerald&mode=dark&logo=github" alt="GitHub" /></a>
<a href="https://github.com/ManiTheFerfri/Pywer/stargazers"><img src="https://shieldcn.dev/github/stars/ManiTheFerfri/Pywer.svg?theme=emerald&mode=dark" alt="Stars" /></a>
<a href="https://github.com/ManiTheFerfri/Pywer/releases"><img src="https://shieldcn.dev/badge/Releases-Latest.svg?theme=emerald&mode=dark&logo=github" alt="Releases" /></a>
<a href="https://github.com/ManiTheFerfri/Pywer/issues"><img src="https://shieldcn.dev/badge/Issues-Pywer.svg?theme=emerald&mode=dark&logo=github" alt="Issues" /></a>

</div>

<p align="center">
  <sub>Made with &nbsp;<sub><img src="https://api.iconify.design/lucide/heart.svg?color=%2310B981" width="14" height="14"></sub>&nbsp; by ManiTheFerfri · Not affiliated with Mojang AB or Microsoft</sub>
</p>
