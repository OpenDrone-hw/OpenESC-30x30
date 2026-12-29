# OpenESC-30x30

Open-Source 4-in-1 sensorless BLDC motor Electronic Speed Controller (ESC), 30.5
x 30.5 mm mounting pattern (FPV Drone standard). Part of OpenDrone by Incutec
product lineup.

## Architecture

Four independent channels share one power input and one connector. Per channel:
an **AT32F421G8U7** (Cortex-M4, QFN-28) drives an **NSG2065Q** three-phase
half-bridge gate driver, which drives six **SP40N01GHNK** MOSFETs, two per
phase. One channel is drawn once in `ESC.kicad_sch` and instantiated four times.

Current sensing is **board level, not per motor**: a single INA186A3IDCKR at 100
V/V sits across two 0.2 mOhm 2512 shunts in parallel, 0.1 mOhm total, in the
+BATT feed. That gives 10 mV/A and an ideal 3.3 V ADC scale of 330 A on `/CURR`.

## Power

```
Battery + (2S-8S) ─► 0.1mOhm shunt ─► +BATT
+BATT ─┬─► MOSFET drains, motor phases
       └─► LMR54406DBVR buck ─► +10V ─┬─► 4x gate driver
                                      └─► TLV76733DRVR ─► +3V3 ─► 4x MCU, INA186
```

U13 steps down to a nominal 10 V. The recommended NSG2065Q supply range
is 8-20 V at pin 4 (VCC). See the [2S limit](README.md#specifications).

## Key parts

| Function | Ref | Part | LCSC | Note |
|---|---|---|---|---|
| Motor MCU, x4 | U2, U5, U7, U9 | AT32F421G8U7, QFN-28 | C2765098 | One per channel |
| Gate driver, x4 | U4, U6, U8, U10 | NSG2065Q, QFN-24 | C41414478 | Standard footprint. Exposed pad 25 tied to GND, 15 Ω gate resistors |
| Power MOSFET, x24 | Q1-Q24 | SP40N01GHNK, PDFN-8L 5x6 | C22385416 | 40 V, 6 per channel. Standard 5x6 DFN footprint. |
| Current sense amp | U12 | INA186A3IDCKR, SC-70-6 | C2058245 | 100 V/V, board level high side |
| Current shunt, x2 parallel | Rsense1, Rsense2 | 0.2 mOhm 2512 | C695806 | 0.1 mOhm combined |
| Buck | U13 | LMR54406DBVR, SOT-23-6 | C5219316 | 1.1 MHz, 0.6 A; FB 115k/10k against 0.8 V for 10.0 V out |
| Buck inductor | U14 | FTC160808S4R7MBCA | C46594347 | 4.7 uH |
| LDO | U15 | TLV76733DRVR, WSON-6 | C2848334 | +10 V to +3V3 |
| Connector | J1 | SM08B-SRSS-TB, JST SH 8-pin | C160407 | Also broken out as solder pads. |
| Bulk electrolytic. | / | 470 uF 50V | / | To be installed on the battery connector by the user. |
| Bulk ceramic | C2, C3, C6, C200-C248 | 4.7 uF 1206, X7R 50 V | C380366 | 52 fitted, root sheet |

## Connectors and I/O

Betaflight Standard:

| Pin | Net | Function |
|---|---|---|
| 1 | +BATT | Battery positive after the shunt |
| 2 | GND | Ground |
| 3 | /CURR | Analog board current, 10 mV/A via R73 |
| 4 | NC | Unused |
| 5 | /M1 | DShot, channel 1 |
| 6 | /M2 | DShot, channel 2 |
| 7 | /M3 | DShot, channel 3 |
| 8 | /M4 | DShot, channel 4 |

Pin 4 is the dedicated telemetry pin in the Betaflight 8-pin standard and is
intentionally left unconnected: telemetry rides the motor signal lines over
bidirectional extended DShot instead. J1 pin 4 and the solder pad marked `X`
(U3 pad 6) are separate, unconnected pads. Each motor signal goes through
220 Ω to PB4 (pin 25) on its own MCU.

## Firmware

AM32. The version it ships with, the newest version tested, the bootloader and
how to update: [README](README.md#firmware-and-first-power-up), the one place.
opendrone.be reads that table (`npm run sync:specs` in OpenDrone-Web), so keep
its row names. Never flash a generic AT32 target. First flash with an ST-LINK:
[flash script of the OpenESC-20x20](https://github.com/OpenDrone-hw/OpenESC-20x20/blob/main/hardware/flash_openesc20.sh).

## Repo

| | |
|---|---|
| Maintainer | @Just4Stan (Discord: juststan_) |
| KiCad project | `hardware/4in1.kicad_pro` |
| Root schematic | `hardware/4in1.kicad_sch` (power, current sense, connector) plus `hardware/ESC.kicad_sch`, one channel instantiated 4x |
| Board | `hardware/4in1.kicad_pcb` |
| Local library | `hardware/components.kicad_sym`, `hardware/4in1ESC-30x30.pretty/`, `hardware/4in1ESC-30x30.3dshapes/`. Old libraries: use them, add no new parts. They also hold `C_0402_WIDE` (the board's 0402 footprint for the 50 V 100 nF caps) and byte-identical copies of the KiCad 3D models the board uses that `KiCad-Library` does not carry. Every 3D model resolves through `${KIPRJMOD}` or `OPENDRONE_LIB`, none through KiCad's machine-global model folders. The footprint library links of the standard passives and test points still name KiCad's own libraries (`Resistor_SMD`, `Capacitor_SMD`, `TestPoint`), which the project `fp-lib-table` does not list; the board keeps its own copies of those footprints |
| Shared library | `hardware/KiCad-Library/`, pinned submodule of [OpenDrone-hw/KiCad-Library](https://github.com/OpenDrone-hw/KiCad-Library), nickname `OpenDrone`; 3D models and exact component datasheets resolve through `OPENDRONE_LIB` |
| Design rules | `hardware/4in1.kicad_dru` |

The project is named `4in1`, not after the repo. Renaming it would break the
fab archive names, the release assets and the website board art, so it stays.

## Environment

```sh
# schematic and board checks
kicad-cli sch erc hardware/4in1.kicad_sch
kicad-cli pcb drc --schematic-parity --refill-zones hardware/4in1.kicad_pcb

# netlist, for scripted analysis
kicad-cli sch export netlist --format kicadsexpr -o /tmp/4in1.net hardware/4in1.kicad_sch
```

## Rules

The [OpenDrone board rules](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#board-rules) apply. Only what differs for this board is listed here.

## Revisions

Per revision, with what changed: [releases](https://github.com/OpenDrone-hw/OpenESC-30x30/releases).
