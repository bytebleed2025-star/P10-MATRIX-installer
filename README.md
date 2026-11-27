# P10 Matrix — browser installer

Prebuilt firmware for the **ESP32 + P10 / HUB75 LED matrix** project, flashed
over USB from the browser with [ESP Web Tools](https://esphome.github.io/esp-web-tools/).
No toolchain, no IDE.

**Open the installer:** <https://bytebleed2025-star.github.io/P10-MATRIX-installer/>

**Downloads:** [Releases](https://github.com/bytebleed2025-star/P10-MATRIX-installer/releases)
(binaries for manual flashing, when a release is published).

Use **Chrome or Edge on a desktop** — Web Serial is not available in Firefox or
Safari, and the page must be opened over HTTPS or localhost. (If the repository
is renamed, the URL above changes with it.)

## What is in here

| Installer option | Resulting display |
|---|---|
| 1 × 32×16 | 32 × 16 |
| 2 × 32×16 | 64 × 16 |
| 3 × 32×16 | 96 × 16 |
| 4 × 32×16 | 128 × 16 |
| 1 × 64×32 | 64 × 32 |
| 2 × 64×32 | 128 × 32 |
| 4 × 64×32 | 256 × 32 |

Each option is a complete image: bootloader, partition table and application.
Flashing erases the ESP32 flash, including saved settings.

The firmware itself (text, video playback, web UI, WiFi live streaming, PC
simulator) lives in a private repository. This repository only hosts the
installer.

## Wiring

![ESP32 to HUB75 panel chain](wiring.svg)

| HUB75 pin | Signal | ESP32 | HUB75 pin | Signal | ESP32 |
|---|---|---|---|---|---|
| 1 | R1 | GPIO 25 | 9 | A | GPIO 23 |
| 2 | G1 | GPIO 26 | 10 | B | GPIO 19 |
| 3 | B1 | GPIO 27 | 11 | C | GPIO 5 |
| 4 | GND | GND | 12 | D | GPIO 17 |
| 5 | R2 | GPIO 14 | 13 | CLK | GPIO 16 |
| 6 | G2 | GPIO 12 | 14 | LAT | GPIO 4 |
| 7 | B2 | GPIO 13 | 15 | OE | GPIO 15 |
| 8 | GND | GND | 16 | GND | GND |

- **Common ground is mandatory** between the ESP32, the 5 V supply and every
  panel, even when the ESP32 is powered over USB.
- The ribbon from the ESP32 goes into the first panel's `IN` connector, then
  `OUT → IN` for each following panel. The last `OUT` stays empty.
- **GPIO12 is a boot strapping pin.** If the board will not boot or flash with
  the ribbon attached, unplug the ribbon while flashing.
- Ribbons longer than ~20 cm: add a **74HCT245** level shifter (3.3 V logic into
  5 V panel inputs).
- Panels need **≥ 2 A each at 5 V** at full white. Never power them from the
  ESP32's 5 V pin. On long chains, inject 5 V at the far end as well.

## Manual flashing

Prefer `esptool.py` or another flasher? Download the matching binaries from
[Releases](https://github.com/bytebleed2025-star/P10-MATRIX-installer/releases) and
write them at the ESP32 offsets:

```bash
esptool.py --chip esp32 -p COM3 erase_flash
esptool.py --chip esp32 -p COM3 write_flash \
  0x1000 bootloader.bin \
  0x8000 partitions.bin \
  0x10000 firmware-32x16-4.bin
```

Replace `firmware-32x16-4.bin` with the image for your panel count, and `COM3`
with your port.

## First boot

Public builds ship with placeholder WiFi credentials, so the board starts its
own access point:

| | |
|---|---|
| Network | `P10-Matrix` |
| Password | `matrix1234` |
| Control panel | <http://192.168.4.1> |

From the control panel you can set the running text, speed, brightness and
colour, switch between Text / Motion / Auto / Live, and upload `.mvi`
animations. A sample clip is available at [`demo.mvi`](demo.mvi).

## Updating the installer

The binaries are generated from the firmware sources, not edited here. They are
published to this repository from the private project with:

```bash
git branch -D installer-public          # safe to ignore "not found" the first time
git subtree split --prefix docs/install -b installer-public
git push https://github.com/bytebleed2025-star/P10-MATRIX-installer.git installer-public:main
```
