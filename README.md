# Biomedical Instrumentation Board

Hardware design files, fabrication files, and bill of materials for the **Biomedical Instrumentation Board**, an Arduino UNO R4 WiFi shield for teaching biopotential (ECG, EMG, EEG-band), pressure, and optical (photoplethysmography) measurements. It was developed for BMEG 420L (Biomedical Instrumentation Laboratory) at West Virginia University.

| Looking for… | Go to |
|---|---|
| **Acquisition software** (Windows desktop app and Arduino UNO R4 WiFi reference firmware) | [WVU Bioinstrumentation Studio](https://github.com/danielduqueurrego/wvu-bioinstrumentation-studio) |
| **Online PCB project** (view and edit the boards in EasyEDA) | [OSHWLab: Biomedical Instrumentation Board](https://oshwlab.com/dd00055/biomedical-instrumentation-board) |
| **Hardware files** (this repository) | the folders listed below |

> This repository previously held the acquisition software. That code now lives in WVU Bioinstrumentation Studio; the earlier versions remain available in this repository's commit history.

<p align="center">
  <img src="images/assembled_board.png" width="700" alt="Assembled main board on an Arduino UNO R4 WiFi">
</p>

> **Safety.** This is an educational and prototyping tool, **not a medical device**. It has no galvanic isolation and has not been tested against medical electrical safety standards. When electrodes are attached to a person, power the Arduino from a laptop running on battery with its charger unplugged, and do not connect mains-powered equipment to the circuit at the same time.

## Boards

The EasyEDA Pro project contains seven boards:

| Board | Function | Copper layers | Outline (mm) |
|---|---|---|---|
| Main board (AD8232) | Arduino shield: AD8232 front end (U3), 3.5-mm electrode jack (J11), filter-module socket (J3), MPXV5100DP pressure sensor (U1), XGZP160 footprint (U2), gain-select DIP switch (SW3), 12-position JST expansion connector (J12) | 4 | 68.6 × 53.3 |
| ECG module | Plug-in high-pass + low-pass filter for the AD8232 | 4 | 20.3 × 19.8 |
| EMG module | Same topology, EMG component values | 4 | 20.3 × 19.8 |
| EEG module | Same topology, EEG-band component values | 4 | 20.3 × 19.8 |
| 60 Hz notch module | Optional twin-T notch with TLV9062 buffers; stacks on a filter module output | 4 | 20.3 × 19.8 |
| Pulse-oximetry module | SFH 7050A sensor (U2) and ADA4352-2 dual transimpedance amplifier (U1); connects to J12 with a 12-wire cable | 4 | 26.2 × 15.4 |
| Photodiode board | SFH 2200 photodiode (D1) for transmission measurements; connects to the pulse-oximetry module with a 4-position FPC cable | 2 | 6.9 × 15.4 |

The filter topology and component values of the ECG, EMG, and EEG modules follow the open-source AD8232 circuits of Mendes Junior et al., *AD8232 to Biopotentials Sensors: Open Source Project and Benchmark*, Electronics 12(4):833 (2023), https://doi.org/10.3390/electronics12040833.

| Part | ECG | EMG | EEG |
|---|---|---|---|
| R1, R2 (high-pass) | 4.7 MΩ | 200 kΩ | 1.5 MΩ |
| R3 (compensation) | 680 kΩ | 27 kΩ | 200 kΩ |
| C1, C2 (high-pass) | 470 nF | 470 nF | 470 nF |
| R4 / R5 (low-pass) | 180 kΩ / 180 kΩ | 330 kΩ / 1 MΩ | 470 kΩ / 180 kΩ |
| C3 / C4 (low-pass) | 3.3 nF / 22 nF | 270 pF / 1 nF | 10 nF / 68 nF |
| R6 / R7 (gain) | 1 MΩ / 100 kΩ | 1 MΩ / 100 kΩ | 150 kΩ / 22 kΩ |
| Nominal high-pass corner | 0.72 Hz | 16.9 Hz | 2.26 Hz |
| Low-pass −3 dB (low-pass stage) | 112.6 Hz | 512 Hz | 18.2 Hz |
| Nominal passband gain | 60.8 dB | 60.8 dB | 57.9 dB |

## Folder contents

| Path | Contents |
|---|---|
| `easyeda/ProPrj_Biomedical_Instrumentation_Board_2026-12-02.epro2` | Editable EasyEDA Pro project (schematics and PCB layouts of all seven boards). Import it into EasyEDA Pro (desktop or web). |
| `gerbers/Gerber_<Board>_2026-12-02.zip` | Fabrication files (Gerber + drill), one archive per board, ready to upload to a PCB manufacturer. |
| `schematics/<Board>_schematic.pdf` | PDF schematics, for viewing without EasyEDA. |
| `bom/BOM_board_set.csv` | Editable bill of materials: designators, part numbers, suppliers, quantities, and unit prices. |
| `bom/Supplementary_BOM_Tables.pdf` | Per-board BOM tables comparing the design part numbers with the parts purchased. |
| `images/` | Photographs of the assembled board and PCB renders. |
| `enclosure/PulseOx_Housing.stl` | Print-ready model of the fingertip housing for the pulse-oximetry module and photodiode board (64.2 × 45.1 × 11.4 mm). |
| `enclosure/PulseOx_Housing.step` | Editable neutral CAD model of the housing (opens in any CAD program). |
| `enclosure/PulseOx_Housing_assembly.step` | Housing with the pulse-oximetry module, photodiode board, and FPC cable in place, for checking fit. |
| `enclosure/PulseOx_Housing_Fusion.f3z` | Autodesk Fusion source archive of the assembly (File → Open → Open from my computer in Fusion). |

The housing is printed in a flexible filament (black TPU 95A on an Ultimaker S5 was used for the course kits). It opens like a clip: the pulse-oximetry module sits in a pocket, and the photodiode board press-fits onto two printed pins so that the SFH 2200 faces the SFH 7050A across the fingertip.

## Building a board set

1. **Order the PCBs** from the Gerber archives. The boards above were made by JLCPCB; the main board, the filter, notch, and pulse-oximetry modules are four-layer boards, and the photodiode board is two-layer. A solder-paste stencil is recommended for the main board and the pulse-oximetry module.
2. **Buy the components** in `bom/BOM_board_set.csv`. One board set (main board, three filter modules, notch module, pulse-oximetry module, photodiode board, and cables) cost about **USD 60** in parts and PCBs at the prices paid for the course kits in 2025–2026, excluding the Arduino (about USD 25), shipping, duties, and taxes.
3. **Assemble the surface-mount parts.** The AD8232 (LFCSP-20) and ADA4352-2 (LFCSP-16) are difficult to solder with an iron; use solder paste with reflow or hot air. Clean flux residue around the high-value resistors of the filter and notch modules (1.5–10 MΩ).
4. **Install the through-hole connectors**: the Arduino stacking headers (J1, J2, J9, J10) and sockets J3–J8, J11, J12 on the main board; J1 and J2 on each filter module (J2 on the bottom side); J1 and J2 on the notch module.
5. **Make the cables**: a 12-position JST PHD cable (two PHDR-12VS housings, SPHD-001T-P0.5 crimps, wired pin 1 to pin 1) between J12 on the main board and J1 on the pulse-oximetry module, and a 4-position 0.5-mm FPC cable between the pulse-oximetry module (J2) and the photodiode board (J1).
6. **Check before power-up**: no shorts between 5 V, 3.3 V, and ground; with SW1 closed, LED2 lights and the REF pin of J3 reads about 1.65 V.

Full build and operation instructions are in the accompanying article (in preparation for *HardwareX*).

## Licenses

- **Hardware** (EasyEDA project, Gerber files, schematics, enclosure): [CERN Open Hardware Licence Version 2 – Strongly Reciprocal (CERN-OHL-S-2.0)](LICENSE-HARDWARE.txt).
- **Documentation** (this README, bill of materials, images): [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](LICENSE-DOCUMENTATION.txt).
- The acquisition software is licensed separately in [WVU Bioinstrumentation Studio](https://github.com/danielduqueurrego/wvu-bioinstrumentation-studio).
- The West Virginia University logo on the PCB silkscreen is a trademark of the university and is not covered by these licenses.

## Links

- OSHWLab project: https://oshwlab.com/dd00055/biomedical-instrumentation-board
- Software: https://github.com/danielduqueurrego/wvu-bioinstrumentation-studio
- Author: Daniel Duque Urrego, West Virginia University
