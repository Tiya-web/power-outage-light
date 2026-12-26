# Bill of Materials (Version 1)

*Note: Suggested starting parts picked for easy hand-soldering (SOT-23 / 0805 or larger). Verify stock and exact footprints against each datasheet before PCB layout.*

| Part | Suggested Choice | Package / Footprint | Qty | Purpose | Datasheet / Stock Link |
| :--- | :--- | :--- | :---: | :--- | :--- |
| USB-C connector | USB4125-GF-A (power-only USB-C receptacle) | SMD / THT (verify part) | 1 | 5 V input from phone charger | *TBD* |
| CC resistors | 5.1 kΩ | 0805 | 2 | Signals USB-C charger to supply 5 V | *TBD* |
| Charger chip | MCP73831-2 (charges to 4.20 V) | SOT-23-5 | 1 | Single-cell Li-ion charger (up to 500 mA) | *TBD* |
| Charge current resistor | 2 kΩ (PROG pin) | 0805 | 1 | Sets ~500 mA charge current (I = 1000 / R in kΩ) | *TBD* |
| Charge indicator LED | Any small LED | 0805 or 3 mm | 1 | Lights while charging (STAT pin) | *TBD* |
| Charge indicator resistor | 470 Ω | 0805 | 1 | Limits current for the charge LED | *TBD* |
| Charger capacitors | 4.7 µF | 0805 | 2 | Input (VDD) and output (VBAT) decoupling | *TBD* |
| Battery holder | Keystone 1042 (18650 holder, protected cell) | Through-hole | 1 | Holds 3.7 V protected Li-ion cell | *TBD* |
| Outage switch | AO3401A (P-channel MOSFET) | SOT-23 | 1 | Turns LED on when USB 5 V drops | *TBD* |
| Gate resistor | 100 kΩ | 0805 | 1 | Pulls MOSFET gate low on outage | *TBD* |
| Emergency LEDs | Bright white LEDs + resistors (values TBD) | 0805 / THT | 1–2 sets | Emergency lighting output | *TBD* |
| On/off switch | OS102011MS2QN1 (small slide switch) | THT / SMD (verify part) | 1 | Manual cutoff between battery and light | *TBD* |

Not on the board: 1 × protected 18650 Li-ion cell.
