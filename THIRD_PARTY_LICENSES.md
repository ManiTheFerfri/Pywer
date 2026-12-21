# Third-Party Licenses & Attribution Inventory

New original code authored for `ManiTheFerfri/Pywer` is licensed under the [Apache License 2.0](LICENSE) (including its explicit patent grant). Inherited baseline code from `EXBYPIXEL/Pywer` remains attributed under its original MIT License, and ported or derived protocol/gameplay portions remain subject to their respective upstream licenses below.

> **Zero External Runtime Dependencies:** Pywer's runtime (`pywer/`) imports only the **Python 3.10+ standard library**. It ships no vendored third-party binaries or PyPI runtime packages.

---

## 1. Upstream Codebase

| Component | Baseline Ref | License | License File / Notes |
|---|---|---|---|
| **EXBYPIXEL/Pywer** | `3ed9ef77f75e8cacdb56914852aacc431f619dde` (MIT baseline) | `MIT` | [pywer-upstream-MIT.txt](licenses/pywer-upstream-MIT.txt) — `Copyright (c) 2026 Pywer Contributors` ([EXBYPIXEL/Pywer](https://github.com/EXBYPIXEL/Pywer)) |

---

## 2. Ported Logic, Protocol Definitions & Generated Data

| Component | Version / Reference | License | Affected Files & Notes |
|---|---|---|---|
| **PocketMine-MP** | `5.22.0` / `5.23.3` | `LGPL-3.0` | [pmmp/PocketMine-MP](https://github.com/pmmp/PocketMine-MP). Referenced or ported in `pywer/player/movement.py` (marked as a 5.22.0 port), `pywer/player/containers.py`, `pywer/player/inventory.py`, `pywer/player/inventory_manager.py`, `pywer/player/prediction.py`, `pywer/player/session.py`, `pywer/packets/abilities.py`, `pywer/packets/entity.py`, `pywer/world/blocks.py`, `pywer/server/server.py`, and `pywer/protocol/inventory.py`. Texts: [LGPL-3.0.txt](licenses/LGPL-3.0.txt), [GPL-3.0.txt](licenses/GPL-3.0.txt). |
| **BedrockProtocol** | `35.0.3` (`1.21.50` / protocol `766`) | `LGPL-3.0` | [pmmp/BedrockProtocol](https://github.com/pmmp/BedrockProtocol). Packet ID/name map in `pywer/protocol/names.py` and inventory subset in `pywer/protocol/inventory.py`. Texts: [LGPL-3.0.txt](licenses/LGPL-3.0.txt), [GPL-3.0.txt](licenses/GPL-3.0.txt). |
| **BedrockData** | `2.15.0+bedrock-1.21.50` | `CC0-1.0` | [pmmp/BedrockData](https://github.com/pmmp/BedrockData). `pywer/data/item_table.py` generated from `required_item_list.json`. Text: [CC0-1.0.txt](licenses/CC0-1.0.txt). |

### LGPL-3.0 Compliance Note
- Pywer is distributed in readable Python source form alongside this repository's [NOTICE](NOTICE), [LGPL-3.0.txt](licenses/LGPL-3.0.txt), and [GPL-3.0.txt](licenses/GPL-3.0.txt).
- Portions derived from `pmmp/PocketMine-MP` or `pmmp/BedrockProtocol` remain covered by **LGPL-3.0**; downstream redistributors must preserve those notices and make corresponding modified source available where LGPL-3.0 applies.
- When contributing new code, avoid pasting copyleft code verbatim without documenting its source, license, and file scope here and in [NOTICE](NOTICE).

---

## 3. Algorithm & Interoperability References (No Code Bundled)

| Component | License | Role in Pywer |
|---|---|---|
| **Dragonfly** ([df-mc/dragonfly](https://github.com/df-mc/dragonfly)) | `MIT` | FNV-1a network block state hash convention referenced in `pywer/util/nbt.py`. Text: [dragonfly-MIT.txt](licenses/dragonfly-MIT.txt). |
| **CloudburstMC Protocol** ([CloudburstMC/Protocol](https://github.com/CloudburstMC/Protocol)) | `Apache-2.0` | FNV-1a network block state hash convention referenced in `pywer/util/nbt.py`. Text: [LICENSE](LICENSE). |
| **WaterdogPE** ([WaterdogPE/WaterdogPE](https://github.com/WaterdogPE/WaterdogPE)) | Interop only | Optional proxy mode (`--proxy` / `PYWER_PROXY=1`) reads `Waterdog_IP` and `Waterdog_XUID` fields in `pywer/protocol/login.py`. |

---

## 4. Runtime & Packaging Dependencies

| Component | Version | License | Scope |
|---|---|---|---|
| **Python Standard Library** | `>=3.10` | `PSF-2.0` | Sole runtime dependency (`socket`, `select`, `zlib`, `hashlib`, `importlib`, `concurrent.futures`, `struct`, `json`, etc.) |
| **`setuptools`** | `>=61.0` | `MIT` | Build backend only (declared in `pyproject.toml`; not needed to run `python pywer.py` or `python -m pywer`) |
