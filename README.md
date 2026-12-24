# Bubble Star ⭐

An interactive USB-storage pet that reacts when files are added or removed. Built with a Raspberry Pi Pico WH, a small TFT display, and a Python file watcher running on macOS.

Bubble Star eats when you add files, gets upset when you remove them, and becomes chonkier as the number of stored files increases.

> Adapted from [motino101/tamagotchi_hard_drive](https://github.com/motino101/tamagotchi_hard_drive). This repository documents my hardware adaptation, troubleshooting, character assets, and custom enclosure.

## Demo

Demo video coming soon.

## Enclosure Design

The Bubble Star enclosure was modeled in Womp and designed to house the Raspberry Pi Pico, TFT display, and internal electronics.

<p align="center">
  <img src="assets/bubble-star-case-front.png" width="31%">
  <img src="assets/bubble-star-case-back.png" width="31%">
  <img src="assets/bubble-star-case-side.png" width="31%">
</p>

## Features

- Animated pet on a 128 × 128 TFT display
- File additions trigger an eating reaction
- File removals trigger a sad reaction
- Hungry, idle, and chonky states based on file count
- USB serial communication between the Mac and Pico
- Custom aquarium-inspired enclosure with a removable back cover

Growth currently uses **file count**, not the total size of the files.

## Hardware

| Component | Purpose |
|---|---|
| Raspberry Pi Pico WH | Runs the pet firmware |
| 1.44-inch 128 × 128 ST7735 TFT | Displays the character |
| JESSINIE XL334P4 USB hub module | Connects the Pico and storage device |
| USB-A flash drive | Stores the watched files |
| USB-A to micro-USB data cable | Connects the Pico to the hub |
| Jumper wires | Connect the display to the Pico |

## Display Wiring

| TFT pin | Pico connection | Physical pin |
|---|---|---|
| VCC | 3V3 OUT | 36 |
| GND | GND | 38 |
| SCL | GP18 — SPI clock | 24 |
| SDA | GP19 — SPI MOSI | 25 |
| CS | GP22 | 29 |
| RES | GP21 | 27 |
| DC | GP26 | 31 |

On my display module, the backlight works with BLK unconnected. Other display modules may require different wiring.

Disconnect power before changing wiring.

## Software

- MicroPython on the Pico WH
- Python 3 on macOS
- `pyserial`
- Thonny for transferring files to the Pico

## Repository Layout

```text
main.py                    Pico firmware
watcher.py                 Mac file watcher
art/                       Animation files used by the Pico
assets/                    Enclosure renders and project images
Bubble_Star_BIN_Pack/      Bubble Star animation asset pack
docs/                      Photos and demo materials
```
## Setup

### 1. Set up the Pico

Install firmware appropriate for the Raspberry Pi Pico W/WH, then connect through Thonny.

Upload:

- `main.py` to the Pico's root directory
- The seven animation files to `/art`

Use this repository's modified display code for the ST7735 TFT. The original project's display initialization targets a different controller.

### 2. Configure the watcher

Create a folder on your flash drive for the pet's files.

Edit `WATCH_DIR` in `watcher.py` to match its location. For example:

```python
WATCH_DIR = "/Volumes/NO NAME/Pet Food/"
```

Use your drive's actual name.

### 3. Install the Mac dependency

From the project directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pyserial
```

### 4. Run

Quit Thonny so it releases the Pico's serial connection, then run:

```bash
python watcher.py
```

Add or remove files from the watched folder to interact with the pet.

## Pet Behaviors

| Event or condition | Behavior |
|---|---|
| No files | Hungry |
| 1–9 files | Idle |
| Add a file | Eating |
| Remove a file | Sad, followed by recovery |
| First reach 10 or more files | Growth transition |
| 10 or more files | Chonky |

## My Contributions

- Adapted display initialization and drawing-window commands for the ST7735 TFT.
- Adjusted display offsets and startup clearing to address unwanted border artifacts.
- Reduced animation assets to fit the Pico's available storage.
- Integrated and tested the file watcher with the working hardware.
- Developed the Bubble Star character concept using AI-assisted artwork and converted it into display assets.
- Designed an aquarium-inspired enclosure in Womp with a separate removable back cover.

## Animation Format

The player streams raw animation frames from `.bin` files:

- Resolution: 128 × 128
- Color format: RGB565, big-endian
- Frame size: 32,768 bytes
- No file header

The current Bubble Star pack contains three frames per behavior file. Some frames repeat, and the crying behavior currently reuses the hungry expression.

## Current Status

- [x] Display and Pico working
- [x] Bubble Star assets tested on the screen
- [x] File-triggered reactions working
- [x] Enclosure designed and ordered
- [ ] Printed enclosure fit verified
- [ ] Final hardware assembly
- [ ] Demo video and assembly photos

## Next Improvements

- Add distinct crying and recovery animations
- Animate hungry and chonky states
- Improve automatic reconnection after USB disconnects
- Explore growth based on stored bytes instead of file count
- Save pet progress between restarts

## Credits

Based on [motino101/tamagotchi_hard_drive](https://github.com/motino101/tamagotchi_hard_drive).

Original code and assets remain subject to their respective authors' licenses.
