# In game tests

Pytest suite driven through the [Remote plugin](../../remote). It runs on an
isolated headless client, so it never touches the game you play with, and it can
run while other test clients are up. This file is about the offline rig; the
dedicated server rig under `ds/` and the lobby rig under `lobby/` are described in
[Docs/TESTING.md](../Docs/TESTING.md).

## One time setup

The Remote plugin repo has to sit next to this one (`se1/plugins/remote`): the rig
imports its Python client and copies its Earth test world. The game's own
`~/.config/SpaceEngineers/SpaceEngineers.cfg` seeds the client's config on the first
run, with experimental mode switched on.
The grid tests need two Remote fixes from CometWorks/remote#28 (`grid_close` through
the player's close request, the target endpoint naming armor blocks), which are on
its main branch. The terminal tests read programs with Remote's `GetProgram` call op
(`get_pb_program`), also on its main branch. Every world load waits for the `ready`
field of Remote's game state, from CometWorks/remote#32. The grid history dialog and
load menu tests read table rows and click rows and headers through the table API of
CometWorks/remote#41 (Remote 1.1.0). The symmetry tests set the planes and the symmetry switch through the
`SetSymmetry` call op and the `cubeBuilderUseSymmetry` game option of
CometWorks/remote#43.

A Pulsar folder of its own, with only the Remote and Undo dev folders enabled:

```bash
~/ws/se/testing/pulsar-dev-instances/new-pulsar-instance.sh ~/.se-test/undo
cp -p ~/.se-test/undo/Interim.bin ~/.se-test/undo/UndoInterim.bin
```

In the instance's `Legacy` folder, register this repo as a `LocalPlugin`
(file `Undo.xml`) next to `remote`. Pulsar 2.5 uses `sources.xml` and earlier
versions use `Sources/sources.xml`. The rig edits the nested path, so check that
it links to the active file when using a migrated instance.

Enable only `remote` and `AC284074-A676-4930-B47A-F30450988608` in
`Profiles/Current.xml`. Pulsar 2.5 saves one `<Plugin Id="remote" />` per entry under
`Plugins`. The rig writes the older `DevFolder` list, which Pulsar still reads
when the new list is absent.

The renamed launcher keeps the client out of reach of anything that stops
`Interim.bin` by name.

That folder is client slot 0. Further slots (`UNDO_SLOT=1`, `2`, ...) are cloned from
it on first use into `~/.se-test/undo-s<N>`, with user data in
`~/.se-test/undo-s<N>-data` and Remote port `24180 + N`, so several test files can
run at the same time.

## Running

Every test file is a session of its own: it starts a client, loads a fresh copy of
the test world, and stops the client at the end. No file depends on another.

```bash
uv run python tests/run_pieces.py
```

runs all of them, six clients at a time by default, in about six minutes.
`--jobs N` changes the number of clients. A client is only started while that leaves
16 GB of RAM available (`--min-free-gb`), counting about 6 GB per client.

```bash
uv run python tests/run_pieces.py terminal survival
```

runs pieces by name, and a file can be run directly, on slot 0 or another slot:

```bash
UNDO_SLOT=3 uv run pytest tests/test_terminal.py
```

Plain `uv run pytest` runs the files one after the other on one slot, which takes
about 27 minutes.

| File | What it covers |
|---|---|
| `test_build_context.py` | build, raze, referenced blocks, splits, paint, tree option, displaced vanilla keys, the 200 node limit |
| `test_builder_input.py` | the cube builder with real mouse input: place, remove, a line with Ctrl and a drag, rotated blocks, paint one block, repaint the grid |
| `test_symmetry.py` | the cube builder with symmetry: one, two and three planes, even and odd, on the station and a small grid plate; a block on a plane, taken mirror cells, mirrored variants and orientations, single and area removal, lines and areas, paint, a later change to one copy |
| `test_symmetry_warnings.py` | the red warnings after a symmetry edit: quiet when every copy was placed, painted and removed, for a block on a plane and for a mirrored variant; a taken mirror cell, a copy that is not there to paint or remove, and a removal that splits the grid warn once each; no warning without symmetry |
| `test_symmetry_warnings_off.py` | the same taken cell and split with both warning options off: quiet |
| `test_edit_guards.py` | the two checks before an edit, both on: edits that pass go through; a taken mirror cell stops a placement, a missing copy stops a paint and a removal, nothing changes; the split question keeps the bridge on No and removes it on Yes, with and without symmetry, no warning after it |
| `test_grid_ops.py` | paste, delete, Ctrl-Delete, Ctrl-X, paste into a grid, new grid from one block |
| `test_grid_store.py` | retention, the budget question (Yes, No, Escape), the grid history dialog |
| `test_store_policy.py` | "always raise" for oversized backups, the dialog's Paste, Delete and Close buttons |
| `test_paint_replacer.py` | the Paint Replacer plugin through the API: a replacement on the aimed grid, on all subgrids and a flood fill each one step, exact paint back on undo, the snapshot it takes |
| `test_paint_replacer_symmetry.py` | the same replacements with symmetry planes on the wall, one plane to three, even and odd, one mirroring the aimed block onto a block of another paint: one step each, exact paint back on undo |
| `test_paint_budget.py` | the undo of a repaint of 1520 blocks under 1520 neon tubes, a request per block: spread over frames, the game survives, exact paint back |
| `test_snapshots.py` | snapshots before edits: the first edit, none within the interval (3 s here), one after a pause, the per grid limit, the dialog's Restore and its undo and redo, a 4096 block grid |
| `test_history.py` | the default linear history, both ends, fast key presses, HUD text, mixed steps, a chain of steps across a deleted and restored grid, undo from a seat |
| `test_corner_cases.py` | damage, damaged and switched off blocks, a removal that leaves four parts, cargo with items, multi cell blocks, a two grid blueprint, a deleted ship, keys under another screen |
| `test_block_links.py` | every block of a rig full of toolbars, block lists, bound cameras and groups removed and restored, compared through the saved world; inventory; redo of a placement; a restore with something in the way |
| `test_spilled_items.py` | a container with items removed and restored in a world without temporary containers |
| `test_mechanical.py` | rotor, hinge and piston bases removed and restored with their subgrids, the top part removed, a rotor on a moving ship, undo of placing a rotor |
| `test_terminal.py` | checkbox, slider, names, text box, a program saved from the PB editor |
| `test_terminal_more.py` | value kinds, toolbar actions, multi selection, coalescing, programs through the mod API, a running program, steps whose block is gone |
| `test_terminal_endurance.py` | a combobox, and more slider changes than the 30 after which the recording used to stop (SE1-0079) |
| `test_text_context.py` | text boxes of the toolbar config and chat screens |
| `test_options.py` | the option switches: other keys, small limits, full state off, recording only in the terminal, no HUD text, no history in the save, "never store", another storage folder |
| `test_contexts_off.py` | all contexts disabled, vanilla keys back |
| `test_world_save.py` | save, backups, Save As, restore through the load menu |
| `test_persistence_edge.py` | both histories after a load, redo from the grid store, a corrupt or foreign history file, another world, a grid missing from the save |
| `test_survival.py` | survival: off without creative tools, the history waits for them |

A file sets the plugin options of its client with a module level `UNDO_CONFIG`
dict, merged over `rig.UNDO_CONFIG`; `None` puts an option back to its default.
`WORLD_SETTINGS` changes session settings of its test world the same way, and
`EXTRA_GRIDS(position, forward, up)` returns the XML of more grids to put into it.
`PLUGINS` lists more plugins to load from their working copies, like
`(rig.PAINT_REPLACER,)`; the dedicated server and lobby rigs load them on their
clients too. A dedicated server file sets the companion's options with
`SERVER_UNDO_CONFIG`.

## What a run does

Each file copies the Remote suite's Earth world into its slot's user data folder,
turns it into a creative world with trash removal off, unsupported stations and copy
and paste on, and injects a test station 300 m above the player, the links rig 60 m above
that and a small ship far out in space. The station carries a turret controller and a programmable block,
whose terminals the tests open with F; scripts are enabled. The grid store of the
previous run is removed.
The tests that need a line of sight teleport the character onto the free edge of the
station, since the player spawns inside the Earth base with a wall in every direction.
The rig writes `Remote.cfg` and `Storage/Undo.cfg` (status file, tree option, debug
log, a grid store budget of 1 MB per world) before it starts the client.

The clients are headless, offline (`--no-steam`), 1280x720, lowest quality, audio
off. Rendering stays on: the cube builder and the terminal need a camera. Headless
rendering runs on the Mesa driver of the integrated GPU; the NVIDIA driver cannot
present to an offscreen surface (Remote's `Docs/CommandLineOptions.md`).

No test looks at a picture. Every assertion reads the Remote API, the plugin's status
file (`<user data>/Undo/status.json`, written after every history change) or files
on disk. What the plugin logged during each test, the steps it recorded and each
undo and redo notification, is copied to `tests/artifacts/<test file>.log`; the
pytest output of `run_pieces.py` is in `tests/artifacts/logs/`.

`rig.py` prepares the worlds and runs the client, `harness.py` has what the tests
use to look at the game and to drive it, `conftest.py` starts the client per file.

`UNDO_KEEP=1` leaves the client running, `UNDO_ATTACH=1` reuses it on the next
run of the same file. `UNDO_WINDOWED=1` starts it with a real window, for checks done
by hand, and `UNDO_EXTRA_ARGS` adds launcher options.

## Windows

The rigs also run on Windows with Pulsar Legacy (.NET Framework 4.8) or Interim. The
Windows parts switch on by platform; nothing changes on Linux. Run them from Git Bash
or PowerShell with `uv run`, and set these environment variables as needed:

| Variable | Meaning |
| --- | --- |
| `UNDO_REMOTE_REPO` | The Remote plugin repo, if it is not next to this one |
| `UNDO_PAINT_REPLACER_REPO` | The Paint Replacer plugin repo, if it is not next to this one |
| `UNDO_LAUNCHER` | Launcher exe in the Pulsar folder, default `Legacy.exe` |
| `UNDO_PULSAR_DATA` | The Pulsar data folder next to the launcher, `Legacy` (default) or `Interim` |
| `UNDO_GAME_CFG` | The `SpaceEngineers.cfg` that seeds the client, default `%APPDATA%\SpaceEngineers\SpaceEngineers.cfg` |
| `UNDO_HIDE_WINDOW_SCRIPT` | A PowerShell script taking `-ProcessId`, run after the launch to move the client window off the desktop |

Differences from Linux:

- The set up above is the same, with a Pulsar folder made by hand and the launcher
  copied to the name in `UNDO_LAUNCHER`. `~` is your user profile folder.
- There is no `--headless`; the client opens a real window (set to 1280x720). Use
  `UNDO_HIDE_WINDOW_SCRIPT` to keep it out of the way.
- Processes are found by command line and stopped with `taskkill`. Windows has no
  graceful stop for Magnetar, so the restart test saves with `!save` first.
- The wait helpers retry when the game still holds a file open (a sharing violation
  during a save) instead of failing.

The dedicated server rig (`ds/`) also takes:

| Variable | Meaning |
| --- | --- |
| `UNDO_MAGNETAR_DIR` | The Magnetar folder holding the exe |
| `UNDO_MAGNETAR_EXE` | `MagnetarLegacy.exe` or `MagnetarInterim.exe` |
| `UNDO_MAGNETAR_TEMPLATE` | The Magnetar instance whose plugin sources the server copies |
| `UNDO_DS_CONFIG_TEMPLATE` | The `SpaceEngineers-Dedicated.cfg` to start from |
| `UNDO_MP_LAUNCHER` | Launcher exe of the multiplayer client |
| `UNDO_MP_CLIENT_ID` | Steam id of the client when it joins over Steam |
| `UNDO_DIRECT_TRANSPORT` | `0` joins over Steam networking (`+connect`), which the .NET Framework loaders need; DirectTransport is .NET only |
| `UNDO_STEAM` | `1` keeps Steam enabled in the client, needed with `UNDO_DIRECT_TRANSPORT=0` |
| `UNDO_STEAM_CONNECT` | `host:port` for `+connect`, default `127.0.0.1:<server port>` |

Over Steam the client is the Steam account's own id, so `UNDO_MP_CLIENT_ID` has to be
that id for the admin and creative tools steps. On Interim with DirectTransport the
`--client-id` option is ignored on Windows, see SE1-0170; the client runs as
1234567891011 and `UNDO_MP_CLIENT_ID=1234567891011` matches it.
