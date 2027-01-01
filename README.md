# 3d-printing

Printer settings: OrcaSlicer profiles and on-machine Klipper/OctoPrint configs. CAD sources and model files live in [3d-printing-designs](https://github.com/AndreasChristianson/3d-printing-designs).

Git-tracked OrcaSlicer configs for a modded Anycubic Kobra Max running Klipper (reachable at `http://klipper2/`). Slicing happens in the OrcaSlicer GUI; this repo tracks the settings so changes are reviewable.

## Layout

```
slicer/         # OrcaSlicer host-side profiles (slicing settings)
  machine/      # printer definitions (bed size, kinematics, start/end gcode for Klipper)
  filament/     # per-material profiles (temps, flow, retraction)
  process/      # per-print profiles (layer height, infill, supports, speed)
printer/        # on-machine host/firmware configs, one dir per printer
  kobra-max/    # Klipper configs from klipper2 (printer.cfg, moonraker.conf, ...)
  ender-3-v3-se/ # OctoPrint configs from octopi3 (Ender given away 2026-10; kept for reference)
hardware/       # current-setup and upgrade notes
presentation/   # Voron 2.4 proposal deck (Marp)
sync-from-orca.sh  # copy GUI-saved profiles into slicer/ for git review
```

Slicer configs (host/OrcaSlicer) and printer configs (on-machine/Klipper or OctoPrint) are
kept separate on purpose: they live in different places, change for different reasons, and
`sync-from-orca.sh` only touches the `slicer/` side.

**Secrets:** printer configs can contain credentials (OctoPrint API keys, session secret
keys, user password hashes). Tracked files have those values replaced with `REDACTED` — the
real values live only on the pi. Purely-credential files (`users.yaml`, `config.backup`) are
git-ignored and never imported.

## Workflow

1. Tune profiles in OrcaSlicer's GUI as you iterate on prints.
2. Run `./sync-from-orca.sh` to copy the current profiles from OrcaSlicer's app-support dir into `slicer/`.
3. `git diff slicer/` to review, then commit.
4. Slice and send to the printer from inside OrcaSlicer (it knows about `klipper2` via the printer profile's `print_host`).

## Installing OrcaSlicer (macOS)

**Option A — Homebrew (recommended):**

```bash
brew install --cask orcaslicer
```

**Option B — direct download:**

1. Grab the latest macOS DMG from <https://github.com/SoftFever/OrcaSlicer/releases>.
2. Open the DMG and drag `OrcaSlicer.app` to `/Applications`.
3. First launch: right-click → Open (Gatekeeper will block a plain double-click on unsigned builds).

## Porting from Cura

The Cura-extracted Kobra Max notes moved to [3d-printing-designs](https://github.com/AndreasChristianson/3d-printing-designs) (`docs/cura-extracted.md`).

## Klipper notes

- Start/end gcode should call Klipper macros (`PRINT_START EXTRUDER=[nozzle_temperature_initial_layer] BED=[bed_temperature_initial_layer]` style) where practical, not raw Marlin `M104`/`G28` sequences.
- The Kobra Max bed is large — the current machine profile uses 402×425mm. Confirm against your physical setup before locking.

## Why no CLI slicing?

The original plan was a `slice.sh` wrapper around OrcaSlicer's CLI for git-driven slicing. OrcaSlicer's `--load-settings` flag turned out to need fully-flattened "exported" preset JSONs, but the JSONs OrcaSlicer auto-saves in its user dir are sparse deltas (`from: "User"`, `inherits: "<system preset>"`, only changed fields). The CLI loader doesn't follow that inheritance chain the way the GUI does — so the deltas fail with `process not compatible with printer` even when the same combo works fine in the GUI. Workarounds (manually exporting flattened presets, or maintaining a 3MF project template) added more friction than they saved, so we slice in the GUI and use this repo to track the settings.
