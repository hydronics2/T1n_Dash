# Sensor map: 2003 Sprinter T1N (OM612)

Data decoded from the engine, transmission, climate and cluster modules over the K-lines (KWP2000, 10400 baud).
Found by logging the K-lines while a scan tool showed live values, then matching bytes to the screen values.

**Not everything here is confirmed.** Items marked **?** are best guesses. If you know a T1N module's data
layout, corrections and confirmations are welcome: please open an issue.

**How to read the tables**
- Request `21 <block>` (cluster: `2A 01 <block>`). The reply is `61 <block>` (cluster: `6A <block>`) followed by the data.
- Offset counts from the first data byte after the block number. 2-byte values are big-endian.
- Range = what we've seen on our van (one cold winter, mostly city driving), not the sensor's full range.

## Engine (ECM, address 0x12, DLC pin 7)

| Field | Block | Offset | Bytes | Scaling | Unit | Range seen |
|---|---|---|---|---|---|---|
| Engine speed | 0x12 | 10 | 2 | raw | rpm | 640–2980 (idle ~680) |
| Coolant temperature | 0x12 | 0 | 2 | raw/10 − 273.15 | °C | 13–90 |
| Intake air temperature | 0x12 | 2 | 2 | raw/10 − 273.15 | °C | 7–36 |
| Oil temperature | 0x12 | 6 | 2 | raw/10 − 273.15 | °C | 4–109 |
| Atmospheric pressure | 0x13 | 0 | 2 | raw | mbar | 1000–1016 |
| Boost pressure (absolute) | 0x22 | 16 | 2 | raw | mbar | 986–2157 |
| Rail pressure | 0x22 | 18 | 2 | raw/10 | bar | 256–1236 |
| Pedal sensor 1 | 0x22 | 10 | 2 | raw/100 | % | 0–57 |
| Pedal sensor 2 | 0x22 | 12 | 2 | raw/100 | % | 0–58 |
| Requested total fuel quantity | 0x32 | 0 | 2 | raw/100 | mm³/stroke | 0–60 |
| Pre-injection quantity | 0x32 | 18 | 2 | raw/100 | mm³/stroke | 0–3.5 |
| Main injection quantity | 0x32 | 24 | 2 | raw/100 | mm³/stroke | 0–57 |
| Start of pre-injection | 0x32 | 14 | 2 | raw × 3/128 | ° before TDC | 13–41 |
| Start of main injection | 0x32 | 20 | 2 | raw × 3/128 | ° before TDC | 0–9 |
| Pre-injection duration | 0x32 | 16 | 2 | raw | µs | 165–428 |
| Main injection duration | 0x32 | 22 | 2 | raw | µs | 390–1090 |
| EGR valve duty **?** | 0x16 | 0 | 2 | raw/100 | % | 1–32 |
| Boost vacuum transducer duty | 0x16 | 2 | 2 | raw/100 | % | 48–85 |
| Rail pressure control valve duty | 0x16 | 30 | 2 | raw/100 | % | 11–37 |
| Oil level | 0x13 | 15 | 1 | raw/3.2 | mm | 36–50 |
| Oil quality | 0x13 | 13 | 1 | raw × 0.02 + 0.98 | – | 2.14–2.24 |

Notes
- Coolant, intake air and atmospheric pressure are repeated in block 0x22. Boost is absolute; gauge boost = boost − atmospheric.
- Fuel quantities and injection values read 0 when coasting (fuel cut).
- Oil level depends on rpm: 50 mm parked cold, about 46 at warm idle, 36 at 2700 rpm.
- EGR duty: about 3 % at idle, 5 % flat above 1500 rpm, 13–30 % at low rpm and light load, 1–3 % at heavy load.

## Transmission (TCM, address 0x20, DLC pin 11)

| Field | Block | Offset | Bytes | Scaling | Unit | Range seen |
|---|---|---|---|---|---|---|
| Selector lever | 0x30 | 7 | 1 | 05 D, 06 N, 07 R, 08 P | – | P R N D |
| Actual gear | 0x30 | 9 | 1 | raw (FF while shifting) | – | 1–5 |
| Target / actual gear | 0x30 | 10 | 1 | high digit target, low digit actual; 0 N, B R, D P | – | – |
| Torque converter slip | 0x30 | 0 | 2 | raw | rpm | 3–682 |
| Engine torque | 0x30 | 12 | 2, signed | raw | Nm | −44–316 |
| Converted torque | 0x30 | 14 | 2, signed | raw | Nm | −44–343 |
| Output shaft speed | 0x30 | 16 | 2 | raw | rpm | 0–3052 |
| Transmission fluid temperature | 0x30 | 11 | 1 | raw − 50 | °C | 17–86 |
| Speed sensor N2 | 0x31 | 0 | 2 | raw | rpm | 0–1472 |
| Speed sensor N3 | 0x31 | 2 | 2 | raw | rpm | 0–2458 |
| Input shaft speed | 0x31 | 4 | 2 | raw | rpm | 279–2552 |
| Engine speed (TCM copy) | 0x31 | 6 | 2 | raw | rpm | – |
| Wheel speed, front left **?** | 0x31 | 8 | 2 | raw | rpm | 0–810 |
| Wheel speed, front right **?** | 0x31 | 10 | 2 | raw | rpm | 0–810 |
| Wheel speed, rear left | 0x31 | 12 | 2 | raw | rpm | 0–917 |
| Wheel speed, rear right | 0x31 | 14 | 2 | raw | rpm | 0–870 |
| Vehicle speed | 0x31 | 16 | 2 | raw/10 | km/h | 0–85 |
| Accelerator pedal (copy from ECM) | 0x32 | 0 | 1 | raw | % | 0–83 |
| Shift pressure | 0x33 | 2 | 2 | raw | mbar **?** | 1283–7700 |
| Modulating pressure | 0x33 | 4 | 2 | raw | mbar **?** | 0–2879 |
| Shift pressure valve current | 0x33 | 8 | 2 | raw | mA | 4–754 |
| Modulating pressure valve current | 0x33 | 12 | 2 | raw | mA | 632–972 |
| Battery voltage | 0x34 | 0 | 2 | raw × 0.025 | V | 13.8–14.1 |
| Fluid temperature sensor voltage | 0x34 | 2 | 2 | raw × 5/1023 | V | 1.3–1.7 (5.0 in P/N) |
| Speed sensor supply (N2/N3) | 0x34 | 4 | 2 | raw × 0.0075 | V | 6.1 |
| Valve supply voltage **?** | 0x34 | 6 | 2 | raw × 0.025 | V | 13.5–13.9 |

| Status bit | Block | Offset | Bit | Meaning |
|---|---|---|---|---|
| Starter enable | 0x34 | 13 | 0x02 | 0 = enabled (P/N) |

Notes
- Fluid temperature is only real in R or D. In P and N a switch opens the sensor circuit and the TCM reports engine temperature instead.
- N3 reads 0 in P, N, 1st and 5th; it equals N2 in 2nd–4th.
- Shift pressure sits at 7700 in gear and drops during a shift (a gentle 1-2 shift: about 1300 mbar for about 1.7 s).

## Climate control (ATC/HZR, address 0x50, DLC pin 15)

| Field | Block | Offset | Bytes | Scaling | Unit | Range seen |
|---|---|---|---|---|---|---|
| Outside temperature | 0x60 | 0 | 1 | raw × 0.5 − 40 | °C | 5–8.5 |
| Cabin temperature | 0x60 | 1 | 1 | raw/6 | °C | 10.5–25.7 |
| Evaporator temperature | 0x60 | 2 | 1 | raw × 0.5 − 10 | °C | 7.5–34.5 |
| Air outlet temperature **?** | 0x60 | 3 | 1 | ≈ 98 − 0.43 × raw | °C | 11–75 |
| Coolant temperature (copy) | 0x60 | 4 | 1 | raw − 40 | °C | 61–90 |
| Temperature set point | 0x60 | 5 | 1 | raw/2 (62 = HI) | °C | 17–26, HI |
| Refrigerant pressure (high side) | 0x63 | 1 | 1 | raw/2 | bar | 4–9.9 |
| Instrument lighting | 0x62 | 0 | 1 | raw | % | 0 (lights off), 72–87 |
| Hot water valve duty **?** | 0x22 | 0 | 1 | raw/100 | % | 0–93.5 |

| Status bit | Block | Offset | Bit | Meaning |
|---|---|---|---|---|
| A/C button | 0x22 | 0 | 0x02 | 1 = on |
| Heater booster (auxiliary heater) | 0x22 | 0 | 0x04 | 1 = on |
| Circulation pump **?** | 0x22 | 0 | 0x08 | 1 = on |
| Recirculation | 0x22 | 0 | 0x10 | 1 = on |
| Compressor clutch | 0x61 | 0 | 0x40 | 1 = engaged |

Notes
- The air outlet sensor is a thermistor (higher raw = colder); the formula is a fit, good to about 1 °C.
- Not found yet: blower stage, residual heat (REST) button.

## Instrument cluster (address 0x69, DLC pin 15)

Read with `2A 01 01` and `2A 01 07`. Same wire as the climate module.

| Field | Block | Offset | Bytes | Scaling | Unit | Range seen |
|---|---|---|---|---|---|---|
| Fuel level sender | 01 | 6 | 1 | raw | Ω | 11–69 |
| Vehicle speed (cluster) | 01 | 5 | 1 | raw | km/h | 0–105 |
| Minute counter **?** | 01 | 3 | 2 | raw | min | +1 per minute |

| Status bit | Block | Offset | Bit | Meaning |
|---|---|---|---|---|
| Front doors closed | 07 | 0 | 0x20 | 1 = closed |
| Dash button S1 (miles) | 07 | 0 | 0x10 | 0 = pressed |
| Dash button S2 (clock) | 07 | 0 | 0x02 | 0 = pressed |
| Dash button S3 (−) | 07 | 0 | 0x04 | 0 = pressed |
| Dash button S4 (+) | 07 | 0 | 0x08 | 0 = pressed |
| Parking brake | 07 | 1 | 0x40 | 1 = released |

Notes
- The cluster speed reads about 6 % above the TCM's.
- Warning lamps (ABS, coolant level, …) are probably in block 07 too, but aren't found yet.

## Calculated values

| Value | Unit | Formula |
|---|---|---|
| Boost, gauge | mbar | boost − atmospheric |
| Fuel flow | L/h | total quantity × 5 cyl × rpm/2 × 60 / 10⁶ |
| Engine load | % | total quantity / 65 × 100 (65 mm³ ≈ full load, a guess) |
| Instant economy | L/100 km | fuel flow / speed × 100 |
| Trip distance | km | sum of speed × time |
| Fuel used | L | sum of fuel flow × time |
| Average economy | L/100 km | fuel used / trip distance × 100 |

Speed and fuel flow still need calibration (GPS run, fill-ups).

## C-DASH main screen

The values on the main screen of C-DASH (an earlier T1N dash project), and where they come from here.

| C-DASH label | Value | Source |
|---|---|---|
| Spd | Vehicle speed | TCM 0x31 |
| RPM | Engine speed | ECM 0x12 |
| BST | Boost | ECM 0x22 |
| Torq | Engine torque | TCM 0x30 |
| Gear | Gear / selector | TCM 0x30 |
| LOD | Engine load | calculated |
| FuelC | Fuel used this trip | calculated |
| iECO | Instant economy | calculated |
| aECO | Average economy | calculated |
| ODM | Trip distance | calculated |
| H2O | Coolant temperature | ECM 0x12 |
| ATF | Transmission fluid temperature | TCM 0x30 |
| Oil | Oil temperature | ECM 0x12 |
| Amb | Outside temperature | ATC 0x60 |
| Int | Cabin temperature | ATC 0x60 |
| Vent | Air outlet temperature | ATC 0x60 |
