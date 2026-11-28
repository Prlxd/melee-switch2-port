# Melee (Switch 2 Port)

Super Smash Bros. Melee running natively on Switch 2 under [kaiHEN](https://github.com/ouncebrew/kaihen), with 20XX Tournament Edition built in
and online play through Slippi.
Based on [melee-unlocked](https://github.com/hero88go/melee-unlocked).

![The game picker](docs/picker.png)

**Status: beta (v0.9.5).** Slippi Online is new and still being tested: see [Slippi Online](#slippi-online).

## You must supply your own game

This download contains **no game data**. You need your own copy of:

- **Super Smash Bros. Melee, NTSC-U, version 1.02**, as an `.iso` file

Other regions and versions (PAL, 1.00, 1.01) are not supported. Do not ask for the ISO here.

## Install

1. Create the folder `sdmc:/switch/melee/` on your SD card.
2. Download `melee-switch2-port.nro` from the [Releases](../../releases) page and copy it into that folder.
3. Copy your Melee 1.02 NTSC ISO into the same folder, so you have:

   ```
   sdmc:/
   └── switch/
       └── melee/
           ├── melee-switch2-port.nro
           └── Super Smash Bros. Melee (v1.02 NTSC).iso
   ```

   Everything the port keeps (settings, memory card, logs, textures, shaders, Slippi login and replays)
   goes in this folder too.

4. Start it from the homebrew menu.

**Updating from an older version:** older versions used `sdmc:/melee/` (or `sdmc:/switch/melee-switch2-port/`).
Put the new NRO in `sdmc:/switch/melee/` and start it once: it moves your ISO, settings, memory card and
everything else from the old folder into the new one, and removes the old folder if nothing is left in it.
Delete the old NRO afterwards.

## First launch: "Preparing graphics"

The port comes with a list of about 2,800 shaders, recorded on a Switch 2 by playing every character on
every VS stage with every item. The first launch builds all of them before the game starts, behind a
**"Preparing graphics"** screen with a progress bar. This takes **a minute or two**, once.

Later launches show **"Loading graphics"** for about 15 seconds while the built shaders load. Matches then
run without shader stutter. A rare effect the list missed may still hitch once, the first time it appears.

The graphics driver also finishes each shader the first time it is drawn with, which on a new install can
cause a short pause at a match's "Ready... GO!". The menus do this work in the background (a little each
frame, keeping 60 fps), and the driver keeps the result on the SD card, so the pause goes away after the
first few sessions.

The built shaders are kept on the SD card (`sdmc:/config/ouncevk/shader-cache` and
`sdmc:/switch/melee/shader-cache`). Deleting them is safe; the next launch builds them
again. Changing the resolution (`scale`) builds them once more for the new resolution.

## Choosing a game

The first start shows a picker with three choices:

| | |
|---|---|
| **Super Smash Bros. Melee** | The original game |
| **20XX Tournament Edition** | Tournament settings and 20XX CPUs |
| **Slippi Online** | Online play with a Slippi account (Slippi's menus, matchmaking and rollback) |

- **A** starts the highlighted game and makes it your default.
- **Y** starts it this once.
- **X** opens the options (rumble, tap jump, resolution, custom textures, Slippi replays, button controls). Changes are saved as you make them.
- After you set a default it starts straight away. To get the picker back, **press L just after launching**.

20XX Tournament Edition needs no extra files. Its settings are in **VS Mode > Tournament Melee**.

## Slippi Online

The **Slippi Online** choice plays online through [Slippi](https://slippi.gg): Unranked and Direct
matchmaking with rollback netcode, against players on Slippi Dolphin (PC) or on another Switch 2.

> **Note:** going online under kaiHEN means the console connects to the internet. Use 90DNS (or a
> similar block of Nintendo's servers) as you would for any online homebrew; this carries some risk.

**Logging in.** The port uses the login of the Slippi Launcher on your PC:

1. Log in once with the Slippi Launcher on a PC (or use a second account made for the Switch).
2. Copy its `user.json` to `sdmc:/switch/melee/slippi/user.json`. It is in the Slippi Launcher's
   `netplay` folder; on Windows usually `%AppData%\Slippi Launcher\netplay\User\Slippi\`.
3. Pick **Slippi Online**: your name and connect code show in the online menu.

`user.json` is your account's key: do not share it or post it with logs.

**Replays.** Every Slippi Online game is saved as a `.slp` replay in `sdmc:/switch/melee/replays/`, which
the Slippi Launcher on a PC can play. To save space, turn **Slippi replays** off in the options screen
(or set `slippireplays=0`).

**What to know:**

- **Ranked is not available yet**: the port cannot send match results to Slippi's servers yet.
- In Slippi Online the game always plays as on Slippi Dolphin: tap jump is on and the port's own
  gameplay options are off, so both sides stay in sync.
- A wired connection helps. On a laggy connection the game rewinds often, and each rewind costs more
  on the Switch 2 than on a PC, so play can stutter; making rewinds faster is the next step.
- The music plays inside the game and may skip for a moment when the game rewinds.

**Help test it:** if a game **desyncs** (the two players see different things), please open an issue
with the replay from **both** sides and your `boot.log` (`logging=1`). The two replays show the exact
frame where the games disagreed.

## Controls

- **+ and - together**: quit to the homebrew menu.

**Button mapping.** Each player's buttons can be changed in the options screen (**X** in the picker,
then **Controls**). Pick a GameCube input and press the Switch button you want for it. There is also a
**Light shield** input (a light analog L press, like pressing a GameCube trigger part way), unassigned by
default. **L/R** switch player, **Y** clears an input, **X** restores that player's defaults. Mappings only
change which button gives which input, so they are safe to use in Slippi Online.

Default mapping: A, B, X, Y as labelled; Z = R; L = ZL; R = ZR; Start = +; D-pad as labelled.

**GameCube controllers.** A GameCube controller (through an adapter, or Nintendo's Switch 2 GameCube
controller) has analog L and R: light shield and partial trigger presses work as on a GameCube. Other
controllers' triggers give full presses only; use the **Light shield** input for a light press.

## Settings

`sdmc:/switch/melee/config.ini` is created on first start. Rumble, tap jump, resolution, logging, custom
textures, Slippi replays and the button mapping can also be changed from the picker's options screen (**X**).

| Setting | Meaning |
|---|---|
| `scale` | Internal resolution. `4` (the default) is 2560x2112 and holds 60 fps in matches (four players included), the menus and the results screen. `1`, `1.5`, `2` and `3` also work. |
| `rumble` | Controller rumble strength: `0` = off (default), `50` = normal, `100` = strongest. Melee's own per-player Rumble option also applies. |
| `tapjump` | `1` = stick up jumps, `0` = only X/Y jump. |
| `cpu20xx` | 20XX CPU AI. `1` = in Tournament Edition only, `2` = always, `0` = never. |
| `boot` | `ask`, `normal`, `te` or `slippi`. |
| `hdtextures` | Custom textures: `1` loads Dolphin-format texture packs from `sdmc:/switch/melee/textures/` (see below). Off by default. |
| `vertexthread` | `1` (the default) decodes the game's vertex data on a processor core of its own, which keeps the results screen after a 4-player match at 60 fps. `0` keeps it on the game's thread. |
| `slippireplays` | `1` (the default) saves a `.slp` replay of every Slippi Online game, `0` saves none. |
| `controls1` … `controls4` | Each player's button mapping, written by the Controls screen: the Switch button for A, B, X, Y, Z, L, R, light shield, Start, D-pad up, down, left, right, in that order (`-` = none). Delete the line for the defaults. |
| `logging` | `1` writes log files for reporting a problem. Off by default. |
| `crashtrail` | `1` also records what ran just before a crash. Slows the game; leave at `0`. |

## Custom textures

The port loads Dolphin-format texture packs: folders of PNG files named like `tex1_64x64_51c08f85e5c371b7_0.png`,
the kind made for Dolphin's `Load/Textures/GALE01` folder. No pack is included; download them from their
authors.

1. Put each pack in its own folder in `sdmc:/switch/melee/textures/`, for example
   `sdmc:/switch/melee/textures/Melee HD/`. If the pack's download has a `GALE01` folder, copying that folder in
   works too.
2. Turn **Custom textures** on in the options screen (**X** in the picker), or set `hdtextures=1`.

Tested with the Melee HD Texture Pack.
Packs only change how things look, so they are safe to use with any game mode.

- Menu pictures (title, character and stage select, HUD, results) are prepared while the game starts, so
  they appear at once. Other pictures (stages, effects) load the first time they are drawn and can appear a
  moment after the rest.
- A pack can need a few extra shaders the first time its pictures appear, causing a brief slowdown on the
  first visit to a screen or stage; after that they are built at startup with the rest.
- Very large pictures (over 2048 pixels a side) are halved to save memory.
- Costume and stage mods that replace `.dat` files are not supported; only texture packs.

## Known issues

- **Home-Run Contest does not work correctly. Avoid it for now.**
- TE's input display and quieter Dream Land 64 music are not implemented.
- Slippi Online: no Ranked yet, and rewinds on a laggy connection can stutter (see [Slippi Online](#slippi-online)).
- Tested in handheld and docked mode, mostly in VS mode. Single-player modes have had little testing.

## Reporting a problem

Open an issue on this GitHub repository. Logs are off by default, so collect them first:

1. In `sdmc:/switch/melee/config.ini`, set `crashtrail=1`. This turns logging on and records what ran just
   before a crash. The game runs slower while it is on.
2. Reproduce the problem.
3. If it was a crash, **launch the port once more** so the crash trail is written into the log.
4. Attach these files from `sdmc:/switch/melee/logs/` to your issue:
   - `crumbs.bin` (the crash trail file)
   - `boot.log` and `boot.1.log`
   - `gl.log` and `gl.1.log`
5. Say which version you ran (shown in the top-right of the game picker), which game you picked
   (Melee, 20XX Tournament Edition or Slippi Online), and what you were doing: characters, stage, mode.
6. Set `crashtrail=0` again afterwards to get full speed back.

For a problem that is not a crash (a visual glitch, slowdown), `logging=1` is enough and does not slow
the game; attach `boot.log` and `gl.log` from the `logs` folder.

## Credits and license

- [melee-unlocked](https://github.com/hero88go/melee-unlocked) and its contributors
- The [doldecomp/melee](https://github.com/doldecomp/melee) decompilation project
- [20XX Tournament Edition](https://github.com/dansalvato/20XXTE) by Dan Salvato and its contributors. Its features here are the rewrites from melee-unlocked; no 20XXTE save file is needed or included.
- [kaiHEN](https://github.com/ouncebrew/kaihen), libounce and OunceVK by the ouncebrew contributors
- Mesa, libnx, SDL

Licensed under GPL-3.0-or-later, the same as melee-unlocked. The port's source changes are in
[`patches/`](patches), and [BUILDING.md](BUILDING.md) explains how to build it.
See `LICENSE` and `NOTICE`.

Super Smash Bros. Melee is the property of Nintendo / HAL Laboratory. This project is not affiliated with them.

## How this port was made

Most of the Switch 2 port's code was written by Claude, Anthropic's AI model.
