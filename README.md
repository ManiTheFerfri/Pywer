<p align="center">
  <img src="assets/pywer-banner.png" width="800" alt="Pywer — Bedrock servers, stripped down to pure Python" />
</p>

<p align="center">
  <a href="https://github.com/ManiTheFerfri/Pywer/actions/workflows/ci.yml"><img src="https://shieldcn.dev/github/ci/ManiTheFerfri/Pywer.svg?theme=violet&mode=dark&workflow=ci.yml&branch=main&variant=outline" alt="CI Status" /></a>
  <img src="https://shieldcn.dev/badge/Python-3.10%2B.svg?theme=violet&mode=dark&logo=python&variant=outline" alt="Python 3.10+" />
  <img src="https://shieldcn.dev/badge/Bedrock-1.21.50%20%7C%20766.svg?theme=violet&mode=dark&variant=outline" alt="Bedrock 1.21.50 | Protocol 766" />
  <img src="https://shieldcn.dev/badge/Dependencies-Zero.svg?theme=violet&mode=dark&variant=outline" alt="Zero Dependencies" />
  <a href="LICENSE"><img src="https://shieldcn.dev/github/license/ManiTheFerfri/Pywer.svg?theme=violet&mode=dark&variant=outline" alt="License" /></a>
</p>

<p align="center">
  A lightweight <b>Minecraft: Bedrock Edition</b> server built strictly on the Python standard library.<br>
  No <code>pip install</code>. No native extensions. Clone, run, and join on <b>v1.21.50</b> from any laptop, VPS, or Android phone.
</p>

<br>

## Start in ten seconds

```bash
git clone https://github.com/ManiTheFerfri/Pywer.git
cd Pywer
python pywer.py
```

Open **Minecraft: Bedrock Edition `1.21.50`** and connect to UDP **`19132`**. Pywer auto-generates `server.properties` and `pywer.yml` on first launch (prefer `python -m pywer --help` to see CLI flags).

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <br>
      <b><img src="https://api.iconify.design/lucide/feather.svg?color=%23A78BFA" width="16" height="16">&nbsp; Zero external dependencies</b>
      <p>Every socket, zlib frame, cipher, and tick loop uses Python 3.10+ stdlib only. Nothing to compile, nothing to break between upgrades.</p>
    </td>
    <td width="50%" valign="top">
      <br>
      <b><img src="https://api.iconify.design/lucide/package-open.svg?color=%23A78BFA" width="16" height="16">&nbsp; In-memory <code>.pywer</code> plugins</b>
      <p>Drop AST-checked zip archives into <code>plugins/</code>. They load straight into isolated virtual namespaces with zero disk extraction and clean unload.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <br>
      <b><img src="https://api.iconify.design/lucide/box.svg?color=%23A78BFA" width="16" height="16">&nbsp; Real server internals</b>
      <p>Background chunk workers, server-authoritative 36-slot inventory, 2&times;2 / 3&times;3 crafting, 32&sup3; spatial physics, projectiles, and basic mob AI.</p>
    </td>
    <td width="50%" valign="top">
      <br>
      <b><img src="https://api.iconify.design/lucide/smartphone.svg?color=%23A78BFA" width="16" height="16">&nbsp; Desktop to pocket</b>
      <p>CI-verified on Linux (Python <code>3.10</code>&ndash;<code>3.13</code>) and Windows (<code>3.12</code>), and runs cleanly on macOS and Android Termux / Pydroid 3.</p>
    </td>
  </tr>
</table>

<br>

## From packet to world

<p align="center">
  <img src="assets/pywer-architecture.png" width="800" alt="Pywer packet-to-world pipeline" />
</p>

Incoming Bedrock datagrams flow through RakNet framing, pure-Python `ECDH P-384 / AES-256-CTR` encryption, and zlib batching before hitting a **20 TPS** tick loop. Plugins attach underneath over a 6-priority, fault-isolated event bus — so a buggy handler won't knock the server down.

<br>

## At a glance

| Area | Today in `main` |
| :--- | :--- |
| **Game Target** | Minecraft: Bedrock Edition `1.21.50` · Protocol `766` |
| **Networking** | RakNet UDP, ping/pong, ACK/NACK, `ECDH P-384` / `ES384` / `AES-256-CTR`, zlib batching |
| **World & Entities** | Chunk streaming, async worker pool, persistence, `32³` grid, arrows/snowballs, items, zombies & cows |
| **Inventory** | Server-authoritative 36-slot inventory, chests, double chests, furnaces, 2×2 & 3×3 crafting, full vanilla recipes & item NBT |
| **Survival** | Health, damage (environmental/explosions/armor/absorption), hunger/regeneration/starvation, XP orbs/levels, status effects, food & potions |
| **Extensibility** | `.pywer` packager (`tools/pywer_pack.py`), DFS dependency graph, `/` & `!` commands, tick/async scheduler |

> **Before exposing to the public internet:** Pywer runs in **offline mode** (no Mojang/Xbox login verification), its pure-Python crypto is **not constant-time**, and `.pywer` plugins run **unsandboxed** in-process. If you use `--proxy` behind WaterdogPE, always bind to `127.0.0.1` or a private interface. Read [SECURITY.md](SECURITY.md) first.

<br>

## Guides & Reference

<details>
<summary><b><img src="https://api.iconify.design/lucide/route.svg?color=%23A78BFA" width="15" height="15">&nbsp; Connect through WaterdogPE</b></summary>
<br>

Bind Pywer strictly to loopback when sitting behind a proxy:

```bash
python -m pywer 19133 --proxy --bind 127.0.0.1 --no-encryption
```

```yaml
# WaterdogPE config.yml
servers:
  pywer:
    address: 127.0.0.1:19133
online_mode: false
use_login_extras: false
```

Environment overrides: `PYWER_CONFIG_DIR`, `PYWER_BIND`, `PYWER_PROXY=1`, `PYWER_ENCRYPTION=0`.

</details>

<details>
<summary><b><img src="https://api.iconify.design/lucide/puzzle.svg?color=%23A78BFA" width="15" height="15">&nbsp; Build a <code>.pywer</code> plugin</b></summary>
<br>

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
        super().__init__(name="ping", description="Replies with pong", usage="/ping", aliases=["p"])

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

Pack and drop into `plugins/`:

```bash
python tools/pywer_pack.py MyPlugin -o plugins/MyPlugin.pywer
```

See [`examples/sample_plugin/`](examples/sample_plugin/) for a full working plugin.

</details>

<details>
<summary><b><img src="https://api.iconify.design/lucide/terminal.svg?color=%23A78BFA" width="15" height="15">&nbsp; Built-in commands</b></summary>
<br>

Works with both `/` and `!` prefixes in-game and from the console:

| Command | Aliases | What it does |
| :--- | :--- | :--- |
| `/help [page]` | `/?` | Lists registered server and plugin commands |
| `/plugins` | `/pl` | Shows loaded plugins |
| `/version` | `/ver`, `/about` | Prints Pywer version and protocol info |
| `/pos` | — | Position, rotation, ground state, and fall distance |
| `/tp <x> <y> <z>` | `/teleport` | Teleports to absolute or relative (`~`) coordinates |
| `/give <item> [n] [slot]` | — | Adds an item stack to your inventory |
| `/gamemode <mode>` | `/gm` | Changes game mode (survival/creative/adventure/spectator or 0–3) |
| `/op <player>` · `/deop <player>` | — | Grants or revokes operator status |
| `/setblock <x> <y> <z> <block>` | — | Places a block at coordinates (supports `~`) |
| `/inv` · `/blocks` · `/items` · `/tools` | — | Inspect inventory, registries, or grab wooden tools |

</details>

<details>
<summary><b><img src="https://api.iconify.design/lucide/folder-git-2.svg?color=%23A78BFA" width="15" height="15">&nbsp; Explore the codebase & run tests</b></summary>
<br>

```bash
python -m compileall -q pywer tests tools examples
python -m unittest discover tests/ -v
python tools/smoke_test_plugins.py
python tools/smoke_test_entities.py
python tools/smoke_test_inventory.py
python tools/smoke_test_load.py
python tools/pywer_pack.py examples/sample_plugin -o /tmp/SamplePlugin.pywer
```

| Path | Responsibility |
| :--- | :--- |
| `pywer/server/`, `pywer/net/`, `pywer/crypto/` | UDP server loop, 20 TPS pacing, RakNet, pure-Python crypto |
| `pywer/protocol/`, `pywer/packets/`, `pywer/data/` | Protocol 766 codecs, packet builders, `BedrockData` item table |
| `pywer/player/`, `pywer/world/`, `pywer/entity/` | Sessions, movement, inventory, crafting, chunks, physics, mobs |
| `pywer/event/`, `pywer/command/`, `pywer/plugin/`, `pywer/scheduler/` | Event bus, commands, virtual `.pywer` loader, scheduler |
| `tools/`, `tests/`, `examples/` | Packager CLI, smoke tests, 380+ unit tests, sample plugin |

</details>

<br>

## Credits & Project Docs

Built with respect for [EXBYPIXEL/Pywer](https://github.com/EXBYPIXEL/Pywer) (`MIT` baseline), [pmmp/PocketMine-MP](https://github.com/pmmp/PocketMine-MP) & [pmmp/BedrockProtocol](https://github.com/pmmp/BedrockProtocol) (`LGPL-3.0`), [pmmp/BedrockData](https://github.com/pmmp/BedrockData) (`CC0-1.0`), [df-mc/dragonfly](https://github.com/df-mc/dragonfly) (`MIT`), and [CloudburstMC/Protocol](https://github.com/CloudburstMC/Protocol) (`Apache-2.0`).

| Topic | File |
| :--- | :--- |
| License & original contributions | [LICENSE](LICENSE) (Apache-2.0) |
| Third-party attribution & bundled texts | [NOTICE](NOTICE) · [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) · [`licenses/`](licenses/) |
| Brand, logos & Mojang non-affiliation | [TRADEMARKS.md](TRADEMARKS.md) |
| Security boundaries & private reporting | [SECURITY.md](SECURITY.md) |
| Contributing, DCO & AI agent guide | [CONTRIBUTING.md](CONTRIBUTING.md) · [AGENTS.md](AGENTS.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) |

<br>

<p align="center">
  <a href="https://github.com/ManiTheFerfri/Pywer"><img src="https://shieldcn.dev/badge/GitHub-Pywer.svg?theme=violet&mode=dark&logo=github&variant=outline" alt="GitHub" /></a>
  <a href="https://github.com/ManiTheFerfri/Pywer/stargazers"><img src="https://shieldcn.dev/github/stars/ManiTheFerfri/Pywer.svg?theme=violet&mode=dark&variant=outline" alt="Stars" /></a>
  <a href="https://github.com/ManiTheFerfri/Pywer/issues"><img src="https://shieldcn.dev/badge/Issues-Pywer.svg?theme=violet&mode=dark&logo=github&variant=outline" alt="Issues" /></a>
  <a href="https://github.com/ManiTheFerfri/Pywer/releases"><img src="https://shieldcn.dev/badge/Releases-Latest.svg?theme=violet&mode=dark&logo=github&variant=outline" alt="Releases" /></a>
</p>

<p align="center">
  <sub>Maintained by <a href="https://github.com/ManiTheFerfri">ManiTheFerfri</a> &middot; Not affiliated with Mojang AB or Microsoft</sub>
</p>
