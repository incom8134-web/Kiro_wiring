# HAEBOT EV battery power system

[English](README.md) | [한국어](README.ko.md)

**Rev B, 2026-11-26. Proposed wiring, not yet validated on hardware.** 12 V 45 Ah VOLTON lithium-ion battery.
Both new arms use 12 V servos. One latching NC E-stop controls the DC contactor, and one Matek I2C-INA-BM
measures battery discharge. There is no START/RESET button, holding loop or safety controller.

<p align="center">
  <img src="exports/HAEBOT_EV_PHOTO_WIRING_01.jpg" alt="Power harness" width="900">
</p>

## Contents

| Folder | What is in it |
|---|---|
| [`exports/`](exports) | Photo wiring guide (PDF, 3 pages, English and Korean), page images, block diagram, schematic PDF, netlist, ERC |
| [`bom/`](bom) | Bill of materials: xlsx and PDF, English and Korean. 22 lines, 2,579,540 KRW |
| [`kicad/`](kicad) | KiCad 10 project (`HAEBOT_EV.kicad_pro`), local symbols |
| [`block-diagrams/`](block-diagrams) | Editable SVG block diagrams |
| [`docs/`](docs) | [Wiring connections](docs/wiring_connections.md) ([한국어](docs/wiring_connections.ko.md)), [protection plan](docs/power_distribution_and_protection.md), [power budget](docs/power_budget.md), [assembly](docs/assembly_instructions.md) |
| [`photo-wiring/`](photo-wiring) | Component photos and Korean labels for the photo guide |
| [`tools/`](tools) | Scripts that generate the diagrams and the photo guide |

## Power path

```text
BT1 battery + -> F1 main fuse -> SW1 disconnect -> U6 Matek BAT+ -> ESC+ -> battery bus
  bus -> K1 main contact -> U3 regulated 12.0 V -> FB1: F11 wheels, F12 arm 1, F13 arm 2
  bus -> F3 5 A -> Jetson DC jack (stays powered after E-stop)
  bus -> F4 10 A -> EA75-5V -> FB2: F21 hub 1, F22 hub 2, F23 monitor + auxiliary feed
  bus -> F5 control fuse -> S1 latching NC E-stop -> K1 coil -> POWER_GND
U6 SDA / SCL -> Jetson I2C
```

Every return has its own wire to the battery-negative star bus. U6's high-current pads carry the main positive
current; its small JST connector carries 5 V electronics power and I2C only.

## E-stop

S1 is a positive-opening NC mushroom that locks down when pressed and releases with a twist. Released, it powers the
K1 coil. Pressed, it opens the coil circuit and K1 cuts power to the wheels and both arms. The Jetson, hubs and
monitor stay powered.

**Twisting S1 to release restores motor power immediately. There is no restart interlock.** Clear motor commands
before releasing. Cutting power also removes arm holding torque, so support the arms during tests. A single
contactor is a prototype power cut, not a validated safety system: a welded K1 contact defeats it.

## Open items

- Battery: cell configuration, voltage range, BMS current limits and discharge connector.
- Charger and charging connector.
- K1: manufacturer, continuous coil duty, coil current and polarity, DC breaking rating, suppression. Final F1, F5, SW1 and U3 values.
- U6: fitted INA228 or INA238, Jetson I2C header pins, logic levels, pull-ups and software.
- Hub 1 input voltage and plug, and whether a second hub is fitted.
- 12 V servo current, measured on the real arms.

## Regenerating outputs

```bash
kicad-cli sch export pdf --no-background-color kicad/HAEBOT_EV.kicad_sch -o exports/HAEBOT_EV_SCHEMATIC.pdf
kicad-cli sch export netlist kicad/HAEBOT_EV.kicad_sch -o exports/HAEBOT_EV_NETLIST.net
python tools/render_block_diagrams.py
python tools/render_photo_wiring.py
python tools/render_photo_wiring.py --lang ko
```

The scripts need Python with ReportLab, Pillow and pypdf, and the Windows Malgun Gothic fonts. KiCad 10 or newer.
The photo guide also writes large SVG files to `block-diagrams/`; they are not tracked.

Manufacturer references: [Matek I2C-INA-BM](https://www.mateksys.com/?portfolio=i2c-ina-bm),
[VOLTON 12 V 45 Ah](https://www.voltonbattery.com/12v/?idx=407)
