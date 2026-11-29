# Vale

[![Licence: GPL-3.0-or-later](https://img.shields.io/badge/licence-GPL--3.0--or--later-blue.svg)](LICENSE)
![Language: Rust](https://img.shields.io/badge/language-Rust-orange.svg)
![Protocol: 1.12.1 (5875)](https://img.shields.io/badge/protocol-1.12.1%20(5875)-lightgrey.svg)

Vale is a game client and world editor for the 1.12.1 (build 5875) protocol,
written from scratch in Rust. It connects to a [vmangos](https://github.com/vmangos/core)
server, which does all gameplay simulation.

The repository contains source code only. To run Vale you need your own copy
of the 1.12.1 client data. See [Legal](#legal).

| Program | What it is |
|---|---|
| `vale-client` | The game client. A Bevy renderer for the world, units and spell effects, with the game's own interface XML and Lua running in embedded Lua 5.1, addons included. |
| `vale-ide` | Vale IDE, the world editor. The client's renderer with a free camera and tools for terrain, textures, water, models and buildings, maps, DBC tables, imported assets and the server's world database. It playtests in place and publishes patches for the client and the server. Several editors can share one project over a local network. [EDITOR.md](EDITOR.md) is its manual. |
| `vale` | A command-line tool that inspects the game data and talks to a server without opening a window. Run it with an unknown subcommand to list the subcommands. |

Vale is under active development. About 280 of the 441 inbound opcodes are
handled; the auction house, battlegrounds, the meeting stone, GM tickets,
cinematics and macros are not implemented yet.

## Setup

### Requirements

- [Rust](https://rustup.rs/)
- a 1.12.1 client install, for its `Data\` archives
- a running vmangos server and an account on it

### Build

```powershell
cargo build --release          # target\release\vale-client.exe, vale-ide.exe, vale.exe
cargo build --profile dist     # the same with link-time optimisation, for distribution
```

### Client

Vale has no configuration file of its own. It reads and writes the files a
1.12.1 install already has, in the same places and formats.

1. Copy `vale-client.exe` into the 1.12.1 install folder, beside the game `.exe`.
   Alternatively, run it from this repository and put the archives in `Data\`,
   or set `VALE_GAMEDATA` to the `Data\` folder.
2. The server is read from `realmlist.wtf` (`set realmlist <address>`).
3. Run `vale-client.exe` and log in.

Addons in `Interface\AddOns\` load, with their saved variables under `WTF\`.
The keys are the game's defaults. F4 opens the debug window, and F12 saves a
screenshot.

### Vale IDE

See [EDITOR.md](EDITOR.md) for more exhaustive information on how to use the editor.

Steps 1 to 3 are enough to edit map files and DBC tables and to publish
patches. Steps 4 and 5 connect the editor to the server.

1. Copy `vale-ide.exe` into the 1.12.1 install folder, beside the game `.exe`.
   Alternatively, run it from this repository and put the archives in `Data\`,
   or set `VALE_GAMEDATA` to the `Data\` folder.
2. For playtesting (Ctrl+P), the server is read from `realmlist.wtf`
   (`set realmlist <address>`), as for the client.
3. Run `vale-ide.exe`. It opens Azeroth on the last project, or on a new one
   named `default`. Projects are saved under `Edit\<project>\` in the install
   folder.

   ```powershell
   vale-ide.exe                                 # Azeroth, last project
   vale-ide.exe Kalimdor --at 1600,-4400        # a map and a position
   vale-ide.exe --project <name>                # open or create a project
   ```

4. Point the editor at the vmangos server. In the Project menu, open
   "Settings…" and set "mangosd.conf" to the vmangos folder or to its
   `mangosd.conf`. "Test" checks the connection. The editor reads the world
   database connection and the server's `DataDir` from that file. This enables
   the server content workspaces (spawns, templates, quests, loot, gossip and
   the other world database tables), "Apply on save", the copying of edited
   DBC files to the server, and the navmesh overlay.
5. Optional, to rebuild the server's map, vmap and mmap tiles for edited
   terrain: build the vmangos map extractors in Release from the `extractors`
   branch of [adonikaner/core](https://github.com/adonikaner/core/tree/extractors),
   which can extract one map or tile at a time. In "Settings…", set "vmangos
   tools" to their folder. "Regenerate Changed Tiles" in the Server panel then
   rebuilds the tiles; restart the server afterwards.

The settings in steps 4 and 5 are kept per machine in `Edit\server.txt`.
`VALE_MANGOSD` or `VALE_WORLDDB` overrides "mangosd.conf", and
`VALE_VMANGOS_TOOLS` overrides "vmangos tools".

#### How the editor works

- **Projects.** The game's archives are never modified. A project keeps every
  file it edits under `Edit\<project>\project\`, at the file's own path inside
  the archives, and the editor and its playtests read those files in place of
  the originals. Edits can be undone, and every edit is logged with its author
  and time. Edits are grouped into changelists, and any changelist can be
  reverted.
- **Server changes.** With "Apply on save" on, saving writes the project's
  world database rows to the server and sends `.reload` where the server
  supports it. Before applying, the editor records the rows it replaces, so
  "Restore" in the Server panel puts the database back. Edited DBC files the
  server reads are copied into the configured server's `DataDir`, 
  and regenerated map tiles are put there automatically. The server's original files 
  are backed up, and the originals can be restored via 'Revert' in the Server panel (includes DBCs, database SQL edits that were auto-applied, map files, etc).
- **Playtest.** Ctrl+P saves and logs in with the client inside the editor.
  Ctrl+E shows the editor's panels over the game (some - ie. Spell editor), and Ctrl+S applies table
  changes to the running game.
- **Publish.** "Publish…" in the Project menu writes a patch to
  `Edit\<project>\publish\<name>\` without applying any edits to the server. The
  patch holds a client `Patch-<X>.MPQ`, the server's DBC files and map, vmap
  and mmap tiles, an SQL migration for database changes, and a `README.txt` that
  outlines where each file goes. "Write Migration" in the Server panel writes the
  database changes as a vmangos migration.
- **Shared sessions.** Several editors on a local network can work on one
  project at once. Every editor needs the same build and the same `Data\`
  archives. One editor hosts with "Session…" on the top bar, or with
  `--host <port>` (default 7878), and the others join its address.
  `vale-ide --depot` hosts a session with no window.

## Repository layout

| Crate | Contents |
|---|---|
| `crates/protocol/` | Logon, world session, object manager, movement and gameplay packets. |
| `crates/assets/` | The data file parsers and the game rules they encode. |
| `crates/config/` | The install folder: `realmlist.wtf`, `WTF\Config.wtf`, `Data\`. |
| `crates/api/` | The interface API the client implements, as data. |
| `crates/client/` | `vale-client`. |
| `crates/edit/` | The editing model: terrain files, edit operations, undo, projects. |
| `crates/mangos/` | The server's world database tables, and the SQL an edit produces. |
| `crates/collab/` | Shared editing sessions. |
| `crates/editor/` | `vale-ide`. |
| `crates/cli/` | `vale`. |

`cargo test --workspace` runs the tests.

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
