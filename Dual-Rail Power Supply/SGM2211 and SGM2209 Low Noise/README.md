# Dual-Rail Adjustable Low-Noise Power Supply — SGM2211 + SGM2209

A ±1.2V–19V adjustable dual-rail linear power supply built around the SGM2211 (positive ADJ LDO) and SGM2209 (negative ADJ LDO), with a π-type LC input filter for switching-supply front ends. Output noise sits at the LDO's own noise floor (~14–16µVRMS), verified against three different DC-DC front ends on the bench.

- **Input**: Vout + ~1–2V headroom, up to ±20V/±24V absolute max (see [Input Front End](#input-front-end)) — e.g. ±10.5V in for ±9V out
- **Output**: ±1.2V to ±19V, continuously adjustable, symmetric or independent per rail
- **Current**: up to 500mA per rail @ 1V dropout (datasheet limit; thermally derated at higher dropout — see [Thermal Design](#thermal-design))
- **Output noise**: ~14µVRMS (+rail) / ~16µVRMS (−rail), measurement-floor-limited on standard benchtop scopes
- **Connectors**: through-hole pads, VI±/VO±/GND clearly silkscreened with max-voltage warnings

## Features

- Fully adjustable output via 3296 trimmer potentiometers — one board covers any voltage in range, or populate fixed resistors for a dedicated design
- π-type LC input filter (10µH + 10µF/10µF) ahead of each LDO, sized for switching front ends in the 100kHz–1.25MHz range
- Fixed-frequency-friendly design — validated stable with a 1.25MHz buck front end, validated **unstable** with a burst-mode isolated DC-DC front end (see [Known Limitation](#known-limitation-front-end-compatibility))
- EN tied directly to VIN on both rails for auto-start, no external logic required
- Complete bottom-layer ground plane, near-pin 100nF bypass at every IC pin, short ADJ traces — full layout rationale below
- Self-documenting silkscreen: output formula, max input voltage per rail, power dissipation limit, all printed on the board

## Schematic

![schematic](./Schematic.png)

## PCB

![3D](./3D.png)

### Top

![PCB - Top](./PCB_Top.png)

### Bottom

![PCB - Bottom](./PCB_Bottom.png)

## Bill of Materials

| Designator   | Part / Function             | Value / Part Number                                    | Package   | Qty | Notes                                                                                           |
| ------------ | --------------------------- | ------------------------------------------------------ | --------- | --- | ----------------------------------------------------------------------------------------------- |
| U1           | Positive ADJ LDO            | SGM2211-ADJXN5G/TR                                     | SOT-23-5  | 1   | Marking: **C2F**xx                                                                              |
| U2           | Negative ADJ LDO            | SGM2209-ADJXN5G/TR                                     | SOT-23-5  | 1   | Marking: **MXF**xx — pin 1/2 (GND/VIN) is swapped vs. U1, do not mix up                         |
| R1           | ADJ divider, adjustable leg | 100kΩ, 3296 trimmer                                    | THT       | 2   | Wiper shorted to one end — prevents open-loop fault on wiper contact loss                       |
| R2           | ADJ divider, fixed leg      | 5.1kΩ                                                  | 0603      | 2   |                                                                                                 |
| Cin1 / Cout1 | HF bypass MLCC              | 100nF 50V X7R                                          | 0603      | 4   | Placed nearest to the IC pin — this is the primary defense against MHz-range switching edges    |
| Cin2 / Cout2 | Bulk MLCC                   | 10µF ±10% 25V X7R                                      | 1206/1210 | 4   | e.g. Samsung CL31B106KAHNNNE or Yageo CC1210KKX7R8BB106                                         |
| Cin3         | Input bulk cap              | 10µF 50V solid aluminum polymer                        | THT 5×8mm | 2   | Polarity: **positive rail** = anode toward Vin+; **negative rail** = anode toward GND           |
| Cadj         | Feed-forward cap            | 1µF (positive rail only; negative rail DNP by default) | 0603      | 1   | Per SGM2211 datasheet Fig. 7 CFF network. SGM2209 has no equivalent NR network in its datasheet |
| L            | Filter inductor             | 10µH, SWPA5040S100MT (Isat ~1.4A, DCR ~90mΩ, shielded) | 5040      | 2   | π-filter cutoff ≈16–20kHz                                                                       |

Output formula: **Vo = ±1.2V × (1 + R1/R2)**

## Input Front End

This board does not generate its own negative rail — it expects a bipolar DC-DC front end. Two front ends have been bench-validated:

| Front end                                    | Result                             | Notes                                                                                                      |
| -------------------------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Dual-buck ±12V module (HT7463A, 1.25MHz)     | **Stable, low noise**              | Recommended. Output ripple at the LDO input measured 3.8mV/6.85mVrms (+/−), fully attenuated at LDO output |
| Isolated flyback module, burst-mode (XC5015) | **Unstable — audible oscillation** | See [Known Limitation](#known-limitation-front-end-compatibility) below. Do not use without modification   |

Battery-direct supply (e.g. dual 3S packs, one per rail) is also viable and produces the cleanest possible output, since it removes the only switching-noise source in the chain entirely.

## Known Limitation: Front-End Compatibility

The π-filter's LC resonance sits at ~17–20kHz (measured 17.9kHz, matching the calculated ~16kHz once MLCC DC-bias derating is accounted for). This is a textbook input-filter-interaction failure mode (Middlebrook stability criterion): a front-end converter with **high output impedance and a slow control loop** — specifically, a burst-mode isolated DC-DC module at light/no load — interacts with the filter's undamped resonance and produces a sustained oscillation at the resonance frequency, audible as a whine from the transformer and ceramic capacitors.

**Confirmed root cause** by isolation testing: neither the front-end module nor this board oscillates alone; only the combination does, and only with the burst-mode front end. A fast, low-output-impedance front end (1.25MHz continuous-conduction buck) does not excite it.

**Fix, if a burst-mode/isolated front end must be used:**
- Add ~0.5–1Ω damping in series with the input bulk capacitor (Cin3), **or**
- Parallel a standard (non-low-ESR) electrolytic capacitor (47–100µF) across the input terminals — its native ESR provides the missing damping

This board as shipped has **no damping resistor populated** — it is optimized for the validated fast-switching front end. If you intend to use a different DC-DC module, check its topology (continuous-conduction vs. burst-mode) and switching frequency before assuming compatibility, and consider adding the damping resistor pad preemptively.

## Thermal Design

Both ICs are SOT-23-5 (θJA ≈ 182–186°C/W). At TA=25°C this gives Pd(max) ≈ 0.55W per channel, which sets the real current ceiling — well before the 500mA package limit:

| Dropout | Max current (25°C)                                               |
| ------- | ---------------------------------------------------------------- |
| 1V      | ~500mA (thermally OK, but check IC dropout spec is actually met) |
| 2V      | ~250mA                                                           |
| 3V      | ~180mA                                                           |
| 6V      | ~90mA                                                            |

For higher current, populate TDFN-package variants instead (SGM2211-ADJXTDI6G/TR, SGM2209-ADJXTDB8G/TR — note the SGM2209 TDFN exposed pad connects to VIN/negative rail, not GND) — this raises the ceiling to 330–475mA depending on rail.

## Layout Constraints

- Bottom layer is a single continuous GND pour, broken only by one unavoidable EN trace (EN is DC/static, so this has negligible effect)
- Every bypass/bulk capacitor has a ground via placed immediately at its GND pad
- ADJ trace (IC pin to trimmer) kept as short as possible, routed over unbroken ground plane, not run parallel to any power trace — this is the most noise-sensitive net on the board
- No via-fencing / edge stitching around the board perimeter — unnecessary at these frequencies (DC–low MHz), adds cost with zero benefit
- No copper cutout under the filter inductor — it is shielded and carries no switching current; an intact ground plane underneath is preferable
- Copper-to-board-edge clearance kept at 0.5mm minimum (0.15mm risks edge copper tearing during routing at typical fab tolerances)

## Testing

Recommended validation sequence:

1. **Continuity check** — Vin+ to Vin− should be open; all GND points continuous
2. **No-load power-up** — apply the validated front end (not the burst-mode one), confirm both rails reach full range as the trimmers are adjusted; listen for any audible whine (indicates front-end incompatibility, see [Known Limitation](#known-limitation-front-end-compatibility))
3. **Loaded test** — apply a light resistive load (a few mA is enough to pull the front end out of light-load burst mode and into steady-state switching, which is the more representative test condition), verify output voltage and ripple
4. **Ripple measurement** — probe LDO input and output on both rails; expect input-side ripple in the single-digit mV range (front-end dependent) collapsing to scope-noise-floor levels (<1mVrms on a typical 10mV/div benchtop scope) at the output. True output noise (~14–16µVrms) requires a low-noise preamp or spectrum analyzer to resolve — a standard oscilloscope cannot distinguish it from its own input noise floor
5. **Thermal** — run at target current for several minutes, confirm IC case temperature stays well below uncomfortable-to-touch (~60°C)
