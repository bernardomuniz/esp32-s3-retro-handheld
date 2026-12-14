# ESP32-S3 Retro Handheld

![ESP32-S3](https://img.shields.io/badge/ESP32--S3-ESP--IDF-E7352C?logo=espressif&logoColor=white)
![SPI](https://img.shields.io/badge/Bus-SPI%20%7C%20I2S-blue)
![3D printing](https://img.shields.io/badge/Enclosure-3D%20printed-orange)


A handheld retro game console built around the **ESP32-S3**. It has a 320×240 SPI display, a microSD card for games, a custom button board, I²S audio and a 3D-printed enclosure. It runs [Retro-Go](https://github.com/ducalex/retro-go), an open-source multi-system emulator firmware, ported here to a custom hardware target.

*Integrator Project II, Telecommunications Engineering, IFSC São José. Team: Bernardo Souza Muniz and Ygor Vinícius Martins.*

<p align="center">
  <img src="docs/media/demo.gif" alt="Console running an NES game" height="340">
  &nbsp;&nbsp;
  <img src="docs/media/photo-5.jpeg" alt="Electronics inside the enclosure" height="340">
</p>

## What we did

- **Hardware design and assembly**: wiring of the ESP32-S3-DevKitC to the ILI9341 display (SPI2 bus), microSD card (SPI3 bus), I²S audio and nine buttons on a custom button board.
- **Firmware port**: a new Retro-Go **hardware target** (`retro-go/esp32-s3-devkit`) with our pin map, display initialization sequence, storage and gamepad configuration, plus the matching ESP-IDF `sdkconfig`.
- **Bring-up tests**: standalone Arduino sketches to validate the display and the SD card before integrating the full firmware ([`tests/`](tests)).
- **Enclosure**: 3D-printed front panel and back case ([`models-3d/`](models-3d)).

## Block diagram

```mermaid
flowchart LR
    SD[(microSD card<br/>games)] -- SPI3 --> MCU
    BTN[9 buttons<br/>D-pad, A, B, Start,<br/>Select, Menu] -- GPIO, pull-up --> MCU
    MCU[ESP32-S3<br/>Retro-Go firmware] -- SPI2 @ 40 MHz --> LCD[ILI9341 TFT<br/>320×240]
    MCU -- I²S --> AMP[Audio DAC / amplifier] --> SPK((Speaker))
```

## Pin map

Taken from [`retro-go/esp32-s3-devkit/config.h`](retro-go/esp32-s3-devkit/config.h).

| Peripheral | Signal | ESP32-S3 GPIO |
|---|---|---|
| **Display ILI9341** (SPI2) | MOSI / SDA | 12 |
| | SCK | 48 |
| | DC | 47 |
| | RESET | 3 |
| | Backlight | 39 |
| | CS | tied to GND |
| **microSD** (SPI3) | CS | 10 |
| | MOSI | 11 |
| | SCK | 13 |
| | MISO | 9 |
| **Audio** (I²S) | BCK | 41 |
| | WS | 42 |
| | DATA | 40 |
| | Amplifier enable | 18 |
| **Buttons** (active low, internal pull-up) | Up / Down / Left / Right | 1 / 2 / 6 / 7 |
| | A / B | 15 / 5 |
| | Select / Start / Menu | 16 / 17 / 8 |
| **Status LED** | | 38 |

## Flashing the firmware

A prebuilt image is in [`firmware/`](firmware). Flash it with [esptool](https://github.com/espressif/esptool), or use the browser-based [ESP Tool](https://espressif.github.io/esptool-js/) at address `0x0`:

```bash
pip install esptool
esptool.py --chip esp32s3 write_flash 0x0 firmware/retro-go_1.46-dirty_esp32-s3-devkit.img
```

Copy your legally obtained game files to the SD card in the folder structure expected by Retro-Go (`/roms/nes`, `/roms/gb`, …).

### Building from source

1. Install **ESP-IDF 5.x** and clone [Retro-Go](https://github.com/ducalex/retro-go).
2. Copy `retro-go/esp32-s3-devkit` from this repository into `components/retro-go/targets/` of Retro-Go.
3. Build the image:
   ```bash
   python rg_tool.py --target esp32-s3-devkit build-img
   ```

## Gallery

| Breadboard prototype | Assembled electronics | Enclosure (3D models) |
|---|---|---|
| ![Prototype](docs/media/photo-1.jpeg) | ![Assembly](docs/media/photo-6.jpeg) | ![3D models](docs/media/case-3d.png) |

The full demo video is at [`docs/media/demo.mp4`](docs/media/demo.mp4).

## Repository structure

```
├── firmware/              prebuilt Retro-Go image for this target
├── retro-go/esp32-s3-devkit/  Retro-Go hardware target (config.h, sdkconfig, env.py)
├── tests/                 Arduino sketches used to validate the display and SD card
├── models-3d/             STL files of the enclosure
└── docs/media/            photos, GIF and video
```

## License

Original work in this repository (documentation, test sketches and 3D models) is released under the [MIT License](LICENSE). Retro-Go is licensed under GPL-2.0, and the firmware image is built from the [Retro-Go](https://github.com/ducalex/retro-go) 1.46 sources. No game files are distributed.

---

Bernardo Muniz · Telecommunications Engineering student · IFSC São José, Brazil
