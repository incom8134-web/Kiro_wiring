# HAEBOT / KIRO: EV battery wiring

**English** | [한국어](README.ko.md)

Power and control wiring for **HAEBOT** (also called **KIRO**), a mobile dual-arm robot with a Jetson Orin Nano,
two follower and two leader arms on 12 V STS3215 servos, and a mecanum base. The power source is a
12 V 45 Ah VOLTON lithium-ion battery.

<p align="center">
  <img src="kiro-wiring-2/ev-battery-haebot/exports/HAEBOT_EV_PHOTO_WIRING_01.jpg" alt="Power harness: battery, fuse, contactor, E-stop, Jetson, fuse boxes and servo adapters" width="900">
</p>

## Where to start

| I want to | Open |
|---|---|
| See how it is wired | [Photo wiring guide (PDF, 3 pages)](kiro-wiring-2/ev-battery-haebot/exports/HAEBOT_EV_PHOTO_WIRING_GUIDE.pdf) |
| See the power and control overview | [Block diagram (PDF)](kiro-wiring-2/ev-battery-haebot/exports/HAEBOT_EV_BLOCK_DIAGRAM.pdf) |
| Buy the parts | [Bill of materials (xlsx)](kiro-wiring-2/ev-battery-haebot/bom/HAEBOT_EV_BOM_20261127_Sanjev.xlsx), 22 lines, about 2.58 million KRW |
| Edit the circuit | [KiCad project](kiro-wiring-2/ev-battery-haebot/kicad/HAEBOT_EV.kicad_pro) |
| Read everything about the design | [EV battery design README](kiro-wiring-2/ev-battery-haebot/README.md) |

## Repository layout

```text
kiro-wiring-2/
  ev-battery-haebot/     the design: kicad, block-diagrams, exports, docs, bom, photo-wiring, tools
  shared/                KiCad symbol library used by the schematic
```

Older designs (AC/SMPS version, Anker SOLIX version), 3D models and the battery monitor are kept out of this
repository. Their history is still available in earlier commits.
