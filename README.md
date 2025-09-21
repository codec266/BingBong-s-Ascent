# Bing Bong's Ascent
A simple 2D vertical platformer for the ESP32, designed to run on a 128x64 SSD1306 OLED display. Control a small character that jumps between platforms, gains points by ascending, and avoid falling off the screen. 
___
## Hardware Used:
- ESP32 DevKit V1
- SH1106 OLED Dispalay
- Push Buttons (3x)
- Jumper Wires
- Breadboard
- Passive Buzzer

## Pinout

**ESP32 to OLED**
| ESP32 | SSD1306 |
|-------|---------|
|  3v3  |  VCC    |
|  GND  |  GND    |
|  D22  |  SCL    |
|  D21  |  SDA    |

**ESP32 to Push Buttons**
| Button | ESP32 |
| ------ | ----- |
| Left   | D4    |
| Right  | D5    |
| Jump   | D18   |

**ESP32 to Passive Buzzer**
| Passive Buzzer | ESP32 |
|----------------|-------|
| Positive Leg   | D25   |
