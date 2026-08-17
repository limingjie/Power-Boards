# Power Boards

- [Power Boards](#power-boards)
  - [Dual-Channel Ideal Diode Power ORing - LM74700](#dual-channel-ideal-diode-power-oring---lm74700)
  - [Dual-Rail Adjustable Low-Noise Power Supply - SGM2211 + SGM2209](#dual-rail-adjustable-low-noise-power-supply---sgm2211--sgm2209)
  - [Breadboard USB Power Supply](#breadboard-usb-power-supply)
    - [TLV62569 Buck](#tlv62569-buck)
    - [MT3608 Boost](#mt3608-boost)

## [Dual-Channel Ideal Diode Power ORing - LM74700](./Ideal%20Diodes/2-Channel%20Ideal%20Diode%20-%20LM74700/README.md)

A dual-channel automatic power ORing board using LM74700 ideal diode controllers, seamlessly switching between two DC inputs (e.g. battery + USB-PD) without manual intervention or diode voltage drop, rated 15A at 24V or 33V with passive cooling only (no heatsink required).

- **Voltage**: 24V / 33V
- **Current**: 15A continuous, no heatsink

![Ideal Diode - LM74700](./Ideal%20Diodes/2-Channel%20Ideal%20Diode%20-%20LM74700/3D.png)

## [Dual-Rail Adjustable Low-Noise Power Supply - SGM2211 + SGM2209](./Dual-Rail%20Power%20Supply/SGM2211%20and%20SGM2209%20Low%20Noise/README.md)

A ±1.2V–19V adjustable dual-rail linear power supply built around the SGM2211 (positive ADJ LDO) and SGM2209 (negative ADJ LDO), with a π-type LC input filter for switching-supply front ends.

- **Input**: Vout + ~1–2V headroom, up to ±20V/±24V absolute max
- **Output**: ±1.2V to ±19V, continuously adjustable, symmetric or independent per rail
- **Output Current**: up to 500mA per rail @ 1V dropout

![Dual-Rail Adjustable Low-Noise Power Supply — SGM2211 + SGM2209](./Dual-Rail%20Power%20Supply/SGM2211%20and%20SGM2209%20Low%20Noise/3D.png)

## Breadboard USB Power Supply

### [TLV62569 Buck](./Breadboard%20Power%20Supply/TLV62569%20Buck/README.md)

Compact, breadboard-friendly buck converter based on the TI TLV62569 synchronous step-down regulator. Designed for easy integration on a breadboard or small prototyping board with USB Type-C 5 V input and an adjustable output from 0.6 V to 5 V.

- **Input**: USB Type-C 5 V
- **Output**: adjustable 0.6–5.0 V
- **Output Current**: up to 2 A
- **Output Noise**: ~21 mV p-p at 3.3 V output, 1 A load
- Small footprint, breadboard-compatible pinout

![Breadboard Power Supply - TLV62569](./Breadboard%20Power%20Supply/TLV62569%20Buck/3D.png)

### [MT3608 Boost](./Breadboard%20Power%20Supply/MT3608L%20Boost/README.md)

Compact, breadboard-friendly boost converter based on the AeroSemi MT3608L high-efficiency step-up regulator. Designed for simple breadboard prototyping with a USB Type-C 5 V input and an adjustable higher-voltage output.

- **Input**: USB Type-C 5 V
- **Output**: adjustable 5–16 V
- **Output Power**: up to ~8 W peak / ~5 W continuous
- **Output Noise**
  - ~78 mV p-p at 9 V output, 300 mA load.
  - ~122 mV p-p at 9 V output, 500 mA load.
- Small footprint, breadboard-compatible pinout

![Breadboard Power Supply - MT3608](./Breadboard%20Power%20Supply/MT3608L%20Boost/3D.png)
