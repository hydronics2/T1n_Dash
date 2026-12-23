# hardware

## Prototype: Arduino Mega K-line shield

![Mega shield, 3D render](images/prototype_mega_shield.png)

The development board. It plugs into an Arduino Mega and connects to the van's diagnostic port (DLC).

- Three K-line channels, each with its own receive and transmit optocouplers: engine (pin 7), transmission (pin 11), and climate plus cluster (pin 15).
- The van side (12 V) is isolated from the USB side (5 V).
- Engine-speed input from DLC pin 3 (6 pulses per revolution).
- TVS protection on every K-line and the tach input.
- Screw terminals for I2C and serial to the display.

Built and in use on the van since December 2026.

## End unit: T1n Dash OBD Adapter v1.0

<p>
<img src="images/end_unit_v1_top.png" alt="OBD Adapter v1.0, top" width="48%">
<img src="images/end_unit_v1_back.png" alt="OBD Adapter v1.0, back" width="48%">
</p>

A small board that plugs straight into the DLC. ESP32-S3, the same three K-lines and tach input, USB-C for flashing.

Display options:
- Elecrow CrowPanel 5" (I2C)
- Android app (Bluetooth LE)
- iPhone app (Bluetooth LE, planned)

Layout done, not built yet. Schematics, PCB files and the BOM will be added here.
