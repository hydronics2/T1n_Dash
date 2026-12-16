# OBD port (DLC) on the 2002–2003 Sprinter T1N

The T1N has a 16-pin OBD-II style connector, but no CAN bus. Each group of modules talks KWP2000
(ISO 14230, 10400 baud) on its own single-wire K-line. Pinout from the factory service manual (8W-80).

| Pin | Signal | Modules | Read by T1n_Dash |
|---|---|---|---|
| 1 | K-line | Immobilizer (SKREEM) | – |
| 3 | Engine rpm (tach pulse, not a K-line) | 6 pulses per revolution | ✔ |
| 4 | Ground | | ✔ |
| 5 | Ground | | ✔ |
| 7 | K-line | Engine (ECM, address 0x12) | ✔ |
| 8 | +12 V, switched ignition (run/start) | powers the interface's K-line side | ✔ |
| 9 | K-line | ABS and shift lever module | – |
| 11 | K-line | Transmission (TCM, address 0x20) | ✔ |
| 12 | K-line | Central timer and security modules (door locks) | – |
| 13 | K-line | Airbag (ACM) | – |
| 15 | K-line, shared | Instrument cluster (0x69), climate control (0x50), heater modules | ✔ |
| 16 | +12 V, battery (always on) | | – |

Pins 2, 6, 10 and 14 are empty (6 and 14 carry CAN on later vans).

## The K-lines we read

- **Pin 7, engine:** rpm, temperatures, boost, rail pressure, pedal sensors, fuel quantities, injection timing.
- **Pin 11, transmission:** gear and selector, internal speeds, torque, fluid temperature, shift pressures, wheel speeds.
- **Pin 15, cluster and climate:** fuel level, doors, parking brake, dash buttons, outside and cabin temperatures, A/C.

Each K-line is a separate wire, so the interface reads all three at the same time. Pin 15 is shared:
the cluster and the climate module take turns on it.

Details of each value: [sensor_map.md](sensor_map.md).
