# Dual-Rail Adjustable Low-Noise Power Supply - SGM2211 + SGM2209

A ±1.2V–19V adjustable dual-rail linear power supply built around the SGM2211 (positive ADJ LDO) and SGM2209 (negative ADJ LDO), with a π-type LC input filter for switching-supply front ends.

- **Input**: Vout + ~1–2V headroom, up to ±20V/±24V absolute max
- **Output**: ±1.2V to ±19V, continuously adjustable, symmetric or independent per rail
- **Output Current**: up to 500mA per rail @ 1V dropout

## Schematic

![schematic](./Sch.png)

## PCB

![3D](./3D.png)

### Top

![PCB Top](./PCB_Top.png)

### Bottom

![PCB Bottom](./PCB_Bottom.png)

## Bill of Materials

| Designator   | Part / Function             | Value / Part Number    | Package   | Qty | Notes                    |
| ------------ | --------------------------- | ---------------------- | --------- | --- | ------------------------ |
| U1           | Positive ADJ LDO            | SGM2211-ADJXN5G/TR     | SOT-23-5  | 1   | Marking: **C2F**xx       |
| U2           | Negative ADJ LDO            | SGM2209-ADJXN5G/TR     | SOT-23-5  | 1   | Marking: **MXF**xx       |
| R1           | ADJ divider, adjustable leg | 100kΩ, 3296 trimmer    | THT       | 2   |                          |
| R2           | ADJ divider, fixed leg      | 5.1kΩ                  | 0603      | 2   |                          |
| Cin1 / Cout1 | HF bypass MLCC              | 100nF 50V              | 0603      | 4   |                          |
| Cin2 / Cout2 | Bulk MLCC                   | 10µF 25V               | 1206      | 4   |                          |
| Cin3         | Input bulk cap              | 10µF 50V solid polymer | THT 5×8mm | 2   |                          |
| Cadj         | Feed-forward cap            | 1µF                    | 0603      | 1   | For SGM2211 only         |
| L            | Filter inductor             | 10µH, SWPA5040S100MT   | 5040      | 2   | π-filter cutoff≈16–20kHz |

Output formula: **Vo = ±1.2V × (1 + R1/R2)**
