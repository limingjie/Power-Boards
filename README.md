# Power Boards

- [Power Boards](#power-boards)
  - [Breadboard USB Power Supply](#breadboard-usb-power-supply)
    - [MT3608 Boost](#mt3608-boost)
    - [TLV62569 Buck](#tlv62569-buck)
  - [2-Channel Ideal Diode - LM74700](#2-channel-ideal-diode---lm74700)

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

## [2-Channel Ideal Diode - LM74700](./Ideal%20Diodes/2-Channel%20Ideal%20Diode%20-%20LM74700/README.md)

A dual-channel automatic power ORing board using LM74700 ideal diode controllers, seamlessly switching between two DC inputs (e.g. battery + USB-PD) without manual intervention or diode voltage drop, rated 15A at 24V or 33V with passive cooling only (no heatsink required).

- **Voltage**: 24V / 33V
- **Current**: 15A continuous, no heatsink
- **Connectors**: XT60 / XT30 / bare-wire — dual footprint, pick one at assembly

![Ideal Diode - LM74700](./Ideal%20Diode%20-%20LM74700/3D.png)
