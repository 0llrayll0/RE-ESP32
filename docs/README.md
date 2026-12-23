# RE-ESP32 REV 1.0

**Português** | [English](README.en.md) | [Español](README.es.md) | [Русский](README.ru.md)

Placa de desenvolvimento da Ray Electronics com ESP32-WROOM-32E, feita no KiCad 7. Mede 60 × 75 mm e tem USB-C (CP2102N com auto-reset), 3V3 por um LDO de 1 A, barras com os GPIOs e conectores JST PH para I²C, SPI, UART2 e dois sensores.

**Atenção:** a PCB só tem o posicionamento dos componentes, sem trilhas nem planos de cobre. Não fabrique esta versão.

[![Vista em perspectiva](3d/STEP_perspectiva.png)](3d/RE-ESP32.step)

[![Vista superior](3d/STEP_topo.png)](3d/RE-ESP32.step)

## Alimentação

```mermaid
flowchart LR
    A[USB-C<br>VBUS] --> B[F1<br>PTC]
    B --> C[D2<br>Schottky]
    B -.- T[D1<br>TVS para GND]
    C --> D[+5V]
    D --> E[U3<br>LDO 1 A]
    E --> F[+3V3]
    F --> G[ESP32]
    F --> H[CP2102N]
    F --> I[Conectores]
```

## Pinagem

### Barras de pinos (do pino 1 ao 16)

| Pino | J2 (esquerda) | J3 (direita) |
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

| Ref. | Função | Pinos (1 → n) |
|:-:|---|---|
| J4 | I²C | GND · 3V3 · SDA (IO21) · SCL (IO22) |
| J5 | UART2 | GND · 3V3 · TX (IO17) · RX (IO16) |
| J6 | SPI | GND · 3V3 · SCK (IO18) · MISO (IO19) · MOSI (IO23) · CS (IO5) |
| J7 | Sensor 1 | GND · 3V3 · IO32 |
| J8 | Sensor 2 | GND · 3V3 · IO33 |

O J4 segue a ordem de pinos do Qwiic/STEMMA QT, mas usa conector **PH** (e não SH). É necessário um cabo adaptador.

## Cuidados de uso

- **Os GPIOs não toleram 5 V.**
- **Periféricos externos:** até 300 mA contínuos no total.
- **Fonte USB:** recomendada de 1 A ou mais.
- **Pino +5V como entrada:** não passa pelo fusível nem pelo TVS.
- **TVS:** protege contra surtos curtos, não contra sobretensão contínua.
- **Pinos de strapping** (IO0, IO2, IO5, IO12, IO15): cuidado com circuitos externos. Um pull-up no IO12 pode impedir o boot.
- **IO34, IO35, IO36 e IO39:** somente entrada, sem pull-up interno.

## Arquivos

```text
.
├── RE-ESP32.kicad_pro      # Projeto KiCad
├── RE-ESP32.kicad_sch      # Esquemático
├── RE-ESP32.kicad_pcb      # PCB
├── 3d/                     # Modelo STEP e imagens
└── docs/                   # Esquemático em PDF, BOM e decisões técnicas
```

- [Modelo 3D da placa (STEP)](3d/RE-ESP32.step)
- [Esquemático (PDF)](docs/RE-ESP32_esquematico.pdf)
- [Lista de materiais](docs/BOM_RE-ESP32_rev1.0.csv)
- [Decisões técnicas](docs/DECISOES_TECNICAS.md)

Para visualizar ou editar o projeto, abra `RE-ESP32.kicad_pro` no KiCad 7.
