# Dual-Channel Ideal Diode Power ORing - LM74700

A dual-channel automatic power ORing board using LM74700 ideal diode controllers, seamlessly switching between two DC inputs (e.g. battery + USB-PD) without manual intervention or diode voltage drop, rated 15A at 24V or 33V with passive cooling only (no heatsink required).

- **Voltage**: 24V / 33V (see [Design Notes](#design-notes) for why 33V and not 40V)
- **Current**: 15A continuous, no heatsink
- **Connectors**: XT60 / XT30 / bare-wire — dual footprint, pick one at assembly

## Features

- Automatic, seamless switching — higher-voltage input wins, no user intervention
- Sub-microsecond reverse-current blocking (protects battery from over-voltage back-feed, protects PD trigger/adapter from battery back-feed)
- No forward-diode voltage drop — output tracks input to within tens of mV
- Passive cooling only — no heatsink required at rated current
- Dual footprint on every power connector: XT60, XT30, or solder directly to the plated through-holes

## Schematic

![schematic](./Schematic.png)

## PCB

![3D](./3D.png)

### Top

![PCB - Top](./PCB_Top.png)

### Bottom

![PCB - Bottom](./PCB_Bottom.png)

## Bill of Materials

| Designator | Part / Function        | 24V Version              | 33V Version                                    | Package    | Qty | Notes                                                                                                                          |
| ---------- | ---------------------- | ------------------------ | ---------------------------------------------- | ---------- | --- | ------------------------------------------------------------------------------------------------------------------------------ |
| U1, U2     | Ideal Diode Controller | LM74700QDBVRQ1           | LM74700QDBVRQ1                                 | SOT-23-6   | 2   | 3.9–65V, low I_Q reverse battery protection                                                                                    |
| Q1, Q2     | NMOS                   | NCEP6080AG               | NCEP6080AG                                     | DFN5×6-8L  | 2   | Vds=60V, Id=80A, Rds(on) ≤4.0mΩ@10V / ≤4.5mΩ@4.5V                                                                              |
| D1, D2     | TVS                    | SMBJ24A                  | SMBJ33A                                        | DO-214AA   | 2   | Uni-directional; use **CA** suffix if connector has no reverse-polarity keying                                                 |
| C_VCAP     | VCAP Cap               | 470nF 50V                | 470nF 50V (unchanged)                          | 0805       | 2   | Only sees 13V across VCAP–ANODE, independent of bus voltage. Must be ≥ 10 × Ciss(MOSFET)                                       |
| C_IN/C_OUT | Bypass Cap             | 100nF 50V                | 100nF 100V                                     | 0603       | 4   | 2 per channel, placed at ANODE/CATHODE pins                                                                                    |
| C_HF       | High-Freq Bypass       | 100nF 50V                | 100nF 100V                                     | 0603       | 1   | **DNP by default** — redundant with C_MLCC once a full ground plane is present; can cause anti-resonance if both are populated |
| C_MLCC     | Mid-Freq Bypass        | 10µF 50V                 | DNP, or 10µF 63V, or 2× 4.7µF 100V in parallel | 1206       | 0–2 | Non-critical bypass; 100V/10µF in 1206 is hard to source, see notes below                                                      |
| C_Bulk     | Bulk Cap               | 100µF 50V                | 100µF 63V                                      | THT 8×12mm | 1   | Standard electrolytic — do **not** substitute ultra-low-ESR/solid-polymer types                                                |
| P1–P3      | Connector              | XT60PB-M.G.Y / XT30UPB-M | XT60PB-M.G.Y / XT30UPB-M                       | THT        | 3   | Dual footprint — populate XT60, XT30, or solder wire directly                                                                  |

## Design Notes

**Why 33V and not 40V.** SMBJ40A clamps to 64.5V, leaving only 0.5V of margin against the LM74700's 65V absolute maximum rating — too thin to be reliable across TVS batch variation and transient overshoot. SMBJ33A clamps to 53.3V (11.7V margin) while allowing continued use of 60V, low-Rds(on) MOSFETs, so 15A capability is unaffected. A 40V TVS would also force 80V-rated MOSFETs, which roughly halves the current rating.

**TVS variant selection.** Use the uni-directional (`A` suffix) part on any connector with reverse-polarity keying, such as XT60 or XT30 — the connector geometry itself prevents reversal. Use the bi-directional (`CA` suffix, e.g. `SMBJ24CA` / `SMBJ33CA`) on unkeyed screw terminals or bare-wire connections, since a uni-directional TVS behaves as a plain forward diode if the input is reversed and will short the source.

**C_Bulk ESR requirement.** ESR should stay above roughly 100mΩ. This capacitor's job is to damp the LC resonance formed with upstream cable inductance during hot-plug events (e.g. an XT60 battery connector); an ultra-low-ESR or solid-polymer part is under-damped and will ring, which can trip the downstream supply's soft-start protection.

**C_MLCC (33V) sourcing.** 100V/10µF MLCCs in a 1206 footprint are uncommon. Options in order of preference: leave DNP (the 100µF bulk cap and 100nF bypass caps already cover the low- and high-frequency roles); populate a single 63V/1206 part if available; or place two 4.7µF/100V/1206 parts in parallel, which is easier to source than a single 100V/10µF part.

**MOSFET selection criteria**, if substituting Q1/Q2:
- Rds(on) rated at **VGS = 10V** (not 4.5V) — the LM74700's charge pump drives ~13V
- VGS rating ≥ ±15V
- Vth ≤ 2.5V
- DFN5×6 or similar package with an exposed drain pad for PCB-copper cooling
- Avoid Rds(on) significantly below the listed part — the LM74700's reverse-current detection threshold is a fixed −11mV, so lower Rds(on) raises the reverse current needed to trip protection. Do not parallel multiple MOSFETs per channel for the same reason.

## Layout Constraints

- Gate traces: short and wide — parasitic inductance slows turn-off and degrades reverse-current blocking speed
- C_VCAP placed away from the MOSFET — elevated temperature reduces ceramic capacitance
- No vias under the MOSFET thermal pad connecting to the bottom layer (pad is on the CATHODE net; bottom layer is GND)
- Bottom layer kept as one continuous GND pour, uninterrupted by traces, carrying the full return-current path
- Electrolytic capacitor pads use spoke/thermal-relief connections (easier soldering, thermal isolation from the MOSFET)
- High-current connector pads (XT60/XT30/VOUT) use direct connection — no thermal relief

## Increasing Current Capacity

The board is rated 15A with no heatsink. Based on measured Rds(on) (~3.6mΩ at 25°C, matching the NCEP6080AG typical spec) and the datasheet's Rdson-vs-Tj curve (~0.6%/°C), 15A yields a junction temperature of roughly 91°C at 40°C ambient — about 59°C of margin below the 150°C limit. This assumes θJA ≈ 45°C/W for the DFN5×6 pad on PCB copper, which has not been directly measured; it is an estimate based on published application notes for this package family.

Three options exist to push beyond 15A, without changing the schematic:

1. **Copper-clad heatsink patch (easiest, no new parts).** Bond a small copper or aluminum patch to the top-layer CATHODE copper near Q1/Q2 with thermal adhesive, extending the existing copper pour rather than contacting the MOSFET package directly (DFN5×6 has no top-side thermal path on the standard part — see note below). Estimated θJA improvement to ~33°C/W, raising 15A junction temp to ~75°C, or supporting ~18-19A at the same 91°C target.
2. **Through-hole heatsink soldered to a copper extension.** A low-cost L-shaped or pin-type heatsink can be through-hole soldered to a copper area adjacent to the MOSFET pad (see Infineon AN "Low-cost heatsinking of SMD power MOSFETs on a single-layer PCB"). No schematic or footprint changes required.
3. **Dual-side-cooled MOSFET variant.** Some manufacturers offer DFN5×6 parts with an exposed top-side thermal pad on the same 5×6mm footprint (e.g. Infineon SuperSO8 DSC series, AOS AONA66916). These are drop-in footprint replacements for Q1/Q2 that allow a heatsink to bond directly to the top of the package, adding a second thermal path (~30% of die heat) independent of the PCB copper. Confirm an equivalent part exists in the required voltage/Rds(on) range before committing — not all MOSFET families offer a DSC variant.

> **Note:** Standard (non-DSC) DFN5×6 packages have no usable top-side thermal path — the top is molded plastic. Thermal grease/pads applied to the package top (as with a CPU) are not effective on the standard part; heat must be extracted through the exposed bottom pad into PCB copper.

**Before increasing current, check these are not the limiting factor first:** XT30 connector is rated 15A continuous (already the bottleneck if used); the 7.5mm copper trace at its narrowest point handles ~17A at 1oz thickness; XT60 connector is rated 60A and is not a constraint. Any current increase beyond ~17A requires widening the copper path in addition to improving MOSFET cooling, or the copper/connector becomes the new limiting factor before the MOSFET does.

## Testing

Recommended validation sequence, no load applied for steps 1–3:

1. **Continuity check** — CH1+ to CH2+ should be open; all GND points should be continuous
2. **Forward drop** — power one channel only, measure A–C across the test point pair near that channel's MOSFET. Expect tens of mV at light load; ~0.5V suggests the MOSFET isn't turning on
3. **Reverse blocking** — leave one channel floating, apply voltage to VOUT, measure that channel's input. Should read ~0V. **Do not connect a battery and a voltage-limited source (e.g. a PD trigger board) together until this step passes**
4. **Channel handoff** — power both channels at different voltages, confirm VOUT tracks the higher one; remove the higher one and confirm a clean handoff to the other
5. **Thermal** — run at rated current for ~10 minutes, check MOSFET temperature
