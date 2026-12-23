# display

Three ways to show the data. They all use the same pages:

| Option | Link to the adapter | Status |
|---|---|---|
| Android app | Bluetooth (BLE) | in testing on Google Play |
| iPhone app | Bluetooth (BLE) | coming soon |
| Elecrow CrowPanel 5" display | I2C cable | working on the van |

## Hardware: Elecrow CrowPanel Advance 5.0" (ESP32-S3)

- 5.0" IPS touch screen, 800 × 480, capacitive touch
- ESP32-S3 (dual core, 240 MHz), 8 MB PSRAM, 16 MB flash; Wi-Fi and Bluetooth
- Model DIS02050A
- Buy: [Elecrow shop](https://www.elecrow.com/crowpanel-advance-5-0-hmi-esp32-ai-display-800x480-ips-artificial-intelligent-touch-screen.html) · Docs: [Elecrow wiki](https://www.elecrow.com/pub/wiki/CrowPanel_Advance_5.0-HMI_ESP32_AI_Display.html)
- Power draw measured at 5 V: about 225 mA at 51 % brightness, 340 mA at 100 %.

## Connection to the interface board

The display is the I2C master and reads the interface board (I2C slave at address 0x42) through its
I2C-OUT connector (HY2.0-4P): pin 1 SCL (IO16), pin 2 SDA (IO15), pin 3 3.3 V, pin 4 GND.

## Screens

Nine pages, swiped left and right. They look the same on the Android app and the Elecrow display.
These shots are from the PC simulator, fed with data the interface board recorded on a real drive
(12-15, cruising in 5th). Tiles showing "--" are values not decoded yet.

| | |
|---|---|
| ![Main](images/1_main.png) Main: gear, economy, trip, temperatures | ![Engine](images/2_more.png) Engine: fuel system, injection, oil |
| ![Faults](images/3_faults.png) Fault codes: scan, clear, acknowledge | ![Climate](images/4_env.png) Climate |
| ![Buttons](images/5_buttons.png) Switches and cluster buttons | ![Wheels](images/6_wheels.png) Wheel speed sensors |
| ![Powertrain](images/7_power.png) Powertrain speeds, gear ratio | ![Transmission](images/8_trans.png) Transmission: valves, lockup, shift history |
| ![Module info](images/9_info.png) Module info: part numbers, software versions | |

The display firmware will be added here.
