# Vale

[![Licence: GPL-3.0-or-later](https://img.shields.io/badge/licence-GPL--3.0--or--later-blue.svg)](LICENSE)
![Language: Rust](https://img.shields.io/badge/language-Rust-orange.svg)
![Protocol: 1.12.1 (5875)](https://img.shields.io/badge/protocol-1.12.1%20(5875)-lightgrey.svg)

Vale is a game client and world editor for 1.12.1 (build 5875), written from
scratch in Rust. It connects to a [vmangos](https://github.com/vmangos/core)
server.

The repository contains source code only; you need your own 1.12.1 client
data to run it. See [Legal](#legal).

| Program | What it is |
|---|---|
| `vale-client` | The game client. Bevy renderer, with the game's own FrameXML and Lua running in embedded Lua 5.1. Addons are supported. |
| `vale-ide` | Vale IDE, the world editor, built on the client's renderer. Terrain, textures, liquids, doodads and WMOs, maps, DBCs, asset import (PNG to BLP, glTF to M2) and the world database. In-editor playtesting, patch publishing for client and server, and multi-user editing over LAN. See [EDITOR.md](EDITOR.md) for a complete guide - currently only supports [vmangos](https://github.com/vmangos/core) for server features. |
| `vale` | Command-line tool for inspecting game data and testing against a server. Run it with an unknown subcommand to list the subcommands. |

Vale is under active development. About 280 of the 441 inbound opcodes are
handled. The auction house, battlegrounds, the Meeting Stone, GM tickets,
cinematics and macros are not implemented yet.

## Setup

### Requirements

- [Rust](https://rustup.rs/)
- a 1.12.1 client, for its MPQs
- a running vmangos server and an account on it

### Build

```powershell
cargo build --release          # target\release\vale-client.exe, vale-ide.exe, vale.exe
cargo build --profile dist     # the same with thin LTO, for distribution
```

### Client

Vale has no config of its own. It uses the install's existing `realmlist.wtf`,
`WTF\Config.wtf` and the rest of `WTF\`.

1. Copy `vale-client.exe` into the 1.12.1 install folder, beside the game
   `.exe`. Or run it from this repository with the MPQs in `Data\`, or point
   `VALE_GAMEDATA` at a `Data\` folder.
2. Set your server in `realmlist.wtf` as usual.
3. Run `vale-client.exe` and log in.

Addons in `Interface\AddOns\` and their SavedVariables work as normal. Default
key bindings; F4 opens the debug window and F12 takes a screenshot.

### Vale IDE

See [EDITOR.md](EDITOR.md) for a complete guide.

Steps 1 to 3 cover map and DBC editing and publishing. Steps 4 and 5 connect
the editor to your server.

1. Copy `vale-ide.exe` into the 1.12.1 install folder, beside the game `.exe`.
   Or run it from this repository with the MPQs in `Data\`, or point
   `VALE_GAMEDATA` at a `Data\` folder.
2. Set your server in `realmlist.wtf` for playtesting (Ctrl+P).
3. Run `vale-ide.exe`. It opens Azeroth on the last project, or on a new one
   named `default`. Projects are saved under `Edit\<project>\` in the install
   folder.

   ```powershell
   vale-ide.exe                                 # Azeroth, last project
   vale-ide.exe Kalimdor --at 1600,-4400        # a map and a position
   vale-ide.exe --project <name>                # open or create a project
   ```

4. In Project > Settings…, set "mangosd.conf" to your vmangos folder (or the
   conf itself) and press "Test". The editor takes the world DB connection and
   the server's `DataDir` from it. This enables world DB editing (spawns,
   templates, quests, loot, gossip and the rest), "Apply on save", DBC
   deployment to the server, and the navmesh overlay.
5. Optional, to rebuild the server's maps, vmaps and mmaps for edited terrain:
   build the vmangos map extractors in Release from the `extractors` branch of
   [adonikaner/core](https://github.com/adonikaner/core/tree/extractors), which
   adds per-map and per-tile extraction. In Settings…, set "vmangos tools" to
   their folder. "Regenerate Changed Tiles" in the Server panel then rebuilds
   the changed tiles; restart the server afterwards.

The settings in steps 4 and 5 are kept per machine in `Edit\server.txt`.
`VALE_MANGOSD` or `VALE_WORLDDB` overrides "mangosd.conf", and
`VALE_VMANGOS_TOOLS` overrides "vmangos tools".

#### How the editor works

- **Projects.** The game's MPQs are never modified. Edited files are stored
  loose under `Edit\<project>\project\` at their MPQ paths, and override the
  archives in the editor and in playtests. Full undo, an edit log with author
  and timestamp, and changelists that can be reverted.
- **Server changes.** With "Apply on save" on, saving applies the project's
  world DB changes and sends `.reload` where supported. Edited DBCs the server
  reads are copied into the configured server's `DataDir`, and regenerated map
  tiles are put there automatically. The server's original files and rows are
  backed up, and can be restored from the Server panel (includes DBCs,
  auto-applied database edits, map files, etc).
- **Playtest.** Ctrl+P saves and logs in to the server in-editor. Ctrl+E shows
  the editor's panels over the game (some, e.g. the Spell editor), and Ctrl+S
  applies table changes to the running game.
- **Publish.** "Publish…" in the Project menu writes a patch to
  `Edit\<project>\publish\<name>\` without applying any edits to the server.
  The patch holds a client `Patch-<X>.MPQ`, the server's DBCs and map, vmap and
  mmap tiles, an SQL migration for database changes, and a `README.txt` that
  outlines where each file goes. "Write Migration" in the Server panel writes
  the database changes as a vmangos migration on its own.
- **Shared sessions.** Multi-user editing over LAN. Every editor needs the same
  build and the same MPQs. One editor hosts with "Session…" on the top bar or
  `--host <port>` (default 7878), and the others join its address.
  `vale-ide --depot` runs a headless host.

## Repository layout

| Crate | Contents |
|---|---|
| `crates/protocol/` | Logon, world session, object manager, movement and gameplay packets. |
| `crates/assets/` | File format parsers (ADT, WDT, M2, WMO, BLP, DBC, FrameXML) and the game rules they encode. |
| `crates/config/` | The install folder: `realmlist.wtf`, `WTF\Config.wtf`, `Data\`. |
| `crates/api/` | The interface API the client implements, as data. |
| `crates/client/` | `vale-client`. |
| `crates/edit/` | The editing model: lossless ADT editing, edit operations, undo, projects. |
| `crates/mangos/` | vmangos world database tables, and the SQL an edit produces. |
| `crates/collab/` | Shared editing sessions. |
| `crates/editor/` | `vale-ide`. |
| `crates/cli/` | `vale`. |

Run the tests with `cargo test --workspace`.

## Legal

Vale is an unofficial, independent project. It is not affiliated with, endorsed
by or connected to the publisher of any game. All
trademarks are the property of their respective owners and are used here only
to describe compatibility.

Vale is not for profit in any way. It is free, it is not sold, and it makes no
money from advertising, paid features or anything else.

This repository contains original source code, licensed under the GNU GPL,
version 3 or later (see [Licence](#licence)). It does not contain, and cannot
be made to contain:

- client data archives, or any file inside them
- game art, models, textures, sounds, music, data tables or interface files
- any proprietary source code, or any part of the client binary
- any account, realm or server data

To run Vale you must supply your own copy of client data. The data is read at
run time from a directory you choose; nothing is copied into this repository or
redistributed by it.

Vale has no code path to any official or retail service, and it does not
circumvent any technical protection measure, digital rights management or
subscription check. It implements the 1.12.1 logon handshake (SRP6) as the
open-source vmangos server implements it.

The project exists for interoperability research, file-format documentation
and preservation of an old network protocol and file format family. You are
responsible for your use of it, including compliance with the licence covering
any game data you own, and with the law where you live. The software is
provided without warranty of any kind.

## Licence

Copyright (C) 2026 the Vale contributors.

Vale is free software: you can redistribute it and/or modify it under the
terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version. The full text is in [LICENSE](LICENSE). It covers the source code in
this repository and nothing else.

Vale is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE. See the GNU General Public License for more details.

The protocol constants follow [vmangos](https://github.com/vmangos/core), which
is licensed under the GNU GPL, version 2 or later.
