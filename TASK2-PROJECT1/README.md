# Sensor Data Simulation — ESP32 + DHT11

> A hardware-based data collection task: reads live temperature and humidity from a DHT11 sensor via ESP32 and streams the readings to the Arduino Serial Monitor every 2 seconds.

[![Platform](https://img.shields.io/badge/platform-ESP32-blue)]()
[![IDE](https://img.shields.io/badge/IDE-Arduino-teal)]()
[![Status](https://img.shields.io/badge/status-complete-brightgreen)]()
[![Internship](https://img.shields.io/badge/DecodeLabs-Internship%20Task%202-orange)]()

## Table of Contents

- [Overview](#overview)
- [Hardware Used](#hardware-used)
- [Wiring](#wiring)
- [Circuit Diagram](#circuit-diagram)
- [Software & Dependencies](#software--dependencies)
- [Source Code](#source-code)
- [How to Run](#how-to-run)
- [Sample Output](#sample-output)
- [Recommendations](#recommendations)
- [Author](#author)

## Overview

This is a pure sensor data-collection project — no display, no Wi-Fi, and no cloud logging. The ESP32 reads temperature and humidity from a DHT11 sensor and prints the values directly to the Arduino IDE Serial Monitor every 2 seconds. It serves as the foundational logging step that the [IoT Monitoring Dashboard (Task 3)](../Task3_IoT_Monitoring_Dashboard) later builds on.

## Hardware Used

| Component | Quantity | Notes |
|---|---|---|
| ESP32 Dev Board | 1 | Any ESP32 dev board variant works |
| DHT11 Temperature & Humidity Sensor | 1 | 3-pin module (with onboard pull-up) |
| Breadboard | 1 | Half/full size |
| Jumper Wires (M–M) | 3 | VCC, GND, DATA |
| USB Cable | 1 | Power + serial communication |

## Wiring

| DHT11 Pin | ESP32 Pin |
|---|---|
| VCC | 3V3 |
| GND | GND |
| DATA | GPIO 4 |

> **Note:** If the DHT11 module doesn't have a built-in pull-up resistor, add a 10 kΩ resistor between DATA and VCC.

## Circuit Diagram

```
ESP32 dev board                      DHT11 sensor
  3.3V, GPIO4, GND                   VCC, Data, GND

  3.3V   ───────────────────────►    VCC
  GPIO4  ───────────────────────►    Data
  GND    ───────────────────────►    GND
```

## Software & Dependencies

- Arduino IDE
- Board: **ESP32 Dev Module** (installed via Boards Manager)
- Driver: ESP32 USB driver (as required by your dev board)
- Library: **DHT sensor library** (by Adafruit)
- Dependency: **Adafruit Unified Sensor**

**Installing the library:**
1. Arduino IDE → `Sketch` → `Include Library` → `Manage Libraries…`
2. Search **"DHT sensor library"** by Adafruit → Install
3. Accept installation of the Adafruit Unified Sensor dependency

## Source Code

`DHT11_ESP32_Logger.ino`

```cpp
#include "DHT.h"

#define DHTPIN 4
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
  delay(2000);
  Serial.println("DHT11 Started");
}

void loop() {
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();

  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.println(" °C");

  Serial.print("Humidity: ");
  Serial.print(humidity);
  Serial.println(" %");

  Serial.println("--------------------");

  delay(2000);
}
```

## How to Run

1. Wire the DHT11 sensor to the ESP32 as shown in the [Wiring](#wiring) table.
2. Open `DHT11_ESP32_Logger.ino` in Arduino IDE.
3. Select **Board: ESP32 Dev Module** and the correct COM port (check Device Manager if unsure).
4. Click **Upload**.
5. Open `Tools` → `Serial Monitor` and set the baud rate to **115200**.
6. Watch live temperature and humidity readings print every 2 seconds.

## Sample Output

```
Temperature: 32.20 °C
Humidity: 65.40 %
--------------------
Temperature: 32.20 °C
Humidity: 65.30 %
--------------------
Temperature: 31.50 °C
Humidity: 71.00 %
--------------------
```

## Recommendations

1. **Add error checking** with `isnan()` before printing readings, so a loose wire or faulty sensor doesn't silently log garbage values.
2. **Keep the read interval at 2 seconds or higher** — the DHT11 cannot be sampled faster without producing unreliable readings.
3. **Consider upgrading to a DHT22 sensor** for better accuracy and a wider temperature/humidity range if extending beyond a basic task.
4. **Add timestamped data logging** (via `millis()` or an SD card) to review trends later instead of only viewing live Serial Monitor output.
5. **Extend to cloud logging** (Firebase, ThingSpeak, or MQTT) for a more complete IoT setup that can be monitored remotely without a USB-connected laptop.

## Author

**Bisma Ahmad**
Mechatronics Engineering Student — Wah Engineering College, University of Wah
IoT Engineering Intern — DecodeLabs

| | |
|---|---|
| Internship Task | Task 2 |
| Primary Skills | Basic Hardware and Software |
| Technology Context | ESP32 and DHT11-based IoT monitoring |
| Mentor | Vishal Rajpoot |
| Submission Date | Aug 15, 2026 |
