# RE-ESP32 REV 1.0 — Decisões técnicas (revisão pré-layout)
Ray Electronics · 2026-12-21 · Estado: esquemático para aprovação. A PCB ainda não foi iniciada.

## Alimentação
`USB VBUS → F1 (PTC) → VBUS_F (D1 TVS) → D2 (Schottky) → +5V → U3 (LDO) → +3V3`

- **LDO AP7361C-33E (1 A, SOT-223: 1=IN, 2=GND, 3=OUT).** O módulo exige fonte de no mínimo 0,5 A. Estável com cerâmicos. Evitamos um buck para manter a REV 1.0 simples e sem ruído de chaveamento.
- **Térmica:** θJA = 110 °C/W (pad mínimo). Com cerca de 1,3 V de queda, 0,5 A dão ~0,65 W (+72 °C) e 0,65 A dão ~0,9 W (+100 °C). Limite de projeto: periféricos externos ≤ 300 mA contínuos. No layout: cobre amplo de **GND** com vias no tab (o footprint `SOT-223-3_TabPin2` liga o tab ao pino 2).
- **Dropout (estimativa):** 4,75 V − PTC (~0,15 V) − Schottky (~0,4 V) ≈ 4,2 V; o LDO precisa de ~3,8 V no pior caso.
- **Orçamento USB:** R1/R2 (5,1 k) identificam a placa como dispositivo, mas ela não lê a corrente oferecida pela fonte. Em portas de 500 mA, Wi-Fi somado a periféricos pode ultrapassar o limite. Recomenda-se fonte de 1 A ou mais.

## Proteção
- **F1 1812L110/16DR:** 1,1 A de retenção, 1,95 A de disparo. A retenção cai com a temperatura. O MF-MSMF110-2 foi descartado por estar fora de linha.
- **D1 SMF5.0A:** grampeia transientes (~9,2 V no pulso nominal), acima do máximo absoluto do LDO (6,5 V). Protege contra surtos curtos, **não** contra sobretensão contínua.
- **D2 SS34:** impede retorno do +5V externo para o USB.
- **U4 USBLC6-2SC6:** ESD em D+/D−.
- **Blindagem USB:** 1 MΩ em paralelo com 4,7 nF para GND.
- O pino +5V do header, usado como entrada, não passa por fusível nem TVS.

## USB-UART
- CP2102N-A02 QFN24, autoalimentado em 3V3: VREGIN = VDD = VIO = +3V3.
- Divisor de VBUS 22,1 k / 47,5 k (≈ 3,4 V), conforme datasheet Silicon Labs.
- RSTb com 1 k; 4,7 µF + 100 nF em VDD e em VIO.
- Auto-reset com duas MMBT3904 (circuito cruzado DTR/RTS usado nas placas da Espressif).
- R14 470 Ω limita a disputa se um dispositivo externo dirigir RXD0. R15 0 Ω permite isolar o TXD0.

## ESP32
- RC em EN: 10 k + 1 µF. 22 µF + 100 nF no pino 3V3.
- GPIO6–11 (flash interna) não são expostos.
- **Pinos de strapping:** IO0, IO2, IO5, IO12, IO15. Um pull-up externo em IO12 no boot pode impedir a partida. IO2 aciona o LED de atividade (para GND).
- IO34, 35, 36 e 39 são somente entrada e sem pull-up interno.
- Os GPIOs **não** toleram 5 V.
- Pull-ups I²C de 4,7 k na placa.

## Conectores
| Ref | Função | Pinos (1 → n) |
|---|---|---|
| J2 | Header esquerdo | 3V3, EN, IO36, IO39, IO34, IO35, IO32, IO33, IO25, IO26, IO27, IO14, IO12, IO13, GND, +5V |
| J3 | Header direito | GND, IO23, IO22, TXD0, RXD0, IO21, IO19, IO18, IO5, IO17, IO16, IO4, IO0, IO2, IO15, 3V3 |
| J4 | I²C | GND, 3V3, SDA (IO21), SCL (IO22) |
| J5 | UART2 | GND, 3V3, TX (IO17), RX (IO16) |
| J6 | SPI | GND, 3V3, SCK (IO18), MISO (IO19), MOSI (IO23), CS (IO5) |
| J7 / J8 | Sensores | GND, 3V3, IO32 / IO33 |

JST PH 2,0 mm. A ordem de J4 segue a do Qwiic/STEMMA QT, mas o conector é PH, não SH: exige cabo adaptador.

## Verificações feitas
- ERC do KiCad 7.0.11: 0 erros, 0 avisos (`ERC_report.rpt`).
- Cada footprint tem pads compatíveis com os pinos ligados (conferência por script).
- Revisão independente de pinagens, polaridades, auto-reset e CP2102N: nenhum erro de ligação.

## Pendências antes de fabricar
1. Sobrepor o desenho mecânico da **SKQGABE010** ao footprint `SW_SPST_SKQG_WithoutStem`.
2. Comparar o footprint `ESP32-WROOM-32D` (oficial do KiCad) com o land pattern e a área de antena do datasheet do **32E**.
3. Conferir land patterns de F1, D1, D2, U3, LEDs e JST.
4. Confirmar estoque e ciclo de vida dos MPNs no distribuidor escolhido (só F1 foi conferido quanto a estoque).
5. EPAD do CP2102N: footprint 2,6 mm contra 2,55 mm recomendado; aceitável, com pasta em janelas.

## Plano de layout (após aprovação)
- 2 camadas, FR-4, 1,6 mm, 1 oz, máscara preta, serigrafia branca.
- Antena para fora da borda ou rente a ela, sem cobre em nenhuma camada sob e ao lado dela; 15 mm livres no gabinete.
- Plano de GND contínuo na camada inferior, vias de costura perto do módulo.
- Potência ≥ 0,6 mm; D+/D− curtos e pareados; desacoplamento junto aos pinos.
- Serigrafia: RAY ELECTRONICS, RE-ESP32 REV 1.0, nomes dos GPIOs, alimentação e conectores.

## Fontes
- Datasheet ESP32-WROOM-32E v2.1: https://documentation.espressif.com/esp32-wroom-32e_esp32-wroom-32ue_datasheet_en.pdf
- Espressif, layout de PCB: https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/pcb-layout-design.html
- CP2102N: https://silabs.com/documents/public/data-sheets/CP2102N-DataSheet.pdf
- AP7361C / AP7361EA: https://www.diodes.com/assets/Datasheets/AP7361C.pdf · https://www.mouser.com/pdfDocs/AP7361EA.pdf
- F1: https://www.digikey.com/en/products/detail/littelfuse-inc/1812L110-16DR/2023965

## Placa preliminar e STEP (2026-12-22)
- `RE-ESP32.kicad_pcb`: posicionamento preliminar, **sem trilhas e sem planos de cobre**. Não fabricar.
- `3d/RE-ESP32.step`: gerado desse arquivo por `scripts/export_step.py` (o STEP padrão do KiCad 7 não traz máscara, serigrafia nem pads).
- ESP32, botões e PTC usam modelos 3D de peças parecidas.
- Verificação: `scripts/verify.py` (esquemático x PCB x STEP e DRC).
- DRC em aberto: 4 x folga furo-pad de 0,194 mm (regra 0,25 mm) no footprint oficial do USB-C (conferir com o fabricante da PCB); 2 x serigrafia do módulo na borda (antena); ligações não roteadas (esperado).
- Furos térmicos sob o módulo ampliados de 0,2 para 0,3 mm.
