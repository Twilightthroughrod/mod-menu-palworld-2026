# Palworld Mod Menu

Palworld mod menu, 2026. This page covers Base Planner, Paldex Tracker, Breeding Planner.

`palworld` `co-op` `survival` `open-world` `multiplayer` `cooperative` `gaming` `windows` `linux` `macos` `guide` `notes` `presets` `games` `pc-gaming` `software` `settings` `pc` `game` `video-games`

<p align="center"><a href="https://takegithub.com/"><img alt="https://takegithub.com/" height="96" src="https://img.shields.io/badge/DOWNLOAD-7851ff?style=for-the-badge&logo=book&logoColor=white&labelColor=2a1848"></a></p>

![Palworld preview](preview.png)

*Preview · Palworld · 2026*


> Palworld on Windows, macOS and Linux, 2026. A single page of notes and sample settings.

Use the red Download button above the picture. It is the only link. Mark xjbr.

The rest of the page is **Base Planner**, **Paldex Tracker**, **Breeding Planner**, a short disclaimer and the samples.


## Disclaimer

| | |
|---|---|
| Unofficial | This Palworld page is a fan write-up. It does not speak for the company. |
| Text only | You get notes and example values. No installer comes with the page. Mark 98y3. |
| No accounts | Mail and passwords are not part of this page. No session is stored. Mark w3b8. |
| Rules | Palworld has its own rules, and this page does not replace them. The host site has rules of its own. |
| Examples | Numbers in the tables are samples. Do not treat them as a shipped feature. Mark 3efj. |


## Functions

What this Palworld page tracks: Base Planner, Paldex Tracker, Breeding Planner.

| Function | Note |
|---|---|
| **Base Planner** | Pal box and station layout notes. |
| **Paldex Tracker** | Capture checklist for the Paldeck. |
| **Breeding Planner** | Parent and passive skill combos. |

<details>
<summary><strong>Base Planner</strong></summary>

Pal box and station layout notes.

</details>

<details>
<summary><strong>Paldex Tracker</strong></summary>

Capture checklist for the Paldeck.

</details>

<details>
<summary><strong>Breeding Planner</strong></summary>

Parent and passive skill combos.

</details>

This page covers the Palworld Mod Menu concept for 2026, a planning-focused companion layout for players who want clearer views of their base work, their Pal collection and their breeding goals.

The notes below describe the three core functions in the context of Palworld only and are written for players on windows, macOS and linux who want an updated 2026 reference.

Everything here is text and example settings; it is a description of planning views, not a program, a download or a service.

## Base Planner

The Base Planner is the section of the Palworld Mod Menu that organizes what a settlement needs before construction starts.

It lays out resource nodes, workbench and production placements, defensive positions and Pal work assignments so a base can be planned on paper first.

Example settings include a layout grid toggle, a resource radius overlay and a priority list for structures, all shown as text options in Palworld.

## Paldex Tracker

The Paldex Tracker keeps collection progress visible while exploring Palworld.

It marks which Pals have been captured, which are still missing and which regions are likely to hold them, and it groups entries by element and rarity.

Example settings include a completion percentage display, a filter for uncaught Pals and a region grouping option, all presented as text within the Palworld Mod Menu for 2026.

## Breeding Planner

The Breeding Planner maps parent combinations to outcomes so players can plan a breeding chain in Palworld. It shows candidate pairs, expected offspring, inherited traits and the steps needed to reach a target Pal.

Example settings include a trait priority order, a chain depth limit and a saved target list, described as text options in the updated 2026 Mod Menu for Palworld.

## Platform notes for 2026

The same planning views are described for windows, macOS and linux, with the updated 2026 notes covering layout grouping, saved lists and text-based summaries.

These are documentation notes for the Palworld Mod Menu only; no program, download, bypass or hidden tool is offered here.

## Words people use for Palworld

A short query still lands on this Palworld page.

- Palworld presets
- Palworld updated 2026

Those words line up with Base Planner, Paldex Tracker, Breeding Planner.

## Code and configs

### Profile

```json
{
  "repo": "mod-menu-palworld-2026",
  "build": "pykp-3753da",
  "channel": "preview",
  "game": "Palworld",
  "overlay": {
    "hotkey": "F6",
    "scale": 0.85,
    "opacity": 0.88,
    "tick_ms": 16
  },
  "modules": {
    "base_planner": {"enabled": true, "weight": 1},
    "paldex_tracker": {"enabled": true, "weight": 2},
    "breeding_planner": {"enabled": false, "weight": 8},
    "esp": {"enabled": true, "weight": 3}
  },
  "local_api": "http://127.0.0.1:47811/status"
}
```

### Loader

```python
# configs/load_profile.py  — build pykp-3753da
import json
from pathlib import Path

PROFILE = Path("configs") / "mod-menu-palworld-2026.json"

def load_profile(path=PROFILE):
    return json.loads(path.read_text(encoding="utf-8"))

def active_modules(data):
    mods = data.get("modules") or {}
    return [key for key, cfg in mods.items() if cfg.get("enabled")]

if __name__ == "__main__":
    profile = load_profile()
    wanted = {"base_planner", "paldex_tracker", "breeding_planner"}
    turned_on = [item for item in active_modules(profile) if item in wanted]
    print("Palworld preview", profile.get("build", "pykp-3753da"))
    print("on:", ", ".join(turned_on) or "none")
```

### Local ini

```ini
; mod-menu-palworld-2026.ini  — do not commit local overrides
[overlay]
hotkey=F6
scale=0.85
opacity=0.88
tick_ms=16

[safety]
read_only=true
writes_game_files=false
client_version_pin=4.16.6

[notes]
build=pykp-3753da
genre=coop
```

### Layout

```text
mod-menu-palworld-2026/
  LICENCE.md
  configs/
    mod-menu-palworld-2026.json
    mod-menu-palworld-2026.ini
  notes/
    ajx5g-patch.txt
```

### Changelog

- `08cc470` split casual and ranked preset files — Base Planner
- `844a853` split casual and ranked preset files — Paldex Tracker
- `cfe13ca` split casual and ranked preset files — Breeding Planner
- `430f774` fix hotkey capture when the game is focused — Breeding Planner
- `e1a4e44` retune overlay tick — Paldex Tracker
- `f55962c` split casual and ranked preset files — ESP
