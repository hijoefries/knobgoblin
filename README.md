# Knobgoblin

A Magic: The Gathering Commander life tracker that lives on a round knob display. Turn the knob to change life, drag between players to deal damage, and let the goblin keep the score.

Current version: **1.14.1**

## What it does

- Life totals for two to four players on one shared table view, or a solo view that tracks you and up to three opponents
- Commander damage (including Partner), poison, rad, experience, energy, tickets, emblems, and commander tax
- Knockouts at 0 life, 10 poison, or 21 damage from a single commander
- Monarch, Initiative, and dungeon (Venture) tracking
- Turn timer with a countdown ring, a buzz and a soft red flash at time-up, and a turn counter
- Storm and Mana scratch counters that clear when the turn passes
- Per-player turn times, shown as a ring chart on the win screen
- D6, D20, and coin flip, each themed to the skin
- Four skins: Goblin, Retro, Dragons, and Rogue
- Clock, focus timer, battery level, and a low-battery warning during a game
- Game state survives a power loss
- Software updates over Wi-Fi

## Hardware

Knobgoblin runs on one specific board:

- **Guition JC3636K518C_I_YR1** (ESP32-S3, 360×360 round touch display, rotating knob, haptic motor, 16 MB flash)

The board has two chips. Only the ESP32-S3 is ever flashed. Leave the second chip (ESP32-U4WDH) alone.

## Updating a knob that already runs Knobgoblin

1. On the knob, open **Settings → Wi-Fi** and join your network.
2. Open **Settings → System Update** and choose **Check for Update**.
3. If a newer version is listed, choose **Install**. The knob restarts when it finishes.

The knob only installs a version higher than the one it is running.

## First install, or recovery, over USB

1. Download the latest `knobgoblin-K518C-vX.Y.Z.bin` from the [Releases](../../releases) page.
2. Plug the knob into a computer with a USB-C data cable.
3. Open a browser-based ESP flasher such as [esptool-js](https://espressif.github.io/esptool-js/) in Chrome or Edge and connect to the knob.
4. Set the flash address to `0x0`, choose the file, and leave **Erase all** unchecked.
5. Program, then unplug and replug the knob.

## Using it

See [QUICKSTART.md](QUICKSTART.md) for the controls and gestures.

## Files in this repository

| File | Purpose |
| --- | --- |
| `manifest.json` | Tells knobs which version is the newest. Do not rename or move it. |
| `knobgoblin-K518C-update.bin` | The over-the-air update the manifest points to. Do not rename or move it. |
| `CHANGELOG.md` | What changed in each version. |
| `QUICKSTART.md` | Controls and gestures. |

## Credits and disclaimer

Knobgoblin is an unofficial fan project. It is not affiliated with, endorsed, sponsored, or approved by Wizards of the Coast. Magic: The Gathering and its card names, mechanics, and symbols are property of Wizards of the Coast LLC.

Background and coin artwork was generated with Midjourney and adapted for the display. Firmware built with LVGL on the Arduino ESP32 core.
