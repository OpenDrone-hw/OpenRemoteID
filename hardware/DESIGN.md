# OpenRemoteID design boundary

This document separates the checked-in design from intended behaviour. The
KiCad files are authoritative for implemented hardware.

## Checked-in hardware

`OpenRemoteID.kicad_sch` and `OpenRemoteID.kicad_pcb` contain these placed
devices:

| Reference | Value | Intended role |
| --- | --- | --- |
| `U2` | ESP32-C3-MINI-1-N4 | processor and 2.4 GHz radio |
| `U3` | ATGM336H-5NR-32 | GNSS receiver |
| `LDO2` | ME6211C33M5G-N | 5 V to 3.3 V regulation |
| `RF2` | CONUFL001-SMD-T | GNSS antenna connector |
| `SW2` | B3U-1000P | user input |
| `LED2` | 16-213/GHC-YR1S1/3T | status indication |
| `D1` | SS14 | reverse-polarity protection in the 5 V feed |
| `D2` | USBLC6-2SC6 | ESD protection on the FC UART solder pads |
| `R1` | 10k | EN pull-up |
| `R2` | 10k | BOOT button pull-up (GPIO9) |
| `R3` | 330 | LED series resistor |
| `R4` | 10k | GNSS nRESET pull-up |
| `R5` | 10k | GNSS ON/OFF pull-up |
| `C1` | 10µ | LDO input decoupling |
| `C2` | 10µ | LDO output decoupling |
| `C3` | 100n | ESP32 3V3 decoupling |
| `C4` | 10µ | ESP32 bulk capacitor |
| `C5` | 1µ | EN RC (with R1) |
| `C6` | 10µ | GNSS VCC decoupling |
| `TP1` | solder pad | 5 V input from flight controller |
| `TP2` | solder pad | ground |
| `TP3` | solder pad | FC TX to ESP RX |
| `TP4` | solder pad | FC RX from ESP TX |

The PCB is 1.6 mm, two copper layers, with six footprints and no tracks, vias or
copper zones; it has not yet been updated with the new schematic components.
The schematic is electrically complete and reports 0 ERC violations (see
`OpenRemoteID.kicad_pro` for the project's ERC severity configuration).
Board dimensions, current draw, BOM price and RF performance are still not
treated as verified product specifications.

## Design intent

The concept is a standalone module that derives 3.3 V from a 5 V input, obtains
position and time from the GNSS receiver, and broadcasts Remote ID messages from
the ESP32-C3. Intended external interfaces are 5 V, ground, UART RX/TX and a
passive GNSS antenna on U.FL. Firmware and its protocol behaviour are not
implemented in this repository.

## Validation baseline

Run checks with KiCad 10:

```sh
kicad-cli sch erc --exit-code-violations hardware/OpenRemoteID.kicad_sch
kicad-cli pcb drc --schematic-parity --exit-code-violations hardware/OpenRemoteID.kicad_pcb
```

The current ERC baseline is 0 violations. There is no passing DRC,
manufacturing package, prototype measurement, firmware test or regulatory test
evidence in the repository.

## Regulatory boundary

ASTM F3411 and EN 4709-002 are design targets. Do not describe the module as
compliant, certified, approved or legal for sale until product-level evidence
and the required declarations exist. Component approvals are input evidence,
not a finished-product conclusion.

## Datasheets

Linked at the source, not copied into this repository. Placed devices first.

| Part | Ref | Datasheet |
|---|---|---|
| ESP32-C3-MINI-1-N4 | U2 | [Espressif module datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-c3-mini-1_datasheet_en.pdf), [ESP32-C3 SoC datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-c3_datasheet_en.pdf) |
| ATGM336H-5NR32 | U3 | [LCSC C5117921](https://www.lcsc.com/datasheet/C5117921.pdf) |
| ME6211C33M5G-N | LDO2 | [LCSC C82942](https://www.lcsc.com/datasheet/C82942.pdf) |
| ATGM336H-5N31 | not placed | [LCSC C90770](https://www.lcsc.com/datasheet/C90770.pdf) |
| ATGM332D-5NR32 | not placed | [LCSC C3037611](https://www.lcsc.com/datasheet/C3037611.pdf) |
| USBLC6-2SC6 | D2 | [STMicroelectronics](https://www.st.com/resource/en/datasheet/usblc6-2.pdf) |
