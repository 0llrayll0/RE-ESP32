# RE-ESP32 REV 1.0

[Português](README.md) | **English** | [Español](README.es.md) | [Русский](README.ru.md)

ESP32-WROOM-32E development board by Ray Electronics, designed in KiCad 7. It measures 60 × 75 mm and has USB-C (CP2102N with auto-reset), 3V3 from a 1 A LDO, GPIO pin headers and JST PH connectors for I²C, SPI, UART2 and two sensors.

**Warning:** the PCB only has component placement, with no traces or copper pours. Do not manufacture this version.

[![Perspective view](3d/STEP_perspectiva.png)](3d/RE-ESP32.step)

[![Top view](3d/STEP_topo.png)](3d/RE-ESP32.step)

## Power

```mermaid
flowchart LR
    A[USB-C<br>VBUS] --> B[F1<br>PTC]
    B --> C[D2<br>Schottky]
    B -.- T[D1<br>TVS to GND]
    C --> D[+5V]
    D --> E[U3<br>LDO 1 A]
    E --> F[+3V3]
    F --> G[ESP32]
    F --> H[CP2102N]
    F --> I[Connectors]
```

## Pinout

### Pin headers (pins 1 to 16)

| Pin | J2 (left) | J3 (right) |
|:-:|:-:|:-:|
| 1 | 3V3 | GND |
| 2 | EN | IO23 |
| 3 | IO36 | IO22 |
| 4 | IO39 | TXD0 |
| 5 | IO34 | RXD0 |
| 6 | IO35 | IO21 |
| 7 | IO32 | IO19 |
| 8 | IO33 | IO18 |
| 9 | IO25 | IO5 |
| 10 | IO26 | IO17 |
| 11 | IO27 | IO16 |
| 12 | IO14 | IO4 |
| 13 | IO12 | IO0 |
| 14 | IO13 | IO2 |
| 15 | GND | IO15 |
| 16 | +5V | 3V3 |

### JST PH connectors

| Ref. | Function | Pins (1 → n) |
|:-:|---|---|
| J4 | I²C | GND · 3V3 · SDA (IO21) · SCL (IO22) |
| J5 | UART2 | GND · 3V3 · TX (IO17) · RX (IO16) |
| J6 | SPI | GND · 3V3 · SCK (IO18) · MISO (IO19) · MOSI (IO23) · CS (IO5) |
| J7 | Sensor 1 | GND · 3V3 · IO32 |
| J8 | Sensor 2 | GND · 3V3 · IO33 |

J4 follows the Qwiic/STEMMA QT pin order but uses a **PH** connector (not SH). An adapter cable is required.

## Usage notes

- **GPIOs are not 5 V tolerant.**
- **External peripherals:** up to 300 mA continuous in total.
- **USB supply:** 1 A or more recommended.
- **+5V pin as input:** bypasses both the fuse and the TVS.
- **TVS:** protects against short surges, not continuous overvoltage.
- **Strapping pins** (IO0, IO2, IO5, IO12, IO15): take care with external circuits. A pull-up on IO12 can prevent booting.
- **IO34, IO35, IO36 and IO39:** input only, no internal pull-up.

## Files

```text
.
├── RE-ESP32.kicad_pro      # KiCad project
├── RE-ESP32.kicad_sch      # Schematic
├── RE-ESP32.kicad_pcb      # PCB
├── 3d/                     # STEP model and images
└── docs/                   # Schematic PDF, BOM and design notes
```

- [3D board model (STEP)](3d/RE-ESP32.step)
- [Schematic (PDF)](docs/RE-ESP32_esquematico.pdf)
- [Bill of materials](docs/BOM_RE-ESP32_rev1.0.csv)
- [Design notes (in Portuguese)](docs/DECISOES_TECNICAS.md)

To view or edit the project, open `RE-ESP32.kicad_pro` in KiCad 7.
