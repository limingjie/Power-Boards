# Power Boards

- [Power Boards](#power-boards)
  - [Dual-Channel Ideal Diode Power ORing - LM74700](#dual-channel-ideal-diode-power-oring---lm74700)
  - [Dual-Rail Adjustable Low-Noise Power Supply - SGM2211 + SGM2209](#dual-rail-adjustable-low-noise-power-supply---sgm2211--sgm2209)
  - [Breadboard USB Power Supply](#breadboard-usb-power-supply)
    - [MT3608 Boost](#mt3608-boost)
    - [TLV62569 Buck](#tlv62569-buck)

## [Dual-Channel Ideal Diode Power ORing - LM74700](./Ideal%20Diodes/2-Channel%20Ideal%20Diode%20-%20LM74700/README.md)

A dual-channel automatic power ORing board using LM74700 ideal diode controllers, seamlessly switching between two DC inputs (e.g. battery + USB-PD) without manual intervention or diode voltage drop, rated 15A at 24V or 33V with passive cooling only (no heatsink required).

- **Voltage**: 24V / 33V
- **Current**: 15A continuous, no heatsink
- **Connectors**: XT60 / XT30 / bare-wire — dual footprint, pick one at assembly

![Ideal Diode - LM74700](./Ideal%20Diodes/2-Channel%20Ideal%20Diode%20-%20LM74700/3D.png)

## [Dual-Rail Adjustable Low-Noise Power Supply - SGM2211 + SGM2209](./Dual-Rail%20Power%20Supply/SGM2211%20and%20SGM2209%20Low%20Noise/README.md)

A ±1.2V–19V adjustable dual-rail linear power supply built around the SGM2211 (positive ADJ LDO) and SGM2209 (negative ADJ LDO), with a π-type LC input filter for switching-supply front ends. Output noise sits at the LDO's own noise floor (~14–16µVRMS), verified against three different DC-DC front ends on the bench.

- **Input**: Vout + ~1–2V headroom, up to ±20V/±24V absolute max
- **Output**: ±1.2V to ±19V, continuously adjustable, symmetric or independent per rail
- **Current**: up to 500mA per rail @ 1V dropout
- **Output noise**: ~14µVRMS (+rail) / ~16µVRMS (−rail), measurement-floor-limited on standard benchtop scopes
- **Connectors**: through-hole pads, VI±/VO±/GND clearly silkscreened with max-voltage warnings

![Dual-Rail Adjustable Low-Noise Power Supply — SGM2211 + SGM2209](./Dual-Rail%20Power%20Supply/SGM2211%20and%20SGM2209%20Low%20Noise/3D.png)

## Breadboard USB Power Supply

### [MT3608 Boost](./Breadboard%20Power%20Supply/MT3608L%20Boost/README.md)

A compact, breadboard-friendly USB power supply based on the AeroSemi MT3608L switching regulator.

- **Input**:  USB Type-C 5V
- **Output**: 5V-16V / 8W Peak / 5W Cont.

![Breadboard Power Supply - MT3608](./Breadboard%20Power%20Supply/MT3608L%20Boost/3D.png)

### [TLV62569 Buck](./Breadboard%20Power%20Supply/TLV62569%20Buck/README.md)

A compact, breadboard-friendly USB power supply based on the TI TLV62569 switching regulator.

- **Input**:  USB Type-C 5V
- **Output**: 0.6-5V / 2A Max

![Breadboard Power Supply - TLV62569](./Breadboard%20Power%20Supply/TLV62569%20Buck/3D.png)
