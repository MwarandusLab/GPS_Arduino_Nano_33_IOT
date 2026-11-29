# GPS on Arduino Nano 33 IoT

Arduino firmware that reads a **GPS module from an Arduino Nano 33 IoT**, with digital filtering of the position fix for smoother coordinates.

---

## What it does

Parses NMEA GPS data on the Nano 33 IoT, applies digital filters (see `DigitalFilters.h`) to steady the latitude/longitude readings, and makes the fix available over serial for logging or upstream transmission.

## Tech stack

| | |
|---|---|
| MCU | Arduino Nano 33 IoT |
| Positioning | GPS module (NMEA) |
| Signal processing | Digital filters (`DigitalFilters.h`) |

## Project structure

```
GPS_Arduino_Nano_33_IOT.ino   Read + filter GPS fix
DigitalFilters.h              Digital filter helpers
```

## Getting started

1. Open in Arduino IDE; select the Arduino Nano 33 IoT board.
2. Wire the GPS module's TX/RX, upload, and watch coordinates on the Serial Monitor.

---

© MwarandusLab. All rights reserved.
