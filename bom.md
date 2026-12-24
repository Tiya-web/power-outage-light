# Bill of Materials (Version 1)

*Note: Suggested starting parts picked for easy hand-soldering (SOT-23 / 0805 or larger). Verify stock and exact footprints against each datasheet before PCB layout.*

| Part | Suggested Choice | Package / Footprint | Qty | Purpose | Datasheet / Stock Link |
| :--- | :--- | :--- | :---: | :--- | :--- |
| USB-C connector | Power-only USB-C receptacle | SMD / THT (verify part) | 1 | 5 V input from phone charger | *TBD* |
| CC resistors | 5.1 kΩ | 0805 | 2 | Signals USB-C charger to supply 5 V | *TBD* |
| Charger chip | MCP73831 | SOT-23-5 | 1 | Single-cell Li-ion charger (up to 500 mA) | *TBD* |
| Charge current resistor | 2 kΩ (PROG pin) | 0805 | 1 | Sets ~500 mA charge current | *TBD* |
| Charge indicator | LED + current-limiting resistor | 0805 | 1 set | STAT pin charging indicator | *TBD* |
| Charger capacitors | Per datasheet typical application | 0805 | *TBD* | Input and output decoupling | *TBD* |
| Battery holder | 18650 holder (protected cell) | Through-hole | 1 | Holds 3.7 V protected Li-ion cell | *TBD* |
| Outage switch | AO3401A (P-channel MOSFET) | SOT-23 | 1 | Turns LED on when USB 5 V drops | *TBD* |
| Gate resistor | 100 kΩ | 0805 | 1 | Pulls MOSFET gate low on outage | *TBD* |
| Emergency LEDs | Bright white LEDs + resistors | 0805 / THT | 1–2 sets | Emergency lighting output | *TBD* |
| On/off switch | Small slide switch | THT / SMD (verify part) | 1 | Manual cutoff between battery and light | *TBD* |
1 × MCP73831, the "-2" version (charges to 4.20 V, the standard for Li-ion cells), SOT-23-5
2 × 4.7 µF capacitors (0805)
1 × 2 kΩ resistor (0805)
1 × 470 Ω resistor (0805)
1 × LED for charge status (0805 or 3 mm)
