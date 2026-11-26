# House of Shinobi — Mod Menu

In-game mod menu and state editor for **House of Shinobi (HoS v0.26d+)** built in Python for Ren'Py.

---

## Features

- **Gallery & Replay Unlocks:** Unlock CG illustrations, animations, and scene replays in the Extras and Replay galleries, or trigger a one-click master unlock.
- **Character & Relationship Stats:** View and adjust Hinata (`Love`, `Obedience`, `Corruption`), Himawari (`Love`, `Obedience`), and MC (`Dominance`, `Hatred`) with `-10`, `-1`, `+1`, `+10`, and `MAX (100)` controls.
- **Player Skills:** Adjust physical strength (`strengthlevel`, `0–100`) and massage knowledge (`massageknowledge`, `1–10`).
- **Currency & Inventory:** Increment or set Cash (`+¥1,000`, `+¥10,000`, `+¥50,000`, `¥999,999`) and Ramen (`+¥500`, `+¥2,000`, `+¥10,000`, `¥50,000`), and manage or batch-add all 12 shop outfits and items.
- **Calendar & Time Control:** Jump between Morning (`0`), Evening (`1`), and Night (`2`), step forward by period, or advance/rewind calendar days.
- **Quests & Journal:** Unlock pending objectives or mark active quests completed across Boruto, Hinata, and Himawari quest logs.

---

## Controls

| Action | Input |
| :--- | :--- |
| Open menu (UI) | Click the `[MOD]` badge in the top-right corner |
| Open menu (Hotkey 1) | Press `F8` |
| Open menu (Hotkey 2) | Press `~` |
| Close menu | Press `Esc`, `F8`, `~`, or click `CLOSE` |

---

## Installation

### Windows Installer

1. Clone or download this repository.
2. Run `install.bat` and provide your *House of Shinobi* installation directory if prompted.
3. Launch the game.

### Manual Installation

1. Copy the `game/` directory from this repository into your *House of Shinobi* root folder (alongside `HoS.exe` or `HoS.py`), confirming file replacement if prompted.
2. Delete stale `*.rpyb` files inside `game/cache/` if needed so Ren'Py refreshes cached bytecode.
3. Launch the game.

---

## Implementation Notes

- Bootstraps through `game/python-packages/guide_logic.py` and builds screens in memory with `renpy.game.script.load_string(...)` without leaving loose `.rpy` files in `game/`.
- Syncs edits directly with the game's internal `Stat` objects and rollback log to preserve save compatibility.

---

## License

Released under the [MIT License](LICENSE). Built by [Sarthak Tiwari](https://github.com/Sarthakfullstack).
