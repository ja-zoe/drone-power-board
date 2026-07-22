# Drone Power Board

A KiCad project for a drone power distribution board. It takes battery power,
distributes it to four ESCs, steps it down for the flight controller, and
measures battery current and voltage.

![Board top view](images/board-top.png)

![Board layout](images/board-layout.svg)

## Overview

* **Battery input:** J13/J14 solder pads
* **ESC power outputs:** J1 to J8, +/- pad pairs for four ESCs
* **5V regulator:** MPM3610 buck converter module (P1) feeding the flight
  controller via J11 (5V) and J10 (GND)
* **Current sensing:** ACS758ECB-200U hall effect current sensor (U1), output
  to the MCU via J9
* **Battery voltage tap:** J12 (VBat to MCU)

## Board specs

| Property | Value |
|---|---|
| Dimensions | 38.0 × 48.5 mm |
| Mounting holes | 4×, 30 × 30 mm spacing |
| Thickness | 1.775 mm |
| Layers | 2 |

<details>
<summary>Bottom view</summary>

![Board bottom view](images/board-bottom.png)

</details>

## Files

* `power-board.kicad_pro` - KiCad project
* `power-board.kicad_sch` - schematic
* `power-board.kicad_pcb` - PCB layout

Open with KiCad 9 or newer.

## Regenerating the board images

The images in `images/` are generated with the KiCad CLI (3D renders plus a
layer-stacked SVG layout view). Regenerate them with:

```sh
./scripts/export-board-images.sh
```
