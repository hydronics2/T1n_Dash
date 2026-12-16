# display

## Hardware: Elecrow CrowPanel Advance 5.0" (ESP32-S3)

- 5.0" IPS touch screen, 800 × 480, capacitive touch
- ESP32-S3 (dual core, 240 MHz), 8 MB PSRAM, 16 MB flash; Wi-Fi and Bluetooth
- Model DIS02050A
- Buy: [Elecrow shop](https://www.elecrow.com/crowpanel-advance-5-0-hmi-esp32-ai-display-800x480-ips-artificial-intelligent-touch-screen.html) · Docs: [Elecrow wiki](https://www.elecrow.com/pub/wiki/CrowPanel_Advance_5.0-HMI_ESP32_AI_Display.html)
- Power draw measured at 5 V: about 225 mA at 51 % brightness, 340 mA at 100 %.

## Connection to the interface board

The display is the I2C master and reads the interface board (I2C slave at address 0x42) through its
I2C-OUT connector (HY2.0-4P): pin 1 SCL (IO16), pin 2 SDA (IO15), pin 3 3.3 V, pin 4 GND.

The display firmware (pages, fault list, shift history) will be added here.
