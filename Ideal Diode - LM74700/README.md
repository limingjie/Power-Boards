# 2-Channel Ideal Diode - LM74700

A 2-channel Ideal Diode project.

- **Voltage**: 24V / 33V
- **Current**: 15A

## Schematic

![schematic](./Schematic.png)

## PCB

![3D](./3D.png)

### Top

![PCB - Top](./PCB_Top.png)

### Bottom

![PCB - Bottom](./PCB_Bottom.png)

## Bill of Materials — LM74700 Dual-Channel Power ORing

| Designator | Part / Function        | 24V Version    | 33V Version    | Package    | Qty | Notes                                                                     |
| ---------- | ---------------------- | -------------- | -------------- | ---------- | --- | ------------------------------------------------------------------------- |
| U1, U2     | Ideal Diode Controller | LM74700QDBVRQ1 | LM74700QDBVRQ1 | SOT-23-6   | 2   | 3.9–65V, low IQ reverse battery protection                                |
| Q1, Q2     | NMOS                   | NCEP6080AG     | NCEP6080AG     | DFN5×6-8L  | 2   | Vds=60V, Id=80A, Rds(on) ≤4.0mΩ@10V / ≤4.5mΩ@4.5V                         |
| D1, D2     | TVS                    | SMBJ24A        | SMBJ33A        | DO-214AA   | 2   | Uni-directional; use CA suffix if connector lacks reverse-polarity keying |
| C_VCAP     | VCAP Cap               | 470nF 50V      | 470nF 50V      | 0805       | 2   | Unchanged — only sees 13V, must be ≥ 10 × Ciss(MOSFET)                    |
| C_IN/C_OUT | Bypass Cap             | 100nF 50V      | 100nF 100V     | 0603       | 4   | 2 per channel, at ANODE/CATHODE pins                                      |
| C_HF       | High-Freq Bypass       | 100nF 50V      | 100nF 100V     | 0603       | 1   |                                                                           |
| C_MLCC     | Mid-Freq Bypass        | 10µF 50V       | 10µF 63V       | 1206       | 1   | Non-critical, may be DNP on either version                                |
| C_Bulk     | Bulk Cap               | 100µF 50V      | 100µF 63V      | THT 8×12mm | 1   | Standard electrolytic — no ultra-low-ESR/solid-polymer type               |
