# Dual-Channel Ideal Diode Power ORing - LM74700

A dual-channel automatic power ORing board using LM74700 ideal diode controllers, seamlessly switching between two DC inputs (e.g. battery + USB-PD) without manual intervention or diode voltage drop, rated 15A at 24V or 33V with passive cooling only (no heatsink required).

- **Voltage**: 24V / 33V
- **Current**: 15A continuous, no heatsink

## Schematic

![schematic](./Sch.png)

## PCB

![3D](./3D.png)

### Top

![PCB - Top](./PCB_Top.png)

### Bottom

![PCB - Bottom](./PCB_Bottom.png)

## Bill of Materials

| Designator | Part / Function        | 24V Version      | 33V Version                   | Package    | Qty | Notes                                                                                                                          |
| ---------- | ---------------------- | ---------------- | ----------------------------- | ---------- | --- | ------------------------------------------------------------------------------------------------------------------------------ |
| U1, U2     | Ideal Diode Controller | LM74700QDBVRQ1   | LM74700QDBVRQ1                | SOT-23-6   | 2   | 3.9–65V, low I_Q reverse battery protection                                                                                    |
| Q1, Q2     | NMOS                   | NCEP6080AG       | NCEP6080AG                    | DFN5×6-8L  | 2   | Vds=60V, Id=80A, Rds(on) ≤4.0mΩ@Vgs=10V / ≤4.5mΩ@Vgs=4.5V                                                                      |
| D1, D2     | TVS                    | SMBJ24CA         | SMBJ33CA                      | SMB        | 2   |                                                                                                                                |
| C_VCAP     | VCAP Cap               | 470nF 50V        | 470nF 50V                     | 0805       | 2   | Only sees 13V across VCAP–ANODE, independent of bus voltage. Must be ≥ 10 × Ciss(MOSFET)                                       |
| C_IN/C_OUT | Bypass Cap             | 100nF 50V        | 100nF 100V                    | 0603       | 4   | 2 per channel, placed at ANODE/CATHODE pins                                                                                    |
| C_HF       | High-Freq Bypass       | 100nF 50V        | 100nF 100V                    | 0603       | 1   | **DNP by default** — redundant with C_MLCC once a full ground plane is present; can cause anti-resonance if both are populated |
| C_MLCC     | Mid-Freq Bypass        | 10µF 50V         | DNP / 10µF 63V / 2×4.7µF 100V | 1206       | 0–2 | Non-critical bypass; 100V/10µF in 1206 is hard to source, see notes below                                                      |
| C_Bulk     | Bulk Cap               | 100µF 50V        | 100µF 63V                     | THT 8×12mm | 1   | Standard electrolytic — do **not** substitute ultra-low-ESR/solid-polymer types                                                |
| P1–P3      | Connector              | XT60PB / XT30UPB | XT60PB / XT30UPB              | THT        | 3   | Dual footprint — populate XT60, XT30, or solder wire directly                                                                  |

## Increasing Current Capacity

The board is rated 15A with no heatsink. Based on measured Rds(on) (~3.6mΩ at 25°C, matching the NCEP6080AG typical spec) and the datasheet's Rdson-vs-Tj curve (~0.6%/°C), 15A yields a junction temperature of roughly 91°C at 40°C ambient — about 59°C of margin below the 150°C limit. This assumes θJA ≈ 45°C/W for the DFN5×6 pad on PCB copper, which has not been directly measured; it is an estimate based on published application notes for this package family.
