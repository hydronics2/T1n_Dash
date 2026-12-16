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

## End unit: plug-in OBD reader (early layout)

<p>
<img src="images/end_unit_top.png" alt="End unit, top" width="48%">
<img src="images/end_unit_connector.png" alt="End unit, connector side" width="48%">
</p>

The goal: a small board that plugs straight into the DLC, with an ESP32 module talking to the display. It's a rough first layout, not built yet.

Schematics, PCB files and the BOM will be added here.
