# RE-ESP32 REV 1.0

[Português](README.md) | [English](README.en.md) | **Español** | [Русский](README.ru.md)

Placa de desarrollo de Ray Electronics con ESP32-WROOM-32E, diseñada en KiCad 7. Mide 60 × 75 mm y tiene USB-C (CP2102N con auto-reset), 3V3 mediante un LDO de 1 A, tiras de pines con los GPIO y conectores JST PH para I²C, SPI, UART2 y dos sensores.

**Atención:** la PCB solo tiene la colocación de los componentes, sin pistas ni planos de cobre. No fabriques esta versión.

[![Vista en perspectiva](3d/STEP_perspectiva.png)](3d/RE-ESP32.step)

[![Vista superior](3d/STEP_topo.png)](3d/RE-ESP32.step)

## Alimentación

```mermaid
flowchart LR
    A[USB-C<br>VBUS] --> B[F1<br>PTC]
    B --> C[D2<br>Schottky]
    B -.- T[D1<br>TVS a GND]
    C --> D[+5V]
    D --> E[U3<br>LDO 1 A]
    E --> F[+3V3]
    F --> G[ESP32]
    F --> H[CP2102N]
    F --> I[Conectores]
```

## Pines

### Tiras de pines (del pin 1 al 16)

| Pin | J2 (izquierda) | J3 (derecha) |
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

### Conectores JST PH

| Ref. | Función | Pines (1 → n) |
|:-:|---|---|
| J4 | I²C | GND · 3V3 · SDA (IO21) · SCL (IO22) |
| J5 | UART2 | GND · 3V3 · TX (IO17) · RX (IO16) |
| J6 | SPI | GND · 3V3 · SCK (IO18) · MISO (IO19) · MOSI (IO23) · CS (IO5) |
| J7 | Sensor 1 | GND · 3V3 · IO32 |
| J8 | Sensor 2 | GND · 3V3 · IO33 |

J4 sigue el orden de pines de Qwiic/STEMMA QT, pero usa un conector **PH** (no SH). Se necesita un cable adaptador.

## Precauciones de uso

- **Los GPIO no toleran 5 V.**
- **Periféricos externos:** hasta 300 mA continuos en total.
- **Fuente USB:** se recomienda de 1 A o más.
- **Pin +5V como entrada:** no pasa por el fusible ni por el TVS.
- **TVS:** protege contra picos breves, no contra sobretensión continua.
- **Pines de strapping** (IO0, IO2, IO5, IO12, IO15): cuidado con los circuitos externos. Un pull-up en IO12 puede impedir el arranque.
- **IO34, IO35, IO36 e IO39:** solo entrada, sin pull-up interno.

## Archivos

```text
.
├── RE-ESP32.kicad_pro      # Proyecto KiCad
├── RE-ESP32.kicad_sch      # Esquemático
├── RE-ESP32.kicad_pcb      # PCB
├── 3d/                     # Modelo STEP e imágenes
└── docs/                   # Esquemático en PDF, BOM y decisiones técnicas
```

- [Modelo 3D de la placa (STEP)](3d/RE-ESP32.step)
- [Esquemático (PDF)](docs/RE-ESP32_esquematico.pdf)
- [Lista de materiales](docs/BOM_RE-ESP32_rev1.0.csv)
- [Decisiones técnicas (en portugués)](docs/DECISOES_TECNICAS.md)

Para ver o editar el proyecto, abre `RE-ESP32.kicad_pro` en KiCad 7.
