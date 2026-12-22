# NTS Radio

A small internet radio that only plays [NTS](https://www.nts.live): the two live
channels and 16 Infinite Mixtapes. Built with an ESP32-S3, a small OLED display,
one knob and a 3D-printed case. Any phone on the same WiFi can be the remote.

[![The radio in use: browsing stations and changing the volume](images/radio.webp)](images/radio.mp4)

[Watch the full video](images/radio.mp4) (1 minute, no sound)

| Case | Web remote |
|---|---|
| ![3D model of the case](images/case.png) | <img src="images/web-remote.png" alt="Web remote on a phone" width="260"> |

## Using it

| Knob | What it does |
|---|---|
| Turn | Browse stations |
| Click | Play the selected station, or play / pause |
| Double click | Volume mode: turn for volume, click to leave |
| Hold 1.5 s | Sleep; click to wake up |

The web remote is at `http://nts.local`, or at the IP address shown on the display
at startup. You can add it to your phone's home screen. After waking up, the radio
remembers the last station and volume.

## Parts

- ESP32-S3 board, N16R8 (16 MB flash, 8 MB PSRAM; PSRAM is required)
- PCM5102A audio board (I2S)
- SSD1312 OLED display, 128 x 64, I2C
- HW-040 rotary encoder
- Case: `case/base.stl` and `case/lid.stl`, about 76 x 54 x 25 mm

![The electronics outside the case: ESP32-S3 board, knob, display and audio board on a perfboard](images/inside.jpg)

The electronics on a perfboard, with the lid and screws behind.

## Wiring

| Part | Pin | ESP32-S3 |
|---|---|---|
| PCM5102A | VIN, XSMT | 3V3 |
| | GND, SCK, FLT, DEMP, FMT | GND |
| | BCK | 17 |
| | LCK | 21 |
| | DIN | 8 |
| OLED | VCC / GND | 3V3 / GND |
| | SDA | 4 |
| | SCL | 5 |
| HW-040 | + / GND | 3V3 / GND |
| | CLK | 11 |
| | DT | 10 |
| | SW | 9 |

The display is mounted turned by 180°.

## Installing

1. Install the ESP32 core 3.x in the Arduino IDE, plus the libraries
   [ESP32-audioI2S](https://github.com/schreibfaul1/ESP32-audioI2S) and
   [U8g2](https://github.com/olikraus/u8g2).
2. Copy `secrets.example.h` to `secrets.h` and enter your WiFi name and password.
   Git ignores `secrets.h`, so it stays on your computer.
3. Choose the board "ESP32S3 Dev Module", PSRAM "OPI PSRAM", flash size 16 MB
   and a partition scheme with an app size of 3 MB.
4. Upload `nts-radio.ino`.

This is a private hobby project and not connected to NTS.
