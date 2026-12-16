# OpenRemoteID

Incomplete two-layer Remote ID hardware concept: an ESP32-C3-MINI-1 radio
module and an ATGM336H GNSS receiver. It has no firmware and is not a
validated, certified or released product. The KiCad files are the hardware
authority; `hardware/DESIGN.md` states the boundary between the checked-in
design and design intent and lists the placed devices.

Incutec team agents: read `~/Incutec/AGENTS.md` (or `$INCUTEC_WORKSPACE/AGENTS.md`) first.

## Architecture

Implemented: six placed devices, ESP32-C3-MINI-1-N4 (`U2`), ATGM336H-5NR-32
(`U3`), ME6211C33M5G-N (`LDO2`), U.FL (`RF2`), switch (`SW2`) and LED
(`LED2`). The PCB has no tracks, vias or copper zones, and ERC does not pass;
run it for the current findings.

Intended: 5 V input to a 3.3 V LDO; the GNSS receiver supplies position and
time to the ESP32-C3, which broadcasts Remote ID. External interface intent
is 5 V, ground, UART RX/TX and a passive GNSS antenna on U.FL. No firmware
source or interface contract is checked in.

Treat every other architecture, pin mapping, dimension, performance and
compliance statement as intent until the design or test evidence proves it.
Do not claim certification, compliance, approval, current draw, RF range,
board size or BOM cost without product-level evidence in this repository.
The Remote ID module research (`research/remote-id-modules.md`) is sourced reference material: a competitor claim or a component
datasheet does not establish product behaviour.

## Repo

| | |
|---|---|
| KiCad project | `hardware/OpenRemoteID.kicad_pro` |
| Root schematic | `hardware/OpenRemoteID.kicad_sch` |
| Board | `hardware/OpenRemoteID.kicad_pcb`, 2 copper layers, 1.6 mm |
| Shared library | `hardware/KiCad-Library/`, submodule of [OpenDrone-hw/KiCad-Library](https://github.com/OpenDrone-hw/KiCad-Library), nickname `OpenDrone`; exact component datasheets resolve through the project text variable `OPENDRONE_LIB` |
| Local datasheets | Linked from `hardware/DESIGN.md` "Datasheets"; no PDFs are vendored |
| Design boundary | `hardware/DESIGN.md` |

## Environment

```sh
# schematic and board checks
kicad-cli sch erc hardware/OpenRemoteID.kicad_sch
kicad-cli pcb drc --schematic-parity --refill-zones hardware/OpenRemoteID.kicad_pcb
git diff --check

# netlist, for scripted analysis
kicad-cli sch export netlist --format kicadsexpr -o /tmp/OpenRemoteID.net hardware/OpenRemoteID.kicad_sch
```

Report exact ERC and DRC results. Findings only become release-approved
through the reviewed limits in the OpenDrone
[release standard](https://github.com/OpenDrone-hw/.github/blob/main/RELEASES.md);
new types and increased counts block release preparation.

## Rules

The [Board rules](#board-rules) at the end of this file apply, a CI-checked copy of the [hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules) section. Only what differs for this board is listed here.

## By task

- Render the board for the README: `$KPY <hardware-tooling>/hardware/kicad/render_board.py hardware/OpenRemoteID.kicad_pcb --outdir images`, KiCad closed.

## Board rules

The same in every board repository, checked in CI. Edit only in
[hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules).

- **Never text-edit** `.kicad_sch`, `.kicad_pcb` or `.kicad_dru`. Use KiCad or
  the pcbnew API. kicad-skip loses KiCad 10 content: use a full S-expression
  parser, `kicad-cli sch upgrade --force`, then an ERC and netlist diff.
- **Close KiCad** before a script writes: it overwrites files on save and
  reads the library tables only at start.
- **Agents edit metadata only** (part numbers, datasheet links, text
  variables). They never change nets, wiring, routing, placement, footprints
  or a value that changes the circuit: a person does that by hand.
- **One person holds a layout at a time.** KiCad files do not merge: claim it
  on Discord first.
- **Run ERC and DRC** before every pull request, DRC with
  `--schematic-parity --refill-zones`. A new finding type or a higher count
  needs review before merge.
- **Project-local libraries only.** Place parts from `hardware/KiCad-Library`
  first (`PARTS-USED.md`), else import into `hardware/lib` with
  `<hardware-tooling>/hardware/kicad/import_part.py`, never raw `easyeda2kicad` output. A library update is its own reviewed commit, then DRC.
- **No suppliers, prices or quotes** in a repository.

On macOS `kicad-cli` is in `/Applications/KiCad/KiCad.app/Contents/MacOS/` and
`KPY`, KiCad's Python, is
`/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3`.
`<hardware-tooling>` is a checkout of Incutec hardware tooling.
Full guide: [CONTRIBUTING](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md).
