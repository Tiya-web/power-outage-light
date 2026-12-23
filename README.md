# power-outage-light

A 2-layer emergency lighting PCB that charges a single-cell Li-ion battery over USB-C and automatically switches on an LED when wall power drops.

**Power:** 5 V USB-C input charging a protected 3.7 V 18650 Li-ion cell, with a manual slide switch to turn the light off when not in use.  
**Main parts (v1):** USB-C power-only receptacle (with dual 5.1 kΩ CC resistors), MCP73831 Li-ion charger IC, AO3401A P-channel MOSFET outage switch, and bright white LEDs.

## Why I Built It
During a campus power outage, losing power meant losing both light and phone battery when messages mattered most—and outages are also common back home in Ghana. Version 1 focuses on automatic battery-backed lighting with no microcontroller; Version 2 will add a 3.7 V → 5 V boost converter to charge a phone.

## How It Works
- **USB-C connected:** The MCP73831 charges the 18650 cell at ~500 mA while the 5 V rail holds the AO3401A P-channel MOSFET gate high (off).
- **USB-C disconnected (outage):** A 100 kΩ pull-down resistor pulls the MOSFET gate to ground, turning the switch on and powering the LEDs from the battery.

## Repo Structure
- `hardware/` — KiCad project files (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`)
- `docs/` — Schematic PDF, 3D renders, board photos, and demo video link
- `bom.md` — Bill of Materials and datasheet links

## Next Milestones
- [ ] Phase 2: Verify datasheets & stock, finalize `bom.md`
- [ ] Phase 3: Schematic & ERC
- [ ] Phase 4–6: Footprints, placement, routing & DRC
- [ ] Phase 7–8: Order boards, assemble, and test
