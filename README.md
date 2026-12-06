# Mesh Chess for WADAMESH

[![WADAMESH SDK](https://img.shields.io/badge/WADAMESH-Lua%20SDK%20v1-4f9df7)](https://wadamesh.com/sdk.html)
[![Lua](https://img.shields.io/badge/Lua-5.4-2c2d72)](https://www.lua.org/)
[![Size](https://img.shields.io/badge/size-57.8%20KiB%20%2F%2064%20KiB-53c06b)](#quick-specs)
[![Protocol](https://img.shields.io/badge/LoRa%20DM-MCH%3A%20protocol-39d0d8)](#wire-protocol)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

Full-rules **turn-based chess over MeshCore LoRa direct messages** (plus **offline Local Pass-and-Play**) for the **LilyGO T-Deck Plus** (`320×240`) and other [WADAMESH](https://github.com/ALLFATHER-BV/wadamesh) Lua-capable radios.

![Mesh Chess UI Preview](preview.png)

> *Simulated `320×240` T-Deck Plus screens. Every board square, piece glyph, and indicator is drawn procedurally inside `meshchess.lua` — no extra image assets are required on your device.*

---

## Features

* **Full standard chess rules:** castling (kingside & queenside, including attack-through-check and corner-rook-capture rules), en passant (including horizontal discovered-check pin rejection), pawn promotion (`Q` / `R` / `B` / `N` inline picker), pins, check, checkmate, stalemate, insufficient material, and 50-move draw rule.
* **Two play modes:**
  * **MeshCore DM (`+ DM Game`):** Asynchronous 2-player games over LoRa direct messages using compact human-readable `MCH:` packets (typically 16 bytes per move).
  * **Local Pass-and-Play (`+ Local`):** Offline 2-player games on a single radio with automatic board flipping between turns (requires zero permissions).
* **Multi-game lobby:** Up to **8 simultaneous games**, persisted automatically to `wada.fs` (`games.txt`, debounced 1.1 s writes) with seamless `wada.store` fallback on boards without `sdk_ext` (such as 2 MB Heltec V4).
* **3 ways to enter moves:**
  * **Touch:** Tap a piece to show legal move dots / capture outlines, then tap a destination square.
  * **Trackball / arrows:** Swipe or use arrow keys to move the amber cursor, press **Enter** to pick up / drop.
  * **Direct QWERTY typing:** Type UCI coordinates straight on the T-Deck keyboard (e.g. `e2e4` or `e7e8n`) and press **Enter** (`Backspace` edits, `Esc` cancels).
* **Offline catch-up & FEN sync:** Because WADAMESH delivers `app.on_message` only while the Lua app is open, if a friend’s move arrives while you’re in Chats or Map:
  1. Tap **`Sync`** to ask their radio to reply with the current board’s compact FEN, **or**
  2. Tap **`Type`** (or **`Paste MCH:`** in the Lobby) and type their move (e.g. `e7e5`) or paste the full `MCH:...` line from Chats.
* **Rate-limit resilience:** If a send hits WADAMESH’s 5-second DM floor or burst cap, the unsent packet stays queued and a **`Resend`** button appears automatically so no move is lost.

---

## Wire Protocol

All packets stay well below WADAMESH’s 180-character DM limit:

| Message | Example | Meaning |
| --- | --- | --- |
| `MCH:<id>:NEW:<w\|b>` | `MCH:183c:NEW:w` | New game invite (`w`/`b` = colour **sender** plays) |
| `MCH:<id>:MV:<uci>` | `MCH:183c:MV:e2e4` | Move in UCI format (optional 5th char `q`/`r`/`b`/`n` for promotion) |
| `MCH:<id>:RES` | `MCH:183c:RES` | Sender resigns |
| `MCH:<id>:DRW` / `DAC` / `DNO` | `MCH:183c:DRW` | Offer / accept / decline a draw |
| `MCH:<id>:REQ` | `MCH:183c:REQ` | Request opponent’s current board state (auto-replies with `FEN`) |
| `MCH:<id>:FEN:<fen>` | `MCH:183c:FEN:8/8/...` | Full compact board sync (~60–100 bytes total) |

---

## Permissions

* **Local Pass-and-Play:** **None** — works completely offline out of the box.
* **MeshCore DM mode:** On your first DM send, WADAMESH prompts to allow **`Send private messages as me`** and **`Read private messages`** (manage anytime under **Settings → App permissions**).

---

## Installation (Side-Load on T-Deck Plus)

### Option A — Over USB-C (easiest, no SD card removal)
1. Connect your T-Deck Plus to a computer running **Chrome or Edge**.
2. Open **[files.wadamesh.com](https://files.wadamesh.com/)** *(requires WADAMESH `beta_96` or newer)*.
3. Navigate to **`/meshcomod/apps/`** on your SD card *(use `/apps/` only on boards without an SD card)*.
4. Upload **`meshchess.lua`** and **`meshchess.json`**. *(Do not copy `preview.png`, `README.md`, or `LICENSE` to the device.)*
5. Open the **App Drawer** on your T-Deck Plus — **Mesh Chess** appears immediately.

### Option B — MicroSD card reader
Copy **`meshchess.lua`** and **`meshchess.json`** directly into **`/meshcomod/apps/`** on your FAT32 microSD card *(not a bare `/apps/` folder at the root of the card)*.

---

## Quick Specs

| Property | Value |
| --- | --- |
| App ID / Version | `meshchess` · `v1.0` |
| Manifest Icon | `game` |
| Source Size | `59,143 B` (`meshchess.lua`) + `177 B` (`meshchess.json`) — fits under `65,536 B` `kMaxSrc` |
| Persistence | Up to 8 games in `wada.fs` (`games.txt`) with `wada.store` fallback |
| Peak Lua Opcodes | `~35,500 / 100,000` per callback (verified under Lua 5.4) |
| Target Displays | T-Deck Plus `320×240` landscape + adaptive portrait / larger WADAMESH boards & e-paper |

---

## Repository Layout

```text
wadamesh-meshchess/
├── meshchess.lua     # Single-file WADAMESH Lua 5.4 app (copy to device)
├── meshchess.json    # One-line WADAMESH manifest (copy to device)
├── preview.png       # Simulated UI contact sheet (docs only)
├── README.md
└── LICENSE           # GNU GPL v3.0
```

---

## Submitting to the Official WADAMESH App Store

1. Fork [`ALLFATHER-BV/wadamesh`](https://github.com/ALLFATHER-BV/wadamesh).
2. Copy `meshchess.lua` and `meshchess.json` to `deploy/apps/meshchess/1.0/`.
3. Add the entry to `deploy/apps/apps.json` and open a pull request:

```json
{"id":"meshchess","name":"Mesh Chess","ver":"1.0","desc":"Turn-based chess over MeshCore direct messages or local pass-and-play, with full rules and board sync.","icon":"game"}
```

---

## License

Released under the **GNU General Public License v3.0** — see [LICENSE](LICENSE).
